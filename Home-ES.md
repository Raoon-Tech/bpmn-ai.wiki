# Motor BPMN-AI

Un motor de ejecución BPMN 2.0 listo para producción, escrito en Go con integración nativa de IA/LLM. Construido para automatización de procesos de alto rendimiento donde tareas humanas, llamadas a servicios y decisiones de IA coexisten en el mismo flujo de trabajo.

---

## Visión General

Este motor ejecuta diagramas de procesos BPMN 2.0 — el estándar industrial para modelado de flujos de trabajo — y los extiende con capacidades de IA de primera clase. Puedes modelar un proceso de negocio visualmente en cualquier editor BPMN, desplegarlo, y hacer que agentes de IA tomen decisiones, generen contenido, clasifiquen datos, u orquesten flujos multi-agente en cualquier punto del proceso.

### Características Principales

| Característica | Descripción |
|---|---|
| **Compatibilidad BPMN 2.0** | Eventos Start/End/Terminate, compuertas Exclusive/Parallel/Inclusive/Event-Based, tareas User/Script/Service |
| **Integración de IA Nativa** | Elemento `aiTask` de primera clase con ruteo de modelos, llamadas a herramientas, RAG, orquestación multi-agente |
| **Multi-Provider de IA** | OpenAI, Anthropic, OpenRouter (200+ modelos), Groq, más proveedores personalizados |
| **Motor Iterativo** | Bucle de ejecución basado en goroutines, no recursivo — sin desbordamiento de pila en grafos profundos |
| **Subprocesos y Call Activity** | Soporte de diagramas recursivos mediante aplanamiento de elementos con IDs prefijados |
| **Eventos de Borde (Boundary)** | Eventos Timer, Message y Error en actividades y subprocesos |
| **Cola de Trabajos** | Ejecución asíncrona con reintento de retroexponencial y cola de mensajes muertos |
| **API HTTP** | API RESTful con enrutador chi, pila de middleware (CORS, CSRF, limitación de tasa, ID de solicitud) |
| **Observabilidad** | Registro estructurado (slog), métricas Prometheus, despachador de eventos, pista de auditoría |
| **Almacenamiento** | En memoria (desarrollo/pruebas) y PostgreSQL (producción) |
| **A prueba de fallos** | Cumplimiento de tiempo de espera, detección de bucles, propagación de errores con captura de borde |

---

## Arquitectura de un Vistazo

```
┌─────────────┐     ┌──────────────────────────────────────┐
│  API HTTP   │────▶│          Motor Central               │
│  (chi/Mux)  │     │  ┌────────────────────────────────┐  │
└─────────────┘     │  │       runLoop()                 │  │
                    │  │  ┌─────────┐  ┌──────────────┐  │  │
┌─────────────┐     │  │  │ Worker  │  │  handleResult│  │  │
│  Almacén de │────▶│  │  │ Pool    │──│  (despachador│  │  │
│  Procesos   │     │  │  │(goroutines)│   de acciones)│  │  │
│ (PG/Memoria)│◀────│  │  └─────────┘  └──────────────┘  │  │
└─────────────┘     │  │         │           │             │  │
                    │  │         ▼           ▼             │  │
┌─────────────┐     │  │  ┌──────────┐  ┌───────────┐    │  │
│  Cola de    │────▶│  │  │ Registro │  │ Router de │    │  │
│  Trabajos   │     │  │  │ de       │  │ Flujo     │    │  │
│ (Pool + DLQ)│◀────│  │  │ Elementos│  │           │    │  │
└─────────────┘     │  └────────────────────────────────┘  │
                    └──────────────────────────────────────┘
                                │
                    ┌───────────┴─────────────┐
                    │                         │
                    ▼                         ▼
           ┌──────────────────┐   ┌──────────────────────┐
           │  Elementos BPMN  │   │   Sistema de IA       │
           │  (Eventos,       │   │  ┌─────────────────┐  │
           │   Compuertas,    │   │  │ Router de Modelo │  │
           │   Actividades,   │   │  │ (60+ modelos)    │  │
           │   Flujos)        │   │  ├─────────────────┤  │
           └──────────────────┘   │  │ Pool de          │  │
                                   │  │ Proveedores      │  │
                                   │  │ (OpenAI, Anthrop,│  │
                                   │  │  OpenRouter...)  │  │
                                   │  ├─────────────────┤  │
                                   │  │ Sistema RAG     │  │
                                   │  │ (Embedding +    │  │
                                   │  │  Vector Store)  │  │
                                   │  ├─────────────────┤  │
                                   │  │ Ejecutor        │  │
                                   │  │ Multi-Agente    │  │
                                   │  ├─────────────────┤  │
                                   │  │ Guardrails      │  │
                                   │  │ (PII, Costo,    │  │
                                   │  │  Token, HITL)   │  │
                                   │  ├─────────────────┤  │
                                   │  │ Caché de        │  │
                                   │  │ Respuestas      │  │
                                   │  │ Pasarela de     │  │
                                   │  │ Respaldo        │  │
                                   │  │ Gestor de       │  │
                                   │  │ Prompts         │  │
                                   │  │ Registro de     │  │
                                   │  │ Herramientas    │  │
                                   │  │ Validador de    │  │
                                   │  │ Esquemas        │  │
                                   │  └─────────────────┘  │
                                   └──────────────────────┘
```

