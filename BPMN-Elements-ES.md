# Elementos BPMN

Referencia completa de todos los elementos BPMN 2.0 soportados y su comportamiento en el motor.

---

## Eventos

### StartEvent

- **Archivo**: `internal/element/events/start_end.go:13-49`
- **Acción**: `ActionRoute` (paso directo)
- **Comportamiento**: Inicia la ejecución del proceso. Enruta al flujo de secuencia saliente inmediatamente.
- **XML**: `<startEvent id="start-1" />`

### EndEvent

- **Archivo**: `internal/element/events/start_end.go:51-110`
- **Acción**: `ActionComplete`
- **Comportamiento**: Marca la instancia para finalización. Para salida de subproceso, lee `subprocess_exit_flows` de `ExtensionData` y los devuelve en `FlowFilters`.

### TerminateEvent

- **Archivo**: `internal/element/events/terminate.go:10-42`
- **Acción**: `ActionTerminate`
- **Comportamiento**: Mata inmediatamente todos los hilos. La instancia transiciona a `TERMINATED`. Todos los flujos activos se cancelan.

### TimerEvent

- **Archivo**: `internal/element/events/timer.go:15-281`
- **Acción**: `ActionWait` (con `ContinueAt` establecido)
- **Comportamiento**: 
  - Sin valor de temporizador: actúa como paso directo (`ActionRoute`)
  - Con valor: calcula el tiempo de disparo mediante `CalculateSchedule()`
  - Establece variables: `timer_type`, `timer_value`, `timer_fire_at`
  - La instancia permanece en `WAITING` hasta que el temporizador se dispara

**Tipos de temporizador soportados:**

| Tipo | Formato | Ejemplo |
|---|---|---|
| Duración | ISO 8601 | `PT1H`, `P1DT30M`, `PT30S` |
| Fecha/Hora | RFC 3339 / ISO 8601 | `2026-07-01T12:00:00Z` |
| Ciclo (Cron) | Cron de 5 campos o "every X" | `0 9 * * 1-5`, `every 30m` |

### Evento de Borde Timer

- **Comportamiento**: Se programa cuando la actividad adjunta entra en `WAITING`. Crea un registro de flujo + trabajo de temporizador. Cuando el temporizador se dispara, `Continue()` reanuda la ejecución a través del flujo saliente del borde.

### MessageThrowEvent

- **Archivo**: `internal/element/events/message_throw.go:10-48`
- **Acción**: `ActionRoute` (paso directo)
- **Comportamiento**: Establece la variable `message_ref` y enruta al siguiente elemento. La entrega real del mensaje se maneja externamente mediante el endpoint `POST /api/v1/messages`.

### MessageCatchEvent

- **Archivo**: `internal/element/events/message_catch.go:10-47`
- **Acción**: `ActionWait`
- **Comportamiento**: La instancia transiciona a `WAITING`. El motor busca flujos activos por `instanceID` + `messageRef` cuando se llama a `SendMessage()`. Al coincidir, el flujo se actualiza y `Continue()` reanuda la ejecución.

### Evento de Borde Message

- **Comportamiento**: Cuando la actividad adjunta entra en `WAITING`, `scheduleBoundaryTimers()` crea un `FlowRecord` activo para el borde de captura de mensaje. `SendMessage()` puede entonces encontrarlo y activarlo.

### ErrorEndEvent

- **Archivo**: `internal/element/events/error_end.go:12-46`
- **Acción**: `ActionThrowError`
- **Comportamiento**: Lanza un error con un `errorCode`. El motor busca un `ErrorCatchEvent` coincidente. Si no se encuentra, la instancia transiciona a `ERROR`.

### ErrorCatchEvent

- **Archivo**: `internal/element/events/error_catch.go:11-44`
- **Acción**: `ActionRoute`
- **Comportamiento**: 
  - **Borde de error** (en subproceso/actividad): `AttachedToRef` establecido al ID del subproceso/actividad. El motor busca por `AttachedToRef` + código de error.
  - **Evento start de error** (subproceso de evento): `AttachedToRef` vacío, captura errores globales.
  - **Código de error vacío**: Actúa como captura-todo para cualquier código de error.

### SignalThrowEvent

- **Archivo**: `internal/element/events/signal_throw.go:11-43`
- **Acción**: `ActionRoute` (paso directo)
- **Comportamiento**: Establece la variable `signal_ref` y enruta al siguiente elemento. La transmisión real de la señal se activa externamente mediante `POST /api/v1/signals`.

### SignalCatchEvent

