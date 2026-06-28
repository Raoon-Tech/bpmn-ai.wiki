# BPMN Elements

Complete reference of all supported BPMN 2.0 elements and their behavior in the engine.

---

## Events

### StartEvent

- **File**: `internal/element/events/start_end.go:13-49`
- **Action**: `ActionRoute` (pass-through)
- **Behavior**: Initiates process execution. Routes to outgoing sequence flow immediately.
- **XML**: `<startEvent id="start-1" />`

### EndEvent

- **File**: `internal/element/events/start_end.go:51-110`
- **Action**: `ActionComplete`
- **Behavior**: Marks the instance for completion. For sub-process exit, reads `subprocess_exit_flows` from `ExtensionData` and returns them in `FlowFilters`.
- **XML**:
```xml
<endEvent id="end-1">
  <terminateEventDefinition />
</endEvent>
```

### TerminateEvent

- **File**: `internal/element/events/terminate.go:10-42`
- **Action**: `ActionTerminate`
- **Behavior**: Immediately kills all threads. Instance transitions to `TERMINATED`. All active flows are cancelled.
- **XML**:
```xml
<endEvent id="terminate-1">
  <terminateEventDefinition />
</endEvent>
```

### TimerEvent

- **File**: `internal/element/events/timer.go:15-281`
- **Action**: `ActionWait` (with `ContinueAt` set)
- **Behavior**: 
  - If no timer value is set, acts as pass-through (`ActionRoute`)
  - Otherwise calculates the fire time via `CalculateSchedule()`
  - Sets variables: `timer_type`, `timer_value`, `timer_fire_at`
  - Instance stays in `WAITING` until the timer fires, then `Continue()` is called

**Supported timer types:**

| Type | Format | Example |
|---|---|---|
| Duration | ISO 8601 | `PT1H`, `P1DT30M`, `PT30S` |
| Date/Time | RFC 3339 / ISO 8601 | `2026-07-01T12:00:00Z` |
| Cycle (Cron) | 5-field cron or "every X" | `0 9 * * 1-5`, `every 30m` |

- **XML**:
```xml
<intermediateCatchEvent id="timer-1">
  <timerEventDefinition>
    <timeDuration>PT1H</timeDuration>
  </timerEventDefinition>
</intermediateCatchEvent>
```

### Timer Boundary Event

- **Behavior**: Scheduled when the attached activity enters `WAITING`. Creates a flow record + timer job. When the timer fires, `Continue()` resumes execution through the boundary's outgoing flow.
- **Interrupting** (`cancelActivity="true"`): Cancels attached activity flows via `cancelAttachedFlows()`
- **Non-interrupting** (`cancelActivity="false"`): Fires without cancellation
- **XML**:
```xml
<boundaryEvent id="timer-boundary-1" attachedToRef="user-task-1">
  <timerEventDefinition>
    <timeDuration>PT1H</timeDuration>
  </timerEventDefinition>
</boundaryEvent>
```

### MessageThrowEvent

- **File**: `internal/element/events/message_throw.go:10-48`
- **Action**: `ActionRoute` (pass-through)
- **Behavior**: Sets the `message_ref` variable and routes to the next element. The actual message delivery is handled externally via the `POST /api/v1/messages` endpoint.
- **XML**:
```xml
<intermediateThrowEvent id="msg-throw-1">
  <messageEventDefinition messageRef="order-created" />
</intermediateThrowEvent>
```

### MessageCatchEvent

- **File**: `internal/element/events/message_catch.go:10-47`
- **Action**: `ActionWait`
- **Behavior**: Instance transitions to `WAITING`. The engine searches active flows by `instanceID` + `messageRef` when `SendMessage()` is called. When matched, the flow is updated and `Continue()` resumes execution.
- **XML**:
```xml
<intermediateCatchEvent id="msg-catch-1">
  <messageEventDefinition messageRef="payment-received" />
</intermediateCatchEvent>
```

### Message Boundary Event

- **Behavior**: When the attached activity enters `WAITING`, `scheduleBoundaryTimers()` creates an active `FlowRecord` for the message catch boundary. `SendMessage()` can then find and trigger it.
- **XML**:
```xml
<boundaryEvent id="msg-boundary-1" attachedToRef="user-task-1">
  <messageEventDefinition messageRef="cancel-order" />
</boundaryEvent>
```

### ErrorEndEvent

- **File**: `internal/element/events/error_end.go:12-46`
- **Action**: `ActionThrowError`
- **Behavior**: Throws an error with an `errorCode`. The engine searches for a matching `ErrorCatchEvent` (see Error Catch below). If none is found, the instance transitions to `ERROR`.
- **XML**:
```xml
<endEvent id="error-end-1">
  <errorEventDefinition errorRef="order-failed" />
</endEvent>
```

