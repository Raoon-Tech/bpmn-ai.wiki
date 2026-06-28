# Referencia de API

Documentación completa de la API REST expuesta por el motor BPMN-AI.

---

## URL Base

Todos los endpoints de la API se sirven bajo `http://{host}:{port}/api/v1/` (predeterminado: `http://localhost:8080/api/v1/`).

---

## Salud y Disponibilidad

### GET /health

Devuelve el estado de salud del motor.

**Respuesta:**
```json
{
  "status": "ok",
  "timestamp": "2026-06-28T12:00:00Z"
}
```

### GET /ready

Devuelve el estado de disponibilidad (conexión a base de datos, etc.).

**Respuesta:**
```json
{
  "status": "ok",
  "database": "connected",
  "timestamp": "2026-06-28T12:00:00Z"
}
```

### GET /metrics

Endpoint de métricas Prometheus (expuesto por `promhttp.Handler`).

---

## Gestión de Procesos

### POST /api/v1/processes

Subir y desplegar una definición de proceso BPMN.

**Solicitud:** `multipart/form-data`
```
file: <bpmn.xml> (requerido)
```

**Respuesta (201 Created):**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Procesamiento de Pedidos",
  "created_at": "2026-06-28T12:00:00Z"
}
```

**Errores:**
| Estado | Descripción |
|---|---|
| 400 | XML BPMN inválido |
| 400 | No se proporcionó archivo |
| 422 | Error de validación BPMN |
| 500 | Error interno del servidor |

### GET /api/v1/processes

Listar todos los procesos desplegados.

**Respuesta (200 OK):**
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "Procesamiento de Pedidos",
    "created_at": "2026-06-28T12:00:00Z"
  }
]
```

### GET /api/v1/processes/{id}

Obtener detalles de la definición del proceso.