- **Archivo**: `internal/element/events/signal_catch.go:10-41`
- **Acción**: `ActionWait`
- **Comportamiento**: La instancia transiciona a `WAITING`. `SendSignal()` transmite una señal a través de todas las instancias no terminales, encuentra `SignalCatchEvent` coincidente por `signalRef`, y reanuda la ejecución. `signalRef` vacío captura todas las señales.

---

## Compuertas (Gateways)

### ExclusiveGateway

- **Archivo**: `internal/element/gateways/exclusive.go:12-145`
- **Comportamiento**:
  - **Convergente**: Paso directo — enruta el flujo entrante al flujo saliente
  - **Divergente**: Evalúa condiciones `govaluate` en orden, toma la **primera** rama coincidente

**Evaluación de condiciones:**
```xml
<exclusiveGateway id="decision-1" default="flow-default">
  <sequenceFlow id="flow-1" sourceRef="decision-1" targetRef="task-1">
    <conditionExpression xsi:type="tFormalExpression">amount > 100</conditionExpression>
  </sequenceFlow>
  <sequenceFlow id="flow-default" sourceRef="decision-1" targetRef="task-2" />
</exclusiveGateway>
```

- Si una condición evalúa a `true`, esa rama se toma
- Si ninguna condición coincide, se toma el flujo `default`
- Si no hay flujo predeterminado, se toma el **primer** flujo saliente

### ParallelGateway

- **Archivo**: `internal/element/gateways/parallel.go:11-135`
- **Comportamiento**:
  - **Divergente**: Enruta a **TODOS** los flujos salientes simultáneamente. Cada rama obtiene un nuevo hilo.
  - **Convergente**: Espera hasta que **TODOS** los flujos entrantes hayan llegado (`areAllIncomingComplete()`).

**Creación de hilos en divergencia:**
```go
threadIndex = parentThreadIdx * 10 + branchIndex + 1
```

### InclusiveGateway

- **Archivo**: `internal/element/gateways/inclusive.go:12-138`
- **Comportamiento**:
  - **Convergente**: Paso directo
  - **Divergente**: Evalúa condiciones `govaluate`, toma **TODAS** las ramas coincidentes (a diferencia de ExclusiveGateway que toma solo la primera coincidencia)

### EventBasedGateway

- **Archivo**: `internal/element/gateways/event_based.go:16-117`
- **Comportamiento**:
  - Arma la compuerta (establece variable `eventbased_gateway_armed`)
  - Espera a que se dispare el primer evento
  - `CheckAndResolve()` usa un mutex (`gatewayMu`) para asegurar que **solo la primera rama** proceda — seguro contra condiciones de carrera
  - Establece variables `eventbased_gateway_resolved` y `eventbased_winning_element`

---

## Actividades

### UserTask

- **Archivo**: `internal/element/activities/user_task.go:11-71`
- **Acción**: `ActionForm`
- **Comportamiento**:
  - La instancia transiciona a `WAITING`
  - Establece variables: `task_assignee`, `task_candidate_users`, `task_candidate_groups`
  - Los temporizadores de borde se programan al entrar en WAITING
  - Se completa mediante `POST /api/v1/tasks/{id}/complete`

### ScriptTask

- **Archivo**: `internal/element/activities/script_task.go:15-151`
- **Acción**: `ActionRoute`
- **Comportamiento**: Evalúa expresiones `govaluate`. Soporta estas variantes de `scriptType`:

| scriptType | Comportamiento | Ejemplo |
|---|---|---|
| `business_rule` | Evalúa expresión, almacena resultado en `script_result` | `amount > 1000 ? "high" : "low"` |
| `change_field` | Analiza `campo=valor`, establece esa variable | `status=approved` |
| `assign_team` | Establece variable `assigned_team` | `support` |
| `assign_user` | Establece variable `assigned_user` | `john` |
| `add_related` | Establece variable `related_entity` | `order-123` |
| (ninguno/predet.) | Evalúa como expresión simple | `5 + 3 * 2` |

### ServiceTask

- **Archivo**: `internal/element/activities/service_task.go:11-57`
- **Acción**: `ActionQueue`
- **Comportamiento**:
  - Crea un trabajo en la cola de trabajos asíncrona
  - El proceso **continúa inmediatamente** sin esperar — no bloqueante
  - El trabajo se ejecuta asíncronamente mediante el pool de workers

### SubProcess

- **Archivo**: `internal/element/activities/subprocess.go:11-43`
- **Acción**: `ActionRoute` con `FlowFilters`
- **Comportamiento**:
  - Enruta al evento start interno mediante flujo de entrada sintético `{id}_sp_entry`
  - Los elementos internos se aplanan con prefijo `{subID}.{origID}` en tiempo de análisis
  - Al completarse, enruta de vuelta a los flujos salientes del subproceso