### ErrorCatchEvent

- **File**: `internal/element/events/error_catch.go:11-44`
- **Action**: `ActionRoute`
- **Behavior**: 
  - **Boundary error catch** (on sub-process/activity): `AttachedToRef` set to the sub-process/activity ID. Engine searches by `AttachedToRef` + error code match.
  - **Error start event** (event sub-process): `AttachedToRef` is empty, catches global errors.
  - **Empty error code**: Acts as catch-all for any error code.

**Error search tiers** (in `findErrorCatch()` at `engine.go:1019-1051`):

1. **Parent sub-process boundary**: Extracts parent ID from element prefix (e.g., `sp-1.error-end-1` → `sp-1`)
2. **Direct attachment**: Searches by `AttachedToRef == elementID`
3. **Global error start**: Error catch with empty `AttachedToRef`

- **XML**:
```xml
<boundaryEvent id="error-catch-1" attachedToRef="sub-1">
  <errorEventDefinition errorRef="order-failed" />
</boundaryEvent>
```

### SignalThrowEvent

- **File**: `internal/element/events/signal_throw.go:11-43`
- **Action**: `ActionRoute` (pass-through)
- **Behavior**: Sets the `signal_ref` variable and routes to the next element. The actual signal broadcast is triggered externally via `POST /api/v1/signals`.
- **XML**:
```xml
<intermediateThrowEvent id="signal-throw-1">
  <signalEventDefinition signalRef="order-shipped" />
</intermediateThrowEvent>
```

### SignalCatchEvent

- **File**: `internal/element/events/signal_catch.go:10-41`
- **Action**: `ActionWait`
- **Behavior**: Instance transitions to `WAITING`. `SendSignal()` broadcasts a signal across all non-terminal instances, finds matching `SignalCatchEvent` by `signalRef`, and resumes execution. Empty `signalRef` catches all signals.
- **XML**:
```xml
<intermediateCatchEvent id="signal-catch-1">
  <signalEventDefinition signalRef="order-shipped" />
</intermediateCatchEvent>
```

---

## Gateways

### ExclusiveGateway

- **File**: `internal/element/gateways/exclusive.go:12-145`
- **Behavior**:
  - **Converging**: Pass-through — routes the incoming flow to the outgoing flow
  - **Diverging**: Evaluates `govaluate` conditions in order, takes the **first** matching branch

**Condition evaluation:**
```xml
<exclusiveGateway id="decision-1" default="flow-default">
  <sequenceFlow id="flow-1" sourceRef="decision-1" targetRef="task-1">
    <conditionExpression xsi:type="tFormalExpression">amount > 100</conditionExpression>
  </sequenceFlow>
  <sequenceFlow id="flow-default" sourceRef="decision-1" targetRef="task-2" />
</exclusiveGateway>
```

- If a condition evaluates to `true`, that branch is taken
- If no condition matches, the `default` flow is taken
- If no default flow exists, the **first** outgoing flow is taken

**govaluate expressions** support variables from the process context:
```go
expression, _ := govaluate.NewEvaluableExpression("amount > 100")
result, _ := expression.Evaluate(params) // returns bool
```

### ParallelGateway

- **File**: `internal/element/gateways/parallel.go:11-135`
- **Behavior**:
  - **Diverging**: Routes to **ALL** outgoing flows simultaneously. Each branch gets a new thread.
  - **Converging**: Waits until **ALL** incoming flows have arrived (`areAllIncomingComplete()`). Tracks via thread parent-child relationships.

**Thread creation on divergence:**
```go
threadIndex = parentThreadIdx * 10 + branchIndex + 1
```

- **XML**:
```xml
<parallelGateway id="fork-1" />
<parallelGateway id="join-1" />
```

### InclusiveGateway

- **File**: `internal/element/gateways/inclusive.go:12-138`
- **Behavior**:
  - **Converging**: Pass-through
  - **Diverging**: Evaluates `govaluate` conditions, takes **ALL** matching branches (unlike ExclusiveGateway which takes only the first match)

**Condition evaluation** works the same as ExclusiveGateway, but multiple branches can be active simultaneously:
```xml
<inclusiveGateway id="inc-decision-1">
  <sequenceFlow id="flow-1" sourceRef="inc-decision-1" targetRef="task-1">
    <conditionExpression>priority == "high"</conditionExpression>
  </sequenceFlow>
  <sequenceFlow id="flow-2" sourceRef="inc-decision-1" targetRef="task-2">
    <conditionExpression>type == "urgent"</conditionExpression>
  </sequenceFlow>
</inclusiveGateway>
```

