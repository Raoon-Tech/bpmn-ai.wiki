# Primeros Pasos

---

## Requisitos Previos

- Go 1.26+
- PostgreSQL (opcional — por defecto usa almacenamiento en memoria para desarrollo)
- Una clave API de IA (OpenAI, Anthropic u OpenRouter)

---

## Instalación

```bash
# Clonar el repositorio
git clone https://github.com/Raoon-Soluciones/bpmn-ai.git
cd bpmn-ai

# Descargar dependencias
go mod download

# Compilar
go build ./cmd/engine/
```

---

## Configuración

### Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto:

```bash
# ── Proveedor de IA (elige uno) ──

# Opción A: OpenRouter (recomendado — 200+ modelos, una sola clave API)
AI_OPENROUTER_API_KEY=sk-or-v1-tu-clave-aqui

# Opción B: Proveedor directo
AI_API_KEY=sk-tu-clave-openai
AI_PROVIDER=openai        # o "anthropic"
AI_BASE_URL=              # opcional, para endpoints personalizados

# ── Proveedores Adicionales ──
AI_ANTHROPIC_API_KEY=sk-ant-tu-clave
AI_GROQ_API_KEY=gsk-tu-clave
AI_EXTRA_PROVIDERS=mi-proveedor:mi-clave:https://api.ejemplo.com/v1

# ── Valores Predeterminados de IA ──
AI_DEFAULT_MODEL=gpt-4o
AI_DEFAULT_PROFILE=auto
AI_MAX_TOKENS=4096
AI_TEMPERATURE=0.7
AI_TIMEOUT=60s

# ── Caché de IA ──
AI_CACHE_ENABLED=false
AI_CACHE_TTL=5m
AI_CACHE_TYPE=memory

# ── Base de Datos (opcional — por defecto en memoria) ──
DATABASE_URL=postgres://postgres:postgres@localhost:5432/bpmn?sslmode=disable

# ── Auditoría ──
AUDIT_LOG_ENABLED=true
AUDIT_LOG_DIR=./data/audit
```

---

## Ejecutar el Motor

### Modo Desarrollo

```bash
go run ./cmd/engine/
```

Salida esperada:
```
INFO server starting host=0.0.0.0 port=8080
INFO using in-memory store
INFO OpenRouter configured as primary AI provider (200+ models)
INFO AI task element registered with model router providers=[openrouter openrouter-fallback] default_model=gpt-4o default_profile=auto
```

### Modo Producción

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

## Tu Primer Proceso

### 1. Crear un Diagrama BPMN

Crea un archivo llamado `hola-ai.bpmn`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
  xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"
  targetNamespace="http://bpmn.io/schema/bpmn">

  <process id="hola-ai" name="Proceso Hola IA" isExecutable="true">

    <startEvent id="start-1" />
    
    <sequenceFlow id="flow-1" sourceRef="start-1" targetRef="ai-task-1" />

    <scriptTask id="ai-task-1" name="Decir Hola" scriptType="ai">
      <script>Genera un mensaje de bienvenida amigable para un nuevo cliente.</script>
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

### 2. Desplegar el Proceso

```bash
curl -X POST http://localhost:8080/api/v1/processes \
  -F "file=@hola-ai.bpmn"
```

**Respuesta:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Proceso Hola IA",
  "created_at": "2026-06-28T12:00:00Z"
}
```

### 3. Iniciar un Caso

```bash
curl -X POST http://localhost:8080/api/v1/processes/550e8400-e29b-41d4-a716-446655440000/start
```

### 4. Verificar el Resultado

```bash
curl http://localhost:8080/api/v1/cases/660e8400-e29b-41d4-a716-446655440001
```

**Respuesta:**
```json
{
  "id": "660e8400-...",
  "status": "COMPLETED",
  "variables": {
    "ai-task-1_result": "¡Bienvenido a nuestra plataforma! Estamos emocionados de tenerte a bordo. Así es como podemos ayudarte a comenzar...",
    "ai-task-1_model": "gpt-4o-mini",
    "ai-task-1_tokens_in": 25,
    "ai-task-1_tokens_out": 45,
    "ai-task-1_cost": 0.000105,
    "ai_total_cost": 0.000105
  }
}
```

---

## Ejemplo: Procesamiento de Pedidos con Clasificación IA

### Diagrama del Proceso

```
[Inicio] → [Clasificar IA] → [Compuerta Exclusiva]
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
            [Procesar Factura]         [Procesar Informe]
                    │                       │
                    └───────────┬───────────┘
                                ▼
                          [Evento Fin]