### CallActivity

- **Archivo**: `internal/element/activities/call_activity.go:11-49`
- **Acción**: `ActionCallActivity` (el motor maneja la carga real)
- **Comportamiento**:
  - Referencia otra definición de proceso en el almacén mediante `calledElement`
  - En tiempo de ejecución, carga el proceso llamado, aplana elementos con prefijo `ca-{id}.`
  - Ejecuta el proceso llamado en línea (semántica de subproceso)
  - Enruta de vuelta a los flujos salientes de CallActivity al completarse

### AITask

Ver [Integración de IA](./AI-Integration-ES) para la referencia completa.

El AITask se define en XML BPMN como un `<scriptTask>` con `scriptType="ai"`:

```xml
<scriptTask id="ai-task-1" name="Analizar Documento" scriptType="ai">
  <extensionElements>
    <bpmn:model>gpt-4o</bpmn:model>
    <bpmn:profile>auto</bpmn:profile>
    <bpmn:systemPrompt>Eres un analista de documentos.</bpmn:systemPrompt>
    <bpmn:promptRef>document-analysis@2</bpmn:promptRef>
    <bpmn:tools>search-docs,calculator</bpmn:tools>
    <bpmn:outputSchema>{...}</bpmn:outputSchema>
    <bpmn:rag>default</bpmn:rag>
  </extensionElements>
</scriptTask>
```

---

## Flujos

### SequenceFlow

- **Archivo**: `internal/element/flows/sequence.go:11-75`
- **Acción**: `ActionRoute` (paso directo)
- **Comportamiento**:
  - Lee `sourceRef` / `targetRef` de `ExtensionData`
  - Pasa la ejecución al elemento objetivo
  - Las condiciones son evaluadas por la compuerta, no por el flujo mismo

### Flujos Sintéticos

El motor crea flujos sintéticos para continuidad de enrutamiento:

| Sufijo | Propósito |
|---|---|
| `_sp_entry` | Enruta desde elemento subproceso al evento start interno |
| `_synth` | Usado para continuidad de flujo de secuencia |
| `ca-{id}.entry` | Enruta desde call activity al evento start del proceso llamado |

---

## Diagrama de Ejecución de Elementos

```
Motor
  │
  ├─ executeElement()
  │   ├─ registry.Get(elemDef)     → devuelve Element (StartEvent, AITask, etc.)
  │   ├─ execCtx = ExecutionContext → instancia, flujo, variables, almacén
  │   └─ element.Execute(ctx, execCtx) → devuelve ExecutionResult
  │
  └─ handleResult(result)
      ├─ ActionRoute      → router.Route() → encolar siguientes flujos
      ├─ ActionWait/Form  → estado WAITING → scheduleBoundaryTimers()
      ├─ ActionComplete   → TryComplete()
      ├─ ActionError      → estado ERROR
      ├─ ActionThrowError → findErrorCatch() → enrutar a captura o ERROR
      ├─ ActionTerminate  → estado TERMINATED
      ├─ ActionCallActivity → aplanar + ejecutar proceso llamado
      ├─ ActionQueue      → crear trabajo → enrutar inmediatamente
      └─ ActionSkip       → no operación
```

---

## Registro de Elementos

Todos los elementos se registran en `cmd/engine/main.go:68-88`:

```go
registry := engine.NewElementRegistry()

// Eventos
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

// Compuertas
registry.Register(bpmn.ElementTypeExclusiveGateway, gateways.NewExclusiveGateway)
registry.Register(bpmn.ElementTypeParallelGateway, gateways.NewParallelGateway)
registry.Register(bpmn.ElementTypeInclusiveGateway, gateways.NewInclusiveGateway)
registry.Register(bpmn.ElementTypeEventBasedGateway, gateways.NewEventBasedGateway)

// Actividades
registry.Register(bpmn.ElementTypeUserTask, activities.NewUserTask)
registry.Register(bpmn.ElementTypeScriptTask, activities.NewScriptTask)
registry.Register(bpmn.ElementTypeServiceTask, activities.NewServiceTask)
registry.Register(bpmn.ElementTypeSubProcess, activities.NewSubProcess)
registry.Register(bpmn.ElementTypeCallActivity, activities.NewCallActivity)
registry.Register(bpmn.ElementTypeAITask, activities.NewAITaskConstructor(...))

// Flujos
registry.Register(bpmn.ElementTypeSequenceFlow, flows.NewSequenceFlow)
```
