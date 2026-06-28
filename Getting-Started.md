# Getting Started

---

## Prerequisites

- Go 1.26+
- PostgreSQL (optional — defaults to in-memory store for development)
- An AI API key (OpenAI, Anthropic, or OpenRouter)

---

## Installation

```bash
# Clone the repository
git clone https://github.com/Raoon-Soluciones/bpmn-ai.git
cd bpmn-ai

# Download dependencies
go mod download

# Build
go build ./cmd/engine/
```

---

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```bash
# ── AI Provider (choose one) ──

# Option A: OpenRouter (recommended — 200+ models, single API key)
AI_OPENROUTER_API_KEY=sk-or-v1-your-key-here

# Option B: Direct provider
AI_API_KEY=sk-your-openai-key
AI_PROVIDER=openai        # or "anthropic"
AI_BASE_URL=              # optional, for custom endpoints

# ── Additional Providers ──
AI_ANTHROPIC_API_KEY=sk-ant-your-key
AI_GROQ_API_KEY=gsk-your-key
AI_EXTRA_PROVIDERS=my-provider:my-key:https://api.example.com/v1

# ── AI Defaults ──
AI_DEFAULT_MODEL=gpt-4o
AI_DEFAULT_PROFILE=auto
AI_MAX_TOKENS=4096
AI_TEMPERATURE=0.7
AI_TIMEOUT=60s

# ── AI Caching ──
AI_CACHE_ENABLED=false
AI_CACHE_TTL=5m
AI_CACHE_TYPE=memory

# ── Database (optional — defaults to in-memory) ──
DATABASE_URL=postgres://postgres:postgres@localhost:5432/bpmn?sslmode=disable

# ── Audit ──
AUDIT_LOG_ENABLED=true
AUDIT_LOG_DIR=./data/audit
```

---

## Running the Engine

### Development Mode

```bash
go run ./cmd/engine/
```

Expected output:
```
INFO server starting host=0.0.0.0 port=8080
INFO using in-memory store
INFO OpenRouter configured as primary AI provider (200+ models)
INFO AI task element registered with model router providers=[openrouter openrouter-fallback] default_model=gpt-4o default_profile=auto
```

### Production Mode

```bash
go build -o bpmn-engine ./cmd/engine/
./bpmn-engine
```

### Docker

```bash
docker build -t bpmn-engine .
docker run -p 8080:8080 --env-file .env bpmn-engine
```

---

## Your First Process

### 1. Create a BPMN Diagram

Create a file called `hello-ai.bpmn`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
  xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"
  targetNamespace="http://bpmn.io/schema/bpmn">

  <process id="hello-ai" name="Hello AI Process" isExecutable="true">

    <startEvent id="start-1" />
    
    <sequenceFlow id="flow-1" sourceRef="start-1" targetRef="ai-task-1" />

    <scriptTask id="ai-task-1" name="Say Hello" scriptType="ai">
      <script>Generate a friendly welcome message for a new customer.</script>
      <extensionElements>
        <bpmn:model>gpt-4o-mini</bpmn:model>
        <bpmn:profile>fast</bpmn:profile>
      </extensionElements>
    </scriptTask>

    <sequenceFlow id="flow-2" sourceRef="ai-task-1" targetRef="end-1" />

    <endEvent id="end-1" />

  </process>
</definitions>
```

### 2. Deploy the Process

```bash
curl -X POST http://localhost:8080/api/v1/processes \
  -F "file=@hello-ai.bpmn"
```

**Response:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Hello AI Process",
  "created_at": "2026-06-28T12:00:00Z"
}
```

### 3. Start a Case

```bash
curl -X POST http://localhost:8080/api/v1/processes/550e8400-e29b-41d4-a716-446655440000/start
```

### 4. Check the Result

```bash
curl http://localhost:8080/api/v1/cases/660e8400-e29b-41d4-a716-446655440001
```

**Response:**
```json
{
  "id": "660e8400-...",
  "status": "COMPLETED",
  "variables": {
    "ai-task-1_result": "Welcome to our platform! We're excited to have you on board. Here's how we can help you get started...",
    "ai-task-1_model": "gpt-4o-mini",
    "ai-task-1_tokens_in": 25,
    "ai-task-1_tokens_out": 45,
    "ai-task-1_cost": 0.000105,
    "ai_total_cost": 0.000105
  }
}
```

---

## Example: Order Processing with AI Classification

### Process Diagram

```
[Start] → [AI Classify] → [Exclusive Gateway]
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
            [Process Invoice]         [Process Report]
                    │                       │
                    └───────────┬───────────┘
                                ▼
                          [End Event]
```

### BPMN XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
  xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"
  targetNamespace="http://bpmn.io/schema/bpmn">

  <process id="order-process" name="Order Processing" isExecutable="true">

    <startEvent id="start-1" />
    
    <sequenceFlow id="s1" sourceRef="start-1" targetRef="classify-task" />

    <scriptTask id="classify-task" name="Classify Document" scriptType="ai">
      <script>Classify this order: {{order_description}}</script>
      <extensionElements>
        <bpmn:model>gpt-4o-mini</bpmn:model>
        <bpmn:outputSchema>{
          "type": "object",
          "properties": {
            "category": {"type": "string", "enum": ["invoice", "report"]},
            "confidence": {"type": "number"}
          },
          "required": ["category"]
        }</bpmn:outputSchema>
      </extensionElements>
    </scriptTask>

    <sequenceFlow id="s2" sourceRef="classify-task" targetRef="route-gateway" />

    <exclusiveGateway id="route-gateway" default="flow-report">
      <sequenceFlow id="flow-invoice" sourceRef="route-gateway" targetRef="process-invoice">
        <conditionExpression xsi:type="tFormalExpression">
          classify_parsed.category == "invoice"
        </conditionExpression>
      </sequenceFlow>
      <sequenceFlow id="flow-report" sourceRef="route-gateway" targetRef="process-report" />
    </exclusiveGateway>

    <scriptTask id="process-invoice" name="Process Invoice" scriptType="ai">
      <script>Process this invoice: {{order_description}}. Extract: amount, due date, vendor.</script>
    </scriptTask>

    <scriptTask id="process-report" name="Process Report" scriptType="ai">
      <script>Summarize this report: {{order_description}}</script>
    </scriptTask>

    <sequenceFlow id="s3" sourceRef="process-invoice" targetRef="end-1" />
    <sequenceFlow id="s4" sourceRef="process-report" targetRef="end-1" />

    <endEvent id="end-1" />

  </process>
