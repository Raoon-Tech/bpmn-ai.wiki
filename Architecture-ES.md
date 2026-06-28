# Arquitectura

Inmersión profunda en la arquitectura del motor BPMN-AI, modelo de ejecución y decisiones de diseño.

---

## Bucle de Ejecución Central

El corazón del motor es un **bucle de ejecución iterativo** (`runLoop` en `internal/engine/engine.go:337`) — no recursivo. Esto evita el desbordamiento de pila en grafos de proceso profundos y permite la ejecución paralela de ramas.

### Cómo Funciona

```
┌─────────────────────────────────────────────────────────┐
│                     runLoop()                             │
│                                                          │
│  ┌──────────────┐    ┌──────────┐    ┌───────────────┐  │
│  │   workCh     │───▶│  Worker  │───▶│   resultCh    │  │
│  │ (items de    │    │(goroutine)│   │  (resultados)  │  │
│  │  trabajo)    │    └──────────┘    └───────┬───────┘  │
│  └──────────────┘                            │          │
│                                              ▼          │
│                                       ┌────────────┐    │
│                                       │handleResult │    │
│                                       │(despachador │    │
│                                       │ de acciones)│    │
│                                       └──────┬─────┘    │
│                                              │          │
│                                   ┌──────────┴─────┐   │
│                                   │ router.Route() │   │
│                                   │ (siguientes     │   │
│                                   │  flujos)        │   │
│                                   └──────────┬─────┘   │
│                                              │          │
│                                   ┌──────────▼──────┐  │
│                                   │ enqueueFlow()    │  │
│                                   │→ workCh (repite) │  │
│                                   └─────────────────┘  │
│                                                          │
│              Cuando pending == 0 → finalizeInstance()    │
└─────────────────────────────────────────────────────────┘
```

**Paso a paso:**

1. **Creación de contexto** — Un `context.WithTimeout` envuelve toda la ejecución con `ExecutionTimeout` (predeterminado: 30s)
2. **Gestor a prueba de fallos** — Creado para rastrear iteraciones del bucle y detectar procesos descontrolados
3. **Configuración de canales** — Tres canales: `workCh` (items de trabajo), `resultCh` (resultados de ejecución), `errCh` (errores fatales)
4. **Creación de workers** — Se inician `WorkerCount` goroutines, cada una ejecutando `worker()`
5. **Bucle principal de despacho** — Un `for { select {} }` lee de `resultCh` y `errCh`
6. **Manejo de resultados** — `handleResult()` ejecuta la acción devuelta por cada elemento (ruta, espera, completar, error, etc.)
7. **Enrutamiento de flujo** — `router.Route()` determina qué elementos vienen a continuación
8. **Encolar** — Los siguientes flujos se envían de vuelta a `workCh` para ejecución
9. **Finalización** — Cuando `pending == 0`, la instancia transiciona a COMPLETED

### Función Worker

Cada worker toma elementos de `workCh`, llama a `executeElement()`, y envía resultados a `resultCh`. Los workers no comparten estado — todos los datos fluyen a través de canales.

### executeElement

1. Busca la definición del elemento en la definición del proceso
2. Obtiene el elemento ejecutable del registro (`ElementRegistry.Get()`)
3. Crea un `ExecutionContext` (instancia, flujo, almacén, registrador)
4. Llama a `execElement.Execute(ctx, execCtx)` — despacho polimórfico
5. Registra la duración, emite eventos de observabilidad

---

## Despachador de Acciones (`handleResult`)

Cada elemento BPMN devuelve un `ExecutionResult` con un campo `Action`. El método `handleResult` del motor actúa como despachador:

| Acción | Comportamiento |
|---|---|
| `ActionRoute` | Enrutar a los siguientes flujos mediante `router.Route()`. Si hay múltiples flujos, crear hilos hijos. |
| `ActionWait` / `ActionForm` | Transicionar instancia a `WAITING`. Programar trabajos de temporizador de borde. |
| `ActionComplete` | Finalizar instancia (evento end) |
| `ActionError` | Transicionar a estado `ERROR` |
| `ActionThrowError` | Buscar `ErrorCatchEvent` coincidente y enrutar allí |
| `ActionTerminate` | Matar todos los hilos, transicionar a `TERMINATED` |
| `ActionCallActivity` | Cargar proceso llamado, aplanar elementos con prefijo `ca-{id}.`, ejecutar |
| `ActionQueue` | Crear trabajo asíncrono en cola para ServiceTask, luego enrutar inmediatamente |
| `ActionSkip` | No operación (paso directo) |

---

## Enrutador de Flujo

El `FlowRouter` (`internal/engine/router.go:11-100`) determina qué elementos vienen después de un elemento completado:

- **Flujo de secuencia** → seguir a `targetRef`
- **Compuerta paralela (divergente)** → enrutar a TODOS los flujos salientes
- **Compuerta exclusiva** → evaluar condiciones, elegir la rama coincidente
- **Compuerta inclusiva** → evaluar condiciones, elegir TODAS las ramas coincidentes
- **Compuerta basada en eventos** → armar la compuerta, esperar el primer evento
- **Subproceso** → enrutar al evento start interno mediante flujo de entrada sintético
- **Captura de error** → enrutar al elemento capturador

**Gestión de hilos:** Cuando una compuerta divergente produce múltiples ramas, el enrutador crea hilos hijos:

```go
threadIndex = parentThreadIdx * 10 + branchIndex + 1
```

Esta fórmula asegura IDs de hilo únicos y preserva relaciones padre-hijo para el seguimiento de convergencia.

---

## Patrón de Registro de Elementos

`ElementRegistry` (`internal/engine/registry.go:14-64`) implementa el patrón **Factory + Registry**. Los elementos nunca están codificados en el bucle del motor.

```go
type ElementRegistry struct {
    constructors map[bpmn.ElementType]ElementConstructor
}

// Registrar un constructor para un tipo de elemento
registry.Register(bpmn.ElementTypeStartEvent, events.NewStartEvent)
registry.Register(bpmn.ElementTypeAITask, activities.NewAITaskConstructor(...))

// En tiempo de ejecución:
execElement, _ := registry.Get(elemDef)
result := execElement.Execute(ctx, execCtx)
```

Los 19+ tipos de elementos se registran explícitamente en `cmd/engine/main.go:68-88`.

---

## Aplanamiento de Subprocesos y Call Activity

BPMN soporta procesos anidados mediante SubProcess y CallActivity. El motor maneja esto **aplanando** elementos con IDs prefijados para evitar recursión.

### SubProcess (aplanamiento en tiempo de análisis)

Cuando el analizador XML encuentra un `<subProcess>`, hace lo siguiente:

1. Extrae el XML interno mediante `xml:",innerxml"` — evita recursión a través de `Parse()` (que causaría bucles infinitos)
2. Crea un prefijo: `{subProcessID}.` (ej., `sp-1.`)
3. Prefija todos los IDs de elementos internos: `sp-1.sp-start`, `sp-1.task-1`, `sp-1.sp-end`
4. Prefija todas las referencias de flujo fuente/destino internas
5. Crea un flujo de entrada sintético `{id}_sp_entry` desde subproceso → evento start interno
6. Registra el ID prefijado del evento end interno como `SubProcessEnd`

### Call Activity (aplanamiento en tiempo de ejecución)

A diferencia de SubProcess (aplanado en tiempo de análisis), el aplanamiento de CallActivity ocurre en **tiempo de ejecución** porque el proceso llamado puede variar:

