# Architecture

Deep dive into the BPMN-AI engine architecture, execution model, and design decisions.

---

## Core Execution Loop

The engine's heart is an **iterative execution loop** (`runLoop` in `internal/engine/engine.go:337`) — not recursive. This prevents stack overflow on deep process graphs and enables parallel branch execution.

### How It Works

```
┌─────────────────────────────────────────────────────────┐
│                     runLoop()                             │
│                                                          │
│  ┌──────────────┐    ┌──────────┐    ┌───────────────┐  │
│  │   workCh     │───▶│  Worker  │───▶│   resultCh    │  │
│  │  (work items)│    │(goroutine)│   │  (results)    │  │
│  └──────────────┘    └──────────┘    └───────┬───────┘  │
│                                              │          │
│                                              ▼          │
│                                       ┌────────────┐    │
│                                       │handleResult │    │
│                                       │(action      │    │
│                                       │ dispatcher) │    │
│                                       └──────┬─────┘    │
│                                              │          │
│                                   ┌──────────┴─────┐   │
│                                   │  router.Route() │   │
│                                   │  (next flows)   │   │
│                                   └──────────┬─────┘   │
│                                              │          │
│                                   ┌──────────▼──────┐  │
│                                   │  enqueueFlow()   │  │
│                                   │→ workCh (repeat) │  │
│                                   └─────────────────┘  │
│                                                          │
│              When pending == 0 → finalizeInstance()      │
└─────────────────────────────────────────────────────────┘
```

**Step by step:**

1. **Context creation** — A `context.WithTimeout` wraps the entire execution with `ExecutionTimeout` (default: 30s)
2. **Failsafe manager** — Created to track loop iterations and detect runaway processes
3. **Channel setup** — Three channels: `workCh` (work items), `resultCh` (execution results), `errCh` (fatal errors)
4. **Worker spawning** — `WorkerCount` goroutines are started, each running `worker()`
5. **Main dispatch loop** — A `for { select {} }` reads from `resultCh` and `errCh`
6. **Result handling** — `handleResult()` executes the action returned by each element (route, wait, complete, error, etc.)
7. **Flow routing** — `router.Route()` determines which elements come next
8. **Enqueue** — Next flows are sent back to `workCh` for execution
9. **Finalization** — When `pending == 0`, the instance transitions to COMPLETED

```go
// Pseudocode of the execution loop
func (e *engine) runLoop(ctx context.Context, instance *process.Instance) {
    failsafe := NewFailSafeManager(e.config.MaxLoops, e.config.ExecutionTimeout)
    workCh := make(chan WorkItem)
    resultCh := make(chan Result)
    errCh := make(chan error)

    // Spawn workers
    for i := 0; i < e.config.WorkerCount; i++ {
        go e.worker(ctx, workCh, resultCh, errCh, failsafe)
    }

    // Enqueue start event
    workCh <- WorkItem{ElementID: instance.Process.StartEventID}
    pending++

    // Main loop
    for {
        select {
        case result := <-resultCh:
            pending--
            e.handleResult(ctx, result) // ← routes to next flows, may increment pending
            if pending == 0 {
                close(workCh)
                instance.TryComplete()
                return
            }
        case err := <-errCh:
            e.handleFatalError(ctx, instance, err)
            return
        }
    }
}
```

### Worker Function

Each worker picks work items from `workCh`, calls `executeElement()`, and sends results to `resultCh`. Workers share no state — all data flows through channels.

```go
func (e *engine) worker(ctx context.Context, work <-chan WorkItem, results chan<- Result, errs chan<- error, fs *FailSafeManager) {
    for item := range work {
        result, err := e.executeElement(ctx, item, fs)
        if err != nil {
            errs <- err
            return
        }
        results <- result
    }
}
```

### executeElement

1. Looks up the element definition from the process definition
2. Gets the executable element from the registry (`ElementRegistry.Get()`)
3. Creates an `ExecutionContext` (instance, flow, store, logger)
4. Calls `execElement.Execute(ctx, execCtx)` — polymorphic dispatch
5. Records duration, emits observability events