---

## Máquina de Estados

Cada instancia de proceso sigue esta máquina de estados:

```
CREATED ──→ IN_PROGRESS ──→ COMPLETED
    │            │
    │            ├──→ WAITING ──→ IN_PROGRESS
    │            │       └──→ TERMINATED
    │            ├──→ SUSPENDED ──→ IN_PROGRESS
    │            └──→ ERROR ──→ IN_PROGRESS
    └──→ ERROR
```

| Estado | Significado |
|---|---|
| `CREATED` | Instancia creada, no iniciada aún |
| `IN_PROGRESS` | Ejecutando elementos activamente |
| `WAITING` | Esperando entrada externa (tarea de usuario, mensaje, temporizador, señal) |
| `SUSPENDED` | Pausada, puede reanudarse |
| `COMPLETED` | Finalizada exitosamente |
| `ERROR` | Error de ejecución, puede reintentarse |
| `TERMINATED` | Terminada por evento terminate o acción manual |

---

## Inicio Rápido

### 1. Configuración

Crea un archivo `.env`:

```bash
# Proveedor de IA (elige uno)
AI_OPENROUTER_API_KEY=sk-or-...
# o
AI_API_KEY=sk-...
AI_PROVIDER=openai

# Opcional: proveedores adicionales
AI_ANTHROPIC_API_KEY=sk-ant-...
AI_GROQ_API_KEY=gsk_...

# Base de datos (opcional, por defecto en memoria)
DATABASE_URL=postgres://postgres:postgres@localhost:5432/bpmn

# Valores por defecto de IA
AI_DEFAULT_MODEL=gpt-4o
AI_DEFAULT_PROFILE=auto
AI_MAX_TOKENS=4096
```

### 2. Ejecutar el Motor

```bash
go run ./cmd/engine/
```

### 3. Desplegar un Proceso

```bash
curl -X POST http://localhost:8080/api/v1/processes \
  -F "file=@testdata/ai_task.bpmn"
```

### 4. Iniciar un Caso

```bash
curl -X POST http://localhost:8080/api/v1/processes/{id}/start
```

### 5. Verificar Resultados

```bash
curl http://localhost:8080/api/v1/cases/{caseID}
```

---

## Estructura del Repositorio

| Ruta | Propósito |
|---|---|
| `cmd/engine/` | Punto de entrada CLI |
| `internal/engine/` | Motor BPMN central (bucle, enrutador, registro, a prueba de fallos) |
| `internal/element/` | Implementaciones de elementos BPMN |
| `internal/process/` | Máquina de estados, ciclo de vida de instancias e hilos |
| `internal/queue/` | Cola de trabajos con reintento y mensajes muertos |
| `internal/observability/` | Registro, métricas, sistema de eventos, auditoría |
| `pkg/bpmn/` | Tipos de modelo BPMN y analizador XML |
| `pkg/store/` | Interfaces de almacenamiento (en memoria, PostgreSQL) |
| `pkg/ai/` | Sistema de proveedores de IA, ruteo de modelos, RAG, guardrails |
| `api/http/` | API REST con enrutador chi |
| `api/middleware/` | Middleware HTTP |
| `config/` | Sistema de configuración |
| `testdata/` | Archivos BPMN de prueba |
