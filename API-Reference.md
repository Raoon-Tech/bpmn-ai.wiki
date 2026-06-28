# API Reference

Complete documentation of the REST API exposed by the BPMN-AI engine.

---

## Base URL

All API endpoints are served under `http://{host}:{port}/api/v1/` (default: `http://localhost:8080/api/v1/`).

---

## Health & Readiness

### GET /health

Returns the health status of the engine.

**Response:**
```json
{
  "status": "ok",
  "timestamp": "2026-06-28T12:00:00Z"
}
```

### GET /ready

Returns readiness status (database connection, etc.).

**Response:**
```json
{
  "status": "ok",
  "database": "connected",
  "timestamp": "2026-06-28T12:00:00Z"
}
```

### GET /metrics

Prometheus metrics endpoint (exposed by `promhttp.Handler`).

---

## Process Management

### POST /api/v1/processes

Upload and deploy a BPMN process definition.

**Request:** `multipart/form-data`
```
file: <bpmn.xml> (required)
```

**Response (201 Created):**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Order Processing",
  "created_at": "2026-06-28T12:00:00Z"
}
```

**Errors:**
| Status | Description |
|---|---|
| 400 | Invalid BPMN XML |
| 400 | No file provided |
| 422 | BPMN validation error |
| 500 | Internal server error |

### GET /api/v1/processes

List all deployed processes.

**Response (200 OK):**
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "Order Processing",
    "created_at": "2026-06-28T12:00:00Z"
  }
]
```

### GET /api/v1/processes/{id}

Get process definition details.