---

## Action Dispatcher (`handleResult`)

Every BPMN element returns an `ExecutionResult` with an `Action` field. The engine's `handleResult` method acts as a dispatcher:

| Action | Behavior |
|---|---|
| `ActionRoute` | Route to next flows via `router.Route()`. If multiple flows, create child threads. |
| `ActionWait` / `ActionForm` | Transition instance to `WAITING`. Schedule boundary timer jobs. |
| `ActionComplete` | Finalize instance (end event) |
| `ActionError` | Transition to `ERROR` state |
| `ActionThrowError` | Search for matching `ErrorCatchEvent` and route there |
| `ActionTerminate` | Kill all threads, transition to `TERMINATED` |
| `ActionCallActivity` | Load called process, flatten elements with `ca-{id}.` prefix, execute |
| `ActionQueue` | Create async job in queue for ServiceTask, then route immediately |
| `ActionSkip` | No-op (pass-through) |

---

## Flow Router

The `FlowRouter` (`internal/engine/router.go:11-100`) determines which elements come next after a completed element:

- **Sequence flow** → follow to `targetRef`
- **Parallel gateway (diverging)** → route to ALL outgoing flows
- **Exclusive gateway** → evaluate conditions, pick matching branch
- **Inclusive gateway** → evaluate conditions, pick ALL matching branches
- **Event-based gateway** → arm the gateway, wait for first event
- **Sub-process** → route into the internal start event via synthetic entry flow
- **Error catch** → route to the catching element

**Thread management:** When a diverging gateway produces multiple branches, the router creates child threads:

```go
threadIndex = parentThreadIdx * 10 + branchIndex + 1
```

This formula ensures unique thread IDs and preserves parent-child relationships for convergence tracking.

---

## Element Registry Pattern

The `ElementRegistry` (`internal/engine/registry.go:14-64`) implements the **Factory + Registry** pattern. Elements are never hardcoded in the engine loop.

```go
type ElementRegistry struct {
    constructors map[bpmn.ElementType]ElementConstructor
}

// Register a constructor for an element type
registry.Register(bpmn.ElementTypeStartEvent, events.NewStartEvent)
registry.Register(bpmn.ElementTypeAITask, activities.NewAITaskConstructor(...))

// At execution time:
execElement, _ := registry.Get(elemDef)
result := execElement.Execute(ctx, execCtx)
```

All 19+ element types are registered explicitly in `cmd/engine/main.go:68-88`.

---

## Sub-Process & Call Activity Flattening

BPMN supports nested processes via Sub-Process and Call Activity. The engine handles these by **flattening** elements with prefixed IDs to avoid recursion.

### Sub-Process (parse-time flattening)

When the XML parser encounters a `<subProcess>`, it:

1. Extracts inner XML via `xml:",innerxml"` — avoids recursion through `Parse()` (which would cause infinite loops)
2. Creates a prefix: `{subProcessID}.` (e.g., `sp-1.`)
3. Prefixes all internal element IDs: `sp-1.sp-start`, `sp-1.task-1`, `sp-1.sp-end`
4. Prefixes all internal flow source/target references
5. Creates a synthetic entry flow `{id}_sp_entry` from sub-process → internal start event
6. Records the internal end event's prefixed ID as `SubProcessEnd`

**Exit routing:** The original outgoing flows of the sub-process element are appended to the internal end event's `OutgoingFlows`. The end event reads `subprocess_exit_flows` from `ExtensionData` and returns them in `FlowFilters`.

### Call Activity (runtime flattening)

Unlike Sub-Process (flattened at parse time), Call Activity flattening happens at **runtime** because the called process may vary:

1. Engine receives `ActionCallActivity` from the element
2. Loads the called process from the store by `calledElement` attribute
3. Creates prefix: `ca-{callActivityID}.` (e.g., `ca-call-1.`)
4. Prefixes all element IDs and flow references
5. Creates synthetic entry flow `{prefix}entry` → called process start event
6. Adds the call activity's outgoing flows (excluding synthetic ones) to the called process end event
7. Sets `subprocess_exit_flows` in `ExtensionData` for exit routing