**Respuesta (200 OK):**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Procesamiento de Pedidos",
  "created_at": "2026-06-28T12:00:00Z"
}
```

---

## Gestión de Casos (Instancias)

### POST /api/v1/processes/{id}/start

Iniciar un nuevo caso (instancia de proceso).

**Cuerpo de la Solicitud:**
```json
{
  "variables": {
    "order_id": "ORD-12345",
    "customer_email": "john@ejemplo.com",
    "amount": 250.00
  }
}
```

**Respuesta (201 Created):**
```json
{
  "id": "660e8400-e29b-41d4-a716-446655440001",
  "process_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "IN_PROGRESS",
  "created_at": "2026-06-28T12:00:00Z"
}
```

### GET /api/v1/cases

Listar todos los casos (instancias de proceso). Parámetros de consulta:

| Parámetro | Tipo | Descripción |
|---|---|---|
| `status` | string | Filtrar por estado (CREATED, IN_PROGRESS, WAITING, COMPLETED, ERROR, TERMINATED) |
| `limit` | integer | Máximo de resultados (predeterminado: 50) |
| `offset` | integer | Desplazamiento de paginación (predeterminado: 0) |

**Respuesta (200 OK):**
```json
[
  {
    "id": "660e8400-e29b-41d4-a716-446655440001",
    "process_id": "550e8400-e29b-41d4-a716-446655440000",
    "status": "IN_PROGRESS",
    "created_at": "2026-06-28T12:00:00Z"
  }
]
```

### GET /api/v1/cases/{id}

Obtener detalles del caso con estado actual.

**Respuesta (200 OK):**
```json
{
  "id": "660e8400-e29b-41d4-a716-446655440001",
  "process_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Procesamiento de Pedidos",
  "status": "WAITING",
  "variables": {
    "order_id": "ORD-12345",
    "classify_parsed": {"category": "invoice", "confidence": 0.95},
    "ai_total_cost": 0.0025
  },
  "threads": [
    {"index": 0, "status": "active"}
  ],
  "created_at": "2026-06-28T12:00:00Z",
  "updated_at": "2026-06-28T12:00:05Z"
}
```

### GET /api/v1/cases/{id}/tasks

Listar tareas de usuario pendientes para un caso.

**Respuesta (200 OK):**
```json
[
  {
    "id": "770e8400-e29b-41d4-a716-446655440002",
    "case_id": "660e8400-e29b-41d4-a716-446655440001",
    "element_id": "review-1",
    "element_name": "Revisar Pedido",
    "assignee": "john",
    "candidate_users": ["alice", "bob"],
    "candidate_groups": ["managers"],
    "status": "WAITING",
    "created_at": "2026-06-28T12:00:03Z"
  }
]
```

### GET /api/v1/cases/{id}/history

Obtener historial de ejecución de un caso.

**Respuesta (200 OK):**
```json
[
  {
    "element_id": "start-1",
    "element_type": "startEvent",
    "action": "ROUTE",
    "duration_ms": 5,
    "timestamp": "2026-06-28T12:00:00Z"
  },
  {
    "element_id": "classify",
    "element_type": "aiTask",
    "action": "ROUTE",
    "duration_ms": 1234,
    "timestamp": "2026-06-28T12:00:01Z"
  }
]
```

### GET /api/v1/cases/{id}/diagram

Obtener el diagrama BPMN de la definición del proceso de un caso.

**Respuesta (200 OK):** Contenido XML de la definición del proceso.

---

## Operaciones de Tareas

### POST /api/v1/tasks/{id}/claim

Reclamar una tarea de usuario (asignar al usuario actual).

**Cuerpo de la Solicitud:**
```json
{
  "user": "john"
}
```

**Respuesta (200 OK):**
```json
{
  "id": "770e8400-e29b-41d4-a716-446655440002",
  "status": "CLAIMED",
  "assignee": "john"
}
```

### POST /api/v1/tasks/{id}/complete

Completar una tarea de usuario y continuar la ejecución del proceso.

**Cuerpo de la Solicitud:**
```json
{
  "variables": {
    "approved": true,
    "review_notes": "Se ve bien, proceder"
  }
}
```

**Respuesta (200 OK):**
```json
{
  "id": "770e8400-e29b-41d4-a716-446655440002",
  "status": "COMPLETED",
  "case_status": "IN_PROGRESS"
}
```

---

## Correlación de Mensajes

### POST /api/v1/messages

Enviar un mensaje a una instancia de proceso en espera.

**Cuerpo de la Solicitud:**
```json
{
  "instance_id": "660e8400-e29b-41d4-a716-446655440001",
  "message_ref": "pago-recibido",
  "variables": {
    "payment_amount": 250.00,
    "payment_method": "tarjeta_credito"
  }
}
```

**Respuesta (200 OK):**
```json
{
  "message": "mensaje entregado",
  "instance_id": "660e8400-e29b-41d4-a716-446655440001",
  "matched_flows": 1
}
```

---

## Transmisión de Señales

### POST /api/v1/signals

Transmitir una señal a todas las instancias de proceso que escuchan.

**Cuerpo de la Solicitud:**
```json
{
  "signal_ref": "pedido-enviado",
  "variables": {
    "tracking_number": "1Z999AA10123456784",
    "shipped_at": "2026-06-28T12:00:00Z"
  }
}
```

**Respuesta (200 OK):**
```json
{
  "message": "señal transmitida",
  "instances_resumed": ["660e8400-...", "660e8400-..."],
  "matched_flows": 2
}
```

---

## Middleware

El servidor HTTP del motor aplica la siguiente pila de middleware (en orden):

```
1. RealIP              → Extraer IP real de X-Forwarded-For/X-Real-IP
2. RequestID           → Adjuntar UUID a cada solicitud (cabecera X-Request-ID)
3. Recovery            → Recuperación de pánico con registro estructurado
4. CORS                → Orígenes permitidos configurables
5. Request Logger      → Registro estructurado de solicitudes + métricas HTTP Prometheus
6. Rate Limiter        → Token bucket por IP (tasa configurable)
7. CSRF (opcional)     → Comparación de cookie + cabecera (se puede desactivar en configuración)
```

---

## Flujos de Trabajo de Ejemplo

### Ciclo de Vida Completo del Proceso

```bash
# 1. Desplegar proceso
curl -X POST http://localhost:8080/api/v1/processes \
  -F "file@=order-process.bpmn"

# 2. Iniciar un caso
curl -X POST http://localhost:8080/api/v1/processes/{processID}/start \
  -H "Content-Type: application/json" \
  -d '{"variables": {"order_id": "ORD-123"}}'

# 3. Verificar estado del caso
curl http://localhost:8080/api/v1/cases/{caseID}

# 4. Listar tareas pendientes
curl http://localhost:8080/api/v1/cases/{caseID}/tasks

# 5. Completar una tarea
curl -X POST http://localhost:8080/api/v1/tasks/{taskID}/complete \
  -H "Content-Type: application/json" \
  -d '{"variables": {"approved": true}}'

# 6. Enviar mensaje (si el caso está esperando uno)
curl -X POST http://localhost:8080/api/v1/messages \
  -H "Content-Type: application/json" \
  -d '{"instance_id": "{caseID}", "message_ref": "pago-recibido"}'

# 7. Obtener historial de ejecución
curl http://localhost:8080/api/v1/cases/{caseID}/history
```