```

### Iniciar con Variables

```bash
curl -X POST http://localhost:8080/api/v1/processes/{processID}/start \
  -H "Content-Type: application/json" \
  -d '{"variables": {
    "order_description": "Factura #INV-2024-001 de Acme Corp por $5,000 con vencimiento el 2024-03-15"
  }}'
```

---

## Ejemplo: Revisión de Documentos con Tarea de Usuario + Temporizador de Borde

```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
  xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"
  targetNamespace="http://bpmn.io/schema/bpmn">

  <process id="proceso-revision" name="Revisión de Documentos" isExecutable="true">

    <startEvent id="start-1" />
    <sequenceFlow id="s1" sourceRef="start-1" targetRef="ai-resumir" />

    <scriptTask id="ai-resumir" name="Resumir Documento" scriptType="ai">
      <script>Resume este documento: {{doc_text}}</script>
    </scriptTask>

    <sequenceFlow id="s2" sourceRef="ai-resumir" targetRef="revision-humana" />

    <userTask id="revision-humana" name="Revisar Documento" />
    
    <!-- Aprobación automática después de 3 días -->
    <boundaryEvent id="temporizador-borde" attachedToRef="revision-humana" cancelActivity="true">
      <timerEventDefinition>
        <timeDuration>P3D</timeDuration>
      </timerEventDefinition>
    </boundaryEvent>

    <sequenceFlow id="s3" sourceRef="revision-humana" targetRef="end-1" />
    <sequenceFlow id="s4" sourceRef="temporizador-borde" targetRef="auto-aprobado" />

    <scriptTask id="auto-aprobado" name="Registrar Auto-Aprobación" scriptType="ai">
      <script>Genera una notificación de aprobación automática para: {{doc_text}}</script>
    </scriptTask>

    <sequenceFlow id="s5" sourceRef="auto-aprobado" targetRef="end-1" />
    <endEvent id="end-1" />

  </process>
</definitions>
```

---

## Pruebas

```bash
# Ejecutar todas las pruebas
make test

# Solo pruebas unitarias
make test-unit

# Pruebas con cobertura
make test-coverage

# Sin detector de carreras (Windows sin cgo)
go test -count=1 ./...

# Con detector de carreras (requiere compilador C)
go test -race -count=1 ./internal/... ./pkg/... ./api/... ./config/...
```

---

## Objetivos de Makefile

| Objetivo | Descripción |
|---|---|
| `make build` | Compilar el binario del motor |
| `make test` | Ejecutar todas las pruebas |
| `make test-unit` | Ejecutar solo pruebas unitarias |
| `make test-coverage` | Ejecutar pruebas con informe de cobertura |
| `make lint` | Ejecutar golangci-lint |
| `make tidy` | Ejecutar go mod tidy |
| `make docker` | Construir imagen Docker |

---

## Tareas Comunes

### Listar Todos los Procesos Desplegados

```bash
curl http://localhost:8080/api/v1/processes
```

### Listar Todos los Casos

```bash
curl http://localhost:8080/api/v1/cases
```

### Filtrar Casos por Estado

```bash
curl "http://localhost:8080/api/v1/cases?status=WAITING"
```

### Obtener Historial de un Caso

```bash
curl http://localhost:8080/api/v1/cases/{caseID}/history
```

### Obtener Tareas de un Caso

```bash
curl http://localhost:8080/api/v1/cases/{caseID}/tasks
```

### Completar una Tarea

```bash
curl -X POST http://localhost:8080/api/v1/tasks/{taskID}/complete \
  -H "Content-Type: application/json" \
  -d '{"variables": {"approved": true}}'
```

### Enviar un Mensaje

```bash
curl -X POST http://localhost:8080/api/v1/messages \
  -H "Content-Type: application/json" \
  -d '{"instance_id": "{caseID}", "message_ref": "pago-recibido"}'
```

### Transmitir una Señal

```bash
curl -X POST http://localhost:8080/api/v1/signals \
  -H "Content-Type: application/json" \
  -d '{"signal_ref": "pedido-enviado"}'
```