1. El motor recibe `ActionCallActivity` del elemento
2. Carga el proceso llamado del almacén por el atributo `calledElement`
3. Crea prefijo: `ca-{callActivityID}.` (ej., `ca-call-1.`)
4. Prefija todos los IDs de elementos y referencias de flujo
5. Crea flujo de entrada sintético `{prefix}entry` → evento start del proceso llamado
6. Añade los flujos salientes de la call activity (excluyendo sintéticos) al evento end del proceso llamado
7. Establece `subprocess_exit_flows` en `ExtensionData` para el enrutamiento de salida

---

## Eventos de Borde (Boundary)

Los eventos de borde se adjuntan a actividades (UserTask, SubProcess, ServiceTask) y se disparan cuando se cumple una condición.

### Programación

Cuando una actividad devuelve `ActionWait`/`ActionForm` (ej., UserTask), el motor llama a `scheduleBoundaryTimers()`:

### Interrumpente vs No Interrumpente

- **Interrumpente** (`cancelActivity="true"`, predeterminado): Cancela los flujos activos de la actividad adjunta mediante `cancelAttachedFlows()`, enruta a través del flujo saliente del borde
- **No interrumpente** (`cancelActivity="false"`): Se dispara sin cancelar la actividad adjunta — ambos continúan en paralelo

### Bordes de Error

Cuando un `ErrorEndEvent` lanza un error, `findErrorCatch()` busca en tres niveles:

1. **Borde de subproceso padre** — Extrae el ID del subproceso padre del prefijo del ID del elemento (ej., `sp-1.error-end-1` → `sp-1`)
2. **Adjunto directo** — Captura de error con `AttachedToRef == elementID`
3. **Eventos start de error globales** — Captura de error con `AttachedToRef` vacío

El código de error vacío actúa como captura-todo.

---

## Máquina de Estados

Definida en `internal/process/state.go:20-28`.

| Desde | Hasta | Disparador |
|---|---|---|
| CREATED | IN_PROGRESS | El motor inicia la ejecución |
| CREATED | ERROR | Fallo de análisis o inicialización |
| IN_PROGRESS | WAITING | UserTask, MessageCatch, SignalCatch, TimerEvent |
| IN_PROGRESS | SUSPENDED | Llamada API externa |
| IN_PROGRESS | COMPLETED | Todos los hilos alcanzan eventos end |
| IN_PROGRESS | ERROR | Error de ejecución de elemento, lanzamiento de error no manejado |
| IN_PROGRESS | TERMINATED | TerminateEvent o terminación manual |
| WAITING | IN_PROGRESS | Tarea completada, mensaje recibido, señal transmitida, temporizador disparado |
| WAITING | TERMINATED | TerminateEvent |
| WAITING | ERROR | Lanzamiento de error dirigido a esta instancia |
| SUSPENDED | IN_PROGRESS | Llamada API de reanudación |
| ERROR | IN_PROGRESS | Llamada API de reintento |

El método `TryComplete()` usa `sync.Once` para la transición a COMPLETED segura para hilos y de una sola vez.

---

## Sistema de Cola de Trabajos

La cola de trabajos (`internal/queue/`) maneja el trabajo asíncrono:

- **Pool de workers** — Busca trabajos pendientes en intervalos configurables
- **Política de reintento** — Retroexponencial: `BaseDelay * 2^retryCount`, `MaxRetries` configurable, `MaxDelay`, jitter opcional (1/4 de adición aleatoria)
- **Cola de mensajes muertos** — Almacena trabajos que excedieron todos los intentos de reintento, emite `EventJobDead`
- **Tipos de trabajos** — `"timer_continue"` (eventos de borde de temporizador), extensible para tareas asíncronas personalizadas

### Ciclo de Vida del Trabajo

```
Pending → Running → Completed
    ↓                  ↓
   Failed (reintento) Dead (DLQ)
```

---

## Capa de Almacenamiento

### Segregación de Interfaces (ISP)

Tres niveles de interfaces de almacén aseguran que cada capa solo vea lo que necesita:

```
Store (interfaz completa) → EngineStore (necesidades del motor) → ElementStore (necesidades de elementos)
```