If both conditions are true, both branches execute in parallel.

### EventBasedGateway

- **File**: `internal/element/gateways/event_based.go:16-117`
- **Behavior**:
  - Arms the gateway (sets `eventbased_gateway_armed` variable)
  - Waits for the first event to fire
  - `CheckAndResolve()` uses a mutex (`gatewayMu`) to ensure **only the first branch proceeds** — race-safe
  - Sets `eventbased_gateway_resolved` and `eventbased_winning_element` variables

- **XML**:
```xml
<eventBasedGateway id="eb-gw-1" />
<intermediateCatchEvent id="timer-option-1">
  <timerEventDefinition>
    <timeDuration>PT1H</timeDuration>
  </timerEventDefinition>
</intermediateCatchEvent>
<intermediateCatchEvent id="msg-option-1">
  <messageEventDefinition messageRef="approval" />
</intermediateCatchEvent>
```

---

## Activities

### UserTask

- **File**: `internal/element/activities/user_task.go:11-71`
- **Action**: `ActionForm`
- **Behavior**:
  - Instance transitions to `WAITING`
  - Sets variables: `task_assignee`, `task_candidate_users`, `task_candidate_groups`
  - Boundary timers are scheduled when entering WAITING
  - Completed via `POST /api/v1/tasks/{id}/complete`

- **XML**:
```xml
<userTask id="review-1" name="Review Order" bpmn:assignee="john">
  <extensionElements>
    <bpmn:taskAssignee>john</bpmn:taskAssignee>
    <bpmn:candidateUsers>alice,bob</bpmn:candidateUsers>
    <bpmn:candidateGroups>managers</bpmn:candidateGroups>
  </extensionElements>
</userTask>
```

- **API**: `GET /api/v1/cases/{id}/tasks` lists pending user tasks

### ScriptTask

- **File**: `internal/element/activities/script_task.go:15-151`
- **Action**: `ActionRoute`
- **Behavior**: Evaluates `govaluate` expressions. Supports these `scriptType` variants:

| scriptType | Behavior | Example |
|---|---|---|
| `business_rule` | Evaluate expression, store result in `script_result` | `amount > 1000 ? "high" : "low"` |
| `change_field` | Parse `field=value`, set that variable | `status=approved` |
| `assign_team` | Set `assigned_team` variable | `support` |
| `assign_user` | Set `assigned_user` variable | `john` |
| `add_related` | Set `related_entity` variable | `order-123` |
| (none/default) | Evaluate as plain expression | `5 + 3 * 2` |

- **XML**:
```xml
<scriptTask id="script-1" name="Calculate" scriptType="business_rule">
  <script>amount > 1000 ? "high" : "low"</script>
</scriptTask>
```

### ServiceTask

- **File**: `internal/element/activities/service_task.go:11-57`
- **Action**: `ActionQueue`
- **Behavior**:
  - Creates a job in the async job queue
  - Process **continues immediately** without waiting — non-blocking
  - The job runs asynchronously via the worker pool
  - Used for integrations, side-effects, fire-and-forget operations

- **XML**:
```xml
<serviceTask id="svc-1" name="Send Email" />
```

### SubProcess

- **File**: `internal/element/activities/subprocess.go:11-43`
- **Action**: `ActionRoute` with `FlowFilters`
- **Behavior**:
  - Routes into the internal start event via synthetic entry flow `{id}_sp_entry`
  - Inner elements are flattened with `{subID}.{origID}` prefix at parse time
  - On completion, routes back to the sub-process's outgoing flows

- **XML**:
```xml
<subProcess id="sp-1">
  <startEvent id="sp-start" />
  <endEvent id="sp-end" />
</subProcess>
```

### CallActivity

- **File**: `internal/element/activities/call_activity.go:11-49`
- **Action**: `ActionCallActivity` (engine handles the actual loading)
- **Behavior**:
  - References another process definition in the store via `calledElement`
  - At runtime, loads the called process, flattens elements with `ca-{id}.` prefix
  - Executes the called process inline (sub-process semantics)
  - Routes back to the CallActivity's outgoing flows on completion

- **XML**:
```xml
<callActivity id="call-1" name="Validate Order" calledElement="order-validation" />
```

---

## Flows

### SequenceFlow