**Response (200 OK):**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Order Processing",
  "created_at": "2026-06-28T12:00:00Z"
}
```

**Errors:**
| Status | Description |
|---|---|
| 404 | Process not found |

---

## Case (Instance) Management

### POST /api/v1/processes/{id}/start

Start a new case (process instance).

**Request Body:**
```json
{
  "variables": {
    "order_id": "ORD-12345",
    "customer_email": "john@example.com",
    "amount": 250.00
  }
}
```

**Response (201 Created):**
```json
{
  "id": "660e8400-e29b-41d4-a716-446655440001",
  "process_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "IN_PROGRESS",
  "created_at": "2026-06-28T12:00:00Z"
}
```

**Errors:**
| Status | Description |
|---|---|
| 404 | Process not found |
| 500 | Engine execution error |

### GET /api/v1/cases

List all cases (process instances). Query parameters:

| Param | Type | Description |
|---|---|---|
| `status` | string | Filter by status (CREATED, IN_PROGRESS, WAITING, COMPLETED, ERROR, TERMINATED) |
| `limit` | integer | Max results (default: 50) |
| `offset` | integer | Pagination offset (default: 0) |

**Response (200 OK):**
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

Get case details with current state.

**Response (200 OK):**
```json
{
  "id": "660e8400-e29b-41d4-a716-446655440001",
  "process_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Order Processing",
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

**Errors:**
| Status | Description |
|---|---|
| 404 | Case not found |

### GET /api/v1/cases/{id}/tasks

List pending user tasks for a case.

**Response (200 OK):**
```json
[
  {
    "id": "770e8400-e29b-41d4-a716-446655440002",
    "case_id": "660e8400-e29b-41d4-a716-446655440001",
    "element_id": "review-1",
    "element_name": "Review Order",
    "assignee": "john",
    "candidate_users": ["alice", "bob"],
    "candidate_groups": ["managers"],
    "status": "WAITING",
    "created_at": "2026-06-28T12:00:03Z"
  }
]
```

### GET /api/v1/cases/{id}/history

Get execution history for a case.

**Response (200 OK):**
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

Get the BPMN diagram for a case's process definition.

**Response (200 OK):** XML content of the process definition.

---

## Task Operations

### POST /api/v1/tasks/{id}/claim

Claim a user task (assign to current user).

**Request Body:**
```json
{
  "user": "john"
}
```

**Response (200 OK):**
```json
{
  "id": "770e8400-e29b-41d4-a716-446655440002",
  "status": "CLAIMED",
  "assignee": "john"
}
```

### POST /api/v1/tasks/{id}/complete

Complete a user task and continue process execution.

**Request Body:**
```json
{
  "variables": {
    "approved": true,
    "review_notes": "Looks good, proceed"
  }
}
```

**Response (200 OK):**
```json
{
  "id": "770e8400-e29b-41d4-a716-446655440002",
  "status": "COMPLETED",
  "case_status": "IN_PROGRESS"
}
```

**Errors:**
| Status | Description |
|---|---|
| 404 | Task not found |
| 409 | Task already completed |
| 409 | Task not claimed by this user |

---

## Message Correlation

### POST /api/v1/messages

Send a message to a waiting process instance.

**Request Body:**
```json
{
  "instance_id": "660e8400-e29b-41d4-a716-446655440001",
  "message_ref": "payment-received",
  "variables": {
    "payment_amount": 250.00,
    "payment_method": "credit_card"
  }
}
```

**Response (200 OK):**
```json
{
  "message": "message delivered",
  "instance_id": "660e8400-e29b-41d4-a716-446655440001",
  "matched_flows": 1
}
```

**Errors:**
| Status | Description |
|---|---|
| 404 | Instance not found |
| 404 | No matching message catch for this message_ref |

**How it works:**
1. Loads the instance by `instance_id`
2. Searches for active flow records with `ElementTypeMessageCatch` matching `message_ref`
3. Updates the matching flow to `Completed`
4. Calls `engine.Continue()` to resume execution from the catch point
5. Also matches boundary message catch events on WAITING activities

---

## Signal Broadcasting

### POST /api/v1/signals

Broadcast a signal to all listening process instances.

**Request Body:**
```json
{
  "signal_ref": "order-shipped",
  "variables": {
    "tracking_number": "1Z999AA10123456784",
    "shipped_at": "2026-06-28T12:00:00Z"
  }
}
```

**Response (200 OK):**
```json
{
  "message": "signal broadcast",
  "instances_resumed": ["660e8400-...", "660e8400-..."],
  "matched_flows": 2
}
```

**How it works:**
1. Lists all non-terminal process instances
2. For each instance, gets active flows and finds `SignalCatchEvent` matching `signal_ref`
3. Empty `signal_ref` catches all signals
4. Updates matching flows, calls `Continue()` on each
5. Returns list of resumed instance IDs

---

## Error Responses

All API errors return a consistent format:

```json
{
  "error": "description of what went wrong",
  "code": "ERROR_CODE"
}
```

Standard HTTP status codes:
| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created |
| 400 | Bad request (invalid input) |
| 404 | Not found |
| 409 | Conflict (already completed, wrong state) |
| 422 | Unprocessable entity (validation) |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

---

## Middleware

The engine's HTTP server applies the following middleware stack (in order):

```
1. RealIP              → Extract real IP from X-Forwarded-For/X-Real-IP
2. RequestID           → Attach UUID to each request (X-Request-ID header)
3. Recovery            → Panic recovery with structured logging
4. CORS                → Configurable allowed origins
5. Request Logger      → Structured request log + Prometheus HTTP metrics
6. Rate Limiter        → Per-IP token bucket (configurable rate)
7. CSRF (optional)     → Cookie + header comparison (can be disabled via config)
```

### Rate Limiting

The rate limiter uses a token bucket algorithm with per-IP tracking:
- Default rate: 100 requests/second
- Default burst: 200
- Uses an LRU cache for IP tracking with TTL-based eviction

### CSRF Protection

When enabled, CSRF protection requires:
1. `GET /api/v1/csrf-token` returns a token in both a cookie and response body
2. All state-changing requests must include the token in `X-CSRF-Token` header
3. Cookie and header values are compared

---

## Example Workflows

### Complete Process Lifecycle

```bash
# 1. Deploy process
curl -X POST http://localhost:8080/api/v1/processes \
  -F "file=@order-process.bpmn"

# 2. Start a case
curl -X POST http://localhost:8080/api/v1/processes/{processID}/start \
  -H "Content-Type: application/json" \
  -d '{"variables": {"order_id": "ORD-123"}}'

# 3. Check case status
curl http://localhost:8080/api/v1/cases/{caseID}

# 4. List pending tasks
curl http://localhost:8080/api/v1/cases/{caseID}/tasks

# 5. Complete a task
curl -X POST http://localhost:8080/api/v1/tasks/{taskID}/complete \
  -H "Content-Type: application/json" \
  -d '{"variables": {"approved": true}}'

# 6. Send message (if case is waiting for one)
curl -X POST http://localhost:8080/api/v1/messages \
  -H "Content-Type: application/json" \
  -d '{"instance_id": "{caseID}", "message_ref": "payment-received"}'

# 7. Get execution history
curl http://localhost:8080/api/v1/cases/{caseID}/history
```