</definitions>
```

### Start with Variables

```bash
curl -X POST http://localhost:8080/api/v1/processes/{processID}/start \
  -H "Content-Type: application/json" \
  -d '{"variables": {
    "order_description": "Invoice #INV-2024-001 from Acme Corp for $5,000 due on 2024-03-15"
  }}'
```

---

## Example: Document Review with User Task + Boundary Timer

```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
  xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"
  targetNamespace="http://bpmn.io/schema/bpmn">

  <process id="review-process" name="Document Review" isExecutable="true">

    <startEvent id="start-1" />
    <sequenceFlow id="s1" sourceRef="start-1" targetRef="ai-summarize" />

    <scriptTask id="ai-summarize" name="Summarize Document" scriptType="ai">
      <script>Summarize this document: {{doc_text}}</script>
    </scriptTask>

    <sequenceFlow id="s2" sourceRef="ai-summarize" targetRef="human-review" />

    <userTask id="human-review" name="Review Document" />
    
    <!-- Auto-approve after 3 days -->
    <boundaryEvent id="timer-boundary" attachedToRef="human-review" cancelActivity="true">
      <timerEventDefinition>
        <timeDuration>P3D</timeDuration>
      </timerEventDefinition>
    </boundaryEvent>

    <sequenceFlow id="s3" sourceRef="human-review" targetRef="end-1" />
    <sequenceFlow id="s4" sourceRef="timer-boundary" targetRef="auto-approved" />

    <scriptTask id="auto-approved" name="Log Auto-Approval" scriptType="ai">
      <script>Generate an auto-approval notification for document: {{doc_text}}</script>
    </scriptTask>

    <sequenceFlow id="s5" sourceRef="auto-approved" targetRef="end-1" />

    <endEvent id="end-1" />

  </process>
</definitions>
```

---

## Example: Multi-Agent Research Report

```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
  xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"
  targetNamespace="http://bpmn.io/schema/bpmn">

  <process id="research-process" name="Research Report" isExecutable="true">

    <startEvent id="start-1" />
    <sequenceFlow id="s1" sourceRef="start-1" targetRef="research-task" />

    <scriptTask id="research-task" name="Research & Write" scriptType="ai">
      <extensionElements>
        <bpmn:agents>[
          {"name":"researcher","prompt":"Research {{topic}} in depth","model":"gpt-4o","outputKey":"research"},
          {"name":"writer","prompt":"Write a comprehensive report: {{research}}","model":"gpt-4o","outputKey":"report"},
          {"name":"editor","prompt":"Edit and polish this report: {{report}}","model":"gpt-4o-mini","outputKey":"final"}
        ]</bpmn:agents>
      </extensionElements>
    </scriptTask>

    <sequenceFlow id="s2" sourceRef="research-task" targetRef="end-1" />
    <endEvent id="end-1" />

  </process>
</definitions>
```

---

## Testing

```bash
# Run all tests
make test

# Unit tests only
make test-unit

# Tests with coverage
make test-coverage

# Without race detector (Windows without cgo)
go test -count=1 ./...

# With race detector (requires C compiler)
go test -race -count=1 ./internal/... ./pkg/... ./api/... ./config/...
```

---

## Makefile Targets

| Target | Description |
|---|---|
| `make build` | Build the engine binary |
| `make test` | Run all tests |
| `make test-unit` | Run unit tests only |
| `make test-coverage` | Run tests with coverage report |
| `make lint` | Run golangci-lint |
| `make tidy` | Run go mod tidy |
| `make docker` | Build Docker image |

---

## Common Tasks

### List All Deployed Processes

```bash
curl http://localhost:8080/api/v1/processes
```

### List All Cases

```bash
curl http://localhost:8080/api/v1/cases
```

### Filter Cases by Status

```bash
curl "http://localhost:8080/api/v1/cases?status=WAITING"
```

### Get Case History

```bash
curl http://localhost:8080/api/v1/cases/{caseID}/history
```

### Get Case Tasks

```bash
curl http://localhost:8080/api/v1/cases/{caseID}/tasks
```

### Complete a Task

```bash
curl -X POST http://localhost:8080/api/v1/tasks/{taskID}/complete \
  -H "Content-Type: application/json" \
  -d '{"variables": {"approved": true}}'
```

### Send a Message

```bash
curl -X POST http://localhost:8080/api/v1/messages \
  -H "Content-Type: application/json" \
  -d '{"instance_id": "{caseID}", "message_ref": "payment-received"}'
```

### Broadcast a Signal

```bash
curl -X POST http://localhost:8080/api/v1/signals \
  -H "Content-Type: application/json" \
  -d '{"signal_ref": "order-shipped"}'
```