### Implementaciones

| Implementación | Archivo | Uso |
|---|---|---|
| En memoria | `pkg/store/memory/store.go` | Pruebas, desarrollo |
| PostgreSQL | `pkg/store/sql/store.go` | Producción |

---

## Sistema de Configuración

`config/config.go` define la configuración completa con anulaciones de variables de entorno:

| Sección | Configuraciones Clave | Predeterminado |
|---|---|---|
| Servidor | Host, Puerto, Read/WriteTimeout, TLS | `0.0.0.0:8080`, 15s/30s |
| Base de datos | URL, MaxConns, MinConns | `postgres://...`, 25/5 |
| Motor | WorkerCount, MaxLoops, ExecutionTimeout | 4, 100, 30s |
| IA | Proveedor, Modelo, MaxTokens, Perfil | `openai`, `gpt-4o`, 4096, `auto` |
| Caché IA | Activado, TTL, Tipo | desactivado, 5min, memoria |
| Registro | Nivel (debug/info/warn/error), Formato (json/text) | `info`, `json` |
| Auditoría | Activado, Dir | true, `./data/audit` |

---

## Observabilidad

| Sistema | Tecnología | Detalles |
|---|---|---|
| Registro | slog (stdlib) | Salida JSON estructurada, niveles: debug → error |
| Métricas | Prometheus client_golang | Contadores, histogramas para motor + IA |
| Eventos | Despachador personalizado | Pub/sub para eventos de ejecución |
| Auditoría | Escritor basado en archivos | Rastro de auditoría JSON por ejecución de instancia |
| Métricas de IA | Prometheus | Por modelo: conteo de llamadas, uso de tokens, latencia, costo |

### Métricas Prometheus de IA

| Métrica | Tipo | Etiquetas |
|---|---|---|
| `bpmn_ai_calls_total` | Contador | modelo, proveedor, éxito |
| `bpmn_ai_tokens_total` | Contador | modelo, tipo (entrada/salida) |
| `bpmn_ai_latency_ms` | Histograma | modelo |
| `bpmn_ai_cost_usd_total` | Contador | modelo |

---

## Mecanismos a Prueba de Fallos

### Detección de Bucles

El `FailSafeManager` (`internal/engine/failsafe.go`) rastrea:
```go
type FailSafeManager struct {
    loopCount      int
    maxLoops       int
    executionStart time.Time
    timeout        time.Duration
}
```

- **Límite de bucle**: Si `loopCount > maxLoops` (predeterminado: 100), la ejecución se aborta
- **Tiempo de espera**: Si `time.Since(executionStart) > timeout` (predeterminado: 30s), la ejecución se aborta

### Saneamiento de Variables

Las variables de proceso se validan en la creación de la instancia:
- **Expresión regular de nombre**: `^[a-zA-Z_][a-zA-Z0-9_]*$`
- **Profundidad de recursión**: Máximo 3 niveles de mapas anidados
- **Tamaño total**: Máximo 1MB por conjunto de variables

---

## Modelo de Hilos

El motor usa un modelo de hilos basado en árbol para ejecución paralela:

```
Hilo 0 (raíz)
├── Hilo 1  (rama 0 de primera compuerta paralela)
│   ├── Hilo 11 (rama 0 de paralelo anidado)
│   └── Hilo 12 (rama 1 de paralelo anidado)
├── Hilo 2  (rama 1 de primera compuerta paralela)
└── Hilo 3  (rama 2 de primera compuerta paralela)
```

**Fórmula de índice de hilo:**
```go
threadIndex = parentThreadIdx * 10 + branchIndex + 1
```

Los hilos rastrean:
- `ThreadIndex` — Identificador único dentro de la instancia
- `ParentIndex` — Hilo padre para seguimiento de convergencia
- `CurrentFlowID` — Último flujo ejecutado
- `State` — Activo, completado o cerrado