- **File**: `internal/element/flows/sequence.go:11-75`
- **Action**: `ActionRoute` (pass-through)
- **Behavior**:
  - Reads `sourceRef` / `targetRef` from `ExtensionData`
  - Passes execution to the target element
  - Conditions are evaluated by the gateway, not by the flow itself

- **XML**:
```xml
<sequenceFlow id="flow-1" sourceRef="start-1" targetRef="task-1" />
```

### Synthetic Flows

The engine creates synthetic flows for routing continuity:

| Suffix | Purpose |
|---|---|
| `_sp_entry` | Routes from sub-process element to internal start event |
| `_synth` | Used for sequence flow continuity |
| `ca-{id}.entry` | Routes from call activity to called process start event |

These flows are never in the original BPMN XML — they are created during flattening.

---

## AITask

See [AI Integration](./AI-Integration) for the complete reference.

The AITask is defined in BPMN XML as a `<scriptTask>` with `scriptType="ai"`:

```xml
<scriptTask id="ai-task-1" name="Analyze Document" scriptType="ai">
  <extensionElements>
    <bpmn:model>gpt-4o</bpmn:model>
    <bpmn:profile>auto</bpmn:profile>
    <bpmn:systemPrompt>You are a document analyst.</bpmn:systemPrompt>
    <bpmn:promptRef>document-analysis@2</bpmn:promptRef>
    <bpmn:tools>search-docs,calculator</bpmn:tools>
    <bpmn:outputSchema>{...}</bpmn:outputSchema>
    <bpmn:rag>default</bpmn:rag>
  </extensionElements>
</scriptTask>
```

---

## Element Execution Flow Diagram

```
Engine
  │
  ├─ executeElement()
  │   ├─ registry.Get(elemDef)     → returns Element (StartEvent, AITask, etc.)
  │   ├─ execCtx = ExecutionContext  → instance, flow, variables, store
  │   └─ element.Execute(ctx, execCtx)  → returns ExecutionResult
  │
  └─ handleResult(result)
      ├─ ActionRoute      → router.Route() → enqueue next flows
      ├─ ActionWait/Form  → WAITING state → scheduleBoundaryTimers()
      ├─ ActionComplete   → TryComplete()
      ├─ ActionError      → ERROR state
      ├─ ActionThrowError → findErrorCatch() → route to catch or ERROR
      ├─ ActionTerminate  → TERMINATED state
      ├─ ActionCallActivity → flatten + execute called process
      ├─ ActionQueue      → create job → route immediately
      └─ ActionSkip       → no-op
```

---

## Element Registration

All elements are registered in `cmd/engine/main.go:68-88`:

```go
registry := engine.NewElementRegistry()

// Events
registry.Register(bpmn.ElementTypeStartEvent, events.NewStartEvent)
registry.Register(bpmn.ElementTypeEndEvent, events.NewEndEvent)
registry.Register(bpmn.ElementTypeTerminateEvent, events.NewTerminateEvent)
registry.Register(bpmn.ElementTypeTimerEvent, events.NewTimerEvent)
registry.Register(bpmn.ElementTypeMessageThrow, events.NewMessageThrowEvent)
registry.Register(bpmn.ElementTypeMessageCatch, events.NewMessageCatchEvent)
registry.Register(bpmn.ElementTypeErrorEnd, events.NewErrorEndEvent)
registry.Register(bpmn.ElementTypeErrorCatch, events.NewErrorCatchEvent)
registry.Register(bpmn.ElementTypeSignalThrow, events.NewSignalThrowEvent)
registry.Register(bpmn.ElementTypeSignalCatch, events.NewSignalCatchEvent)

// Gateways
registry.Register(bpmn.ElementTypeExclusiveGateway, gateways.NewExclusiveGateway)
registry.Register(bpmn.ElementTypeParallelGateway, gateways.NewParallelGateway)
registry.Register(bpmn.ElementTypeInclusiveGateway, gateways.NewInclusiveGateway)
registry.Register(bpmn.ElementTypeEventBasedGateway, gateways.NewEventBasedGateway)

// Activities
registry.Register(bpmn.ElementTypeUserTask, activities.NewUserTask)
registry.Register(bpmn.ElementTypeScriptTask, activities.NewScriptTask)
registry.Register(bpmn.ElementTypeServiceTask, activities.NewServiceTask)
registry.Register(bpmn.ElementTypeSubProcess, activities.NewSubProcess)
registry.Register(bpmn.ElementTypeCallActivity, activities.NewCallActivity)
registry.Register(bpmn.ElementTypeAITask, activities.NewAITaskConstructor(...))

// Flows
registry.Register(bpmn.ElementTypeSequenceFlow, flows.NewSequenceFlow)
```