---

## Boundary Events

Boundary events attach to activities (UserTask, Sub-Process, ServiceTask) and fire when a condition is met.

### Scheduling

When an activity returns `ActionWait`/`ActionForm` (e.g., UserTask), the engine calls `scheduleBoundaryTimers()`:

```go
func (e *engine) scheduleBoundaryTimers(instance, currentID) {
    for _, elem := range instance.Process.Elements {
        if elem.AttachedToRef == currentID {
            switch elem.Type {
            case ElementTypeTimerEvent:
                // Schedule timer → create job + flow record
            case ElementTypeMessageCatch:
                // Create active flow record for message correlation
            }
        }
    }
}
```

### Interrupting vs Non-interrupting

- **Interrupting** (`cancelActivity="true"`, default): Cancels the attached activity's active flows via `cancelAttachedFlows()`, routes through the boundary's outgoing flow
- **Non-interrupting** (`cancelActivity="false"`): Fires without cancelling the attached activity — both continue in parallel

### Error Boundaries

When an `ErrorEndEvent` throws, `findErrorCatch()` searches in three tiers:

1. **Parent sub-process boundary** — Extracts parent sub-process ID from element ID prefix (e.g., `sp-1.error-end-1` → `sp-1`)
2. **Direct attachment** — Error catch with `AttachedToRef == elementID`
3. **Global error start events** — Error catch with empty `AttachedToRef`

Empty error code acts as catch-all.

---

## State Machine

Defined in `internal/process/state.go:20-28`.

| From | To | Trigger |
|---|---|---|
| CREATED | IN_PROGRESS | Engine starts execution |
| CREATED | ERROR | Parse or initialization failure |
| IN_PROGRESS | WAITING | UserTask, MessageCatch, SignalCatch, TimerEvent |
| IN_PROGRESS | SUSPENDED | External API call |
| IN_PROGRESS | COMPLETED | All threads reach end events |
| IN_PROGRESS | ERROR | Element execution error, unhandled error throw |
| IN_PROGRESS | TERMINATED | TerminateEvent or manual kill |
| WAITING | IN_PROGRESS | Task completed, message received, signal broadcast, timer fired |
| WAITING | TERMINATED | TerminateEvent |
| WAITING | ERROR | Error throw targeting this instance |
| SUSPENDED | IN_PROGRESS | Resume API call |
| ERROR | IN_PROGRESS | Retry API call |

The `TryComplete()` method uses `sync.Once` for thread-safe exactly-once transition to COMPLETED.

---

## Job Queue System

The job queue (`internal/queue/`) handles asynchronous work:

- **Worker pool** — Polls for pending jobs at configurable intervals
- **Retry policy** — Exponential backoff: `BaseDelay * 2^retryCount`, configurable `MaxRetries`, `MaxDelay`, optional jitter (1/4 random addition)
- **Dead letter queue** — Stores jobs exceeding all retry attempts, emits `EventJobDead`
- **Job types** — `"timer_continue"` (timer boundary events), extensible for custom async tasks

### Job Lifecycle

```
Pending → Running → Completed
    ↓                  ↓
   Failed (retry)    Dead (DLQ)
```

### Retry Formula

```go
delay = min(BaseDelay * 2^retryCount, MaxDelay)
if Jitter {
    delay += random(0, delay/4)
}
```

---

## Storage Layer

### Interface Segregation (ISP)

Three levels of store interfaces ensure each layer only sees what it needs:

```
Store (full interface) → EngineStore (engine needs) → ElementStore (elements needs)
```

`pkg/store/store.go:112` defines the full `Store` interface with methods for processes, instances, flows, threads, jobs, dead letters, and execution logs.

### Implementations

| Implementation | File | Use |
|---|---|---|
| In-memory | `pkg/store/memory/store.go` | Testing, development |
| PostgreSQL | `pkg/store/sql/store.go` | Production |

### Key Record Types

| Type | Fields |
|---|---|
| `FlowRecord` | ID, InstanceID, ElementID, ElementType, ThreadID, Status (PENDING/ACTIVE/COMPLETED/SKIPPED/ERROR), StartedAt, DurationMs |
| `InstanceRecord` | ID, ProcessID, Status, Variables (JSON), PIN, StartedAt, FinishedAt |
| `ThreadRecord` | ID, InstanceID, ThreadIndex, ParentIndex, FlowID, Status |
| `JobRecord` | ID, InstanceID, FlowID, Type, Payload (JSON), Status, RetryCount, ScheduledAt |
| `DeadLetterRecord` | ID, JobID, InstanceID, ErrorMessage, RetryCount |
| `AIAuditLogEntry` | ID, InstanceID, ElementID, Model, InputText, OutputText, TokensIn, TokensOut, DurationMs, Success |

---

## Configuration System

`config/config.go` defines the full configuration with environment variable overrides:

| Section | Key Settings | Default |
|---|---|---|
| Server | Host, Port, Read/WriteTimeout, TLS | `0.0.0.0:8080`, 15s/30s |
| Database | URL, MaxConns, MinConns | `postgres://...`, 25/5 |
| Engine | WorkerCount, MaxLoops, ExecutionTimeout | 4, 100, 30s |
| AI | Provider, Model, MaxTokens, Profile | `openai`, `gpt-4o`, 4096, `auto` |
| AI Cache | Enabled, TTL, Type | disabled, 5min, memory |
| Log | Level (debug/info/warn/error), Format (json/text) | `info`, `json` |
| Audit | Enabled, Dir | true, `./data/audit` |

---

## Observability

| System | Technology | Details |
|---|---|---|
| Logging | slog (stdlib) | Structured JSON output, levels: debug → error |
| Metrics | Prometheus client_golang | Counters, histograms for engine + AI |
| Events | Custom Dispatcher | Pub/sub for execution events |
| Audit | File-based writer | JSON audit trail per instance execution |
| AI Metrics | Prometheus | Per-model: call count, token usage, latency, cost |

### AI Prometheus Metrics

| Metric | Type | Labels |
|---|---|---|
| `bpmn_ai_calls_total` | Counter | model, provider, success |
| `bpmn_ai_tokens_total` | Counter | model, type (input/output) |
| `bpmn_ai_latency_ms` | Histogram | model |
| `bpmn_ai_cost_usd_total` | Counter | model |

---

## Fail-Safe Mechanisms

### Loop Detection

The `FailSafeManager` (`internal/engine/failsafe.go`) tracks:
```go
type FailSafeManager struct {
    loopCount    int
    maxLoops     int
    executionStart time.Time
    timeout      time.Duration
}
```

- **Loop limit**: If `loopCount > maxLoops` (default: 100), execution is aborted
- **Timeout**: If `time.Since(executionStart) > timeout` (default: 30s), execution is aborted
- **Correlation**: Loop count resets per `handleResult` invocation to prevent false positives on large processes

### Variable Sanitization

Process variables are validated on instance creation:
- **Name regex**: `^[a-zA-Z_][a-zA-Z0-9_]*$`
- **Recursion depth**: Max 3 levels of nested maps
- **Total size**: Max 1MB per variable set

---

## Thread Model

The engine uses a tree-based thread model for parallel execution:

```
Thread 0 (root)
├── Thread 1  (branch 0 from first parallel gateway)
│   ├── Thread 11 (branch 0 from nested parallel)
│   └── Thread 12 (branch 1 from nested parallel)
├── Thread 2  (branch 1 from first parallel gateway)
└── Thread 3  (branch 2 from first parallel gateway)
```

**Thread index formula:**
```go
threadIndex = parentThreadIdx * 10 + branchIndex + 1
```

Threads track:
- `ThreadIndex` — Unique identifier within the instance
- `ParentIndex` — Parent thread for convergence tracking
- `CurrentFlowID` — Last executed flow
- `State` — Active, completed, or closed

A parallel gateway converging waits until all incoming flows from its child threads have arrived (`areAllIncomingComplete()`).
