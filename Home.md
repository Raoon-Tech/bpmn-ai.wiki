# BPMN-AI Engine

A production-ready BPMN 2.0 execution engine written in Go with native AI/LLM integration. Built for high-performance process automation where human tasks, service calls, and AI decisions coexist in the same workflow.

---

## Overview

This engine executes BPMN 2.0 process diagrams — the industry standard for workflow modeling — and extends them with first-class AI capabilities. You can model a business process visually in any BPMN editor, deploy it, and have AI agents make decisions, generate content, classify data, or orchestrate multi-agent workflows at any point in the process.

### Key Features

| Feature | Description |
|---|---|
| **BPMN 2.0 Compliant** | Start/End/Terminate events, Exclusive/Parallel/Inclusive/Event-Based gateways, User/Script/Service tasks |
| **Native AI Integration** | First-class `aiTask` element with model routing, tool calling, RAG, multi-agent orchestration |
| **Multi-Provider AI** | OpenAI, Anthropic, OpenRouter (200+ models), Groq, plus custom providers |
| **Iterative Engine** | Non-recursive, goroutine-based execution loop — no stack overflows on deep graphs |
| **Sub-Process & Call Activity** | Recursive diagram support via element flattening with prefixed IDs |
| **Boundary Events** | Timer, Message, and Error boundary events on activities and sub-processes |
| **Job Queue** | Async execution with exponential backoff retry and dead letter queue |
| **HTTP API** | RESTful API with chi router, middleware stack (CORS, CSRF, rate limiting, request ID) |
| **Observability** | Structured logging (slog), Prometheus metrics, event dispatcher, audit trail |
| **Storage** | In-memory (dev/testing) and PostgreSQL (production) |
| **Fail-Safe** | Timeout enforcement, loop detection, error propagation with boundary catch |

---

## Architecture at a Glance

```
┌─────────────┐     ┌──────────────────────────────────────┐
│  HTTP API   │────▶│            Engine Core               │
│  (chi/Mux)  │     │  ┌────────────────────────────────┐  │
└─────────────┘     │  │       runLoop()                 │  │
                    │  │  ┌─────────┐  ┌──────────────┐  │  │
┌─────────────┐     │  │  │ Worker  │  │  handleResult│  │  │
│  Process     │────▶│  │  │ Pool    │──│  (action     │  │  │
│  Store       │     │  │  │(goroutines)│   dispatcher) │  │  │
│ (PG/Memory)  │◀────│  │  └─────────┘  └──────────────┘  │  │
└─────────────┘     │  │         │           │             │  │
                    │  │         ▼           ▼             │  │
┌─────────────┐     │  │  ┌──────────┐  ┌───────────┐    │  │
│  Job Queue   │────▶│  │  │ Element  │  │ FlowRouter│    │  │
│  (Worker     │     │  │  │ Registry │  │           │    │  │
│   Pool + DLQ)│◀────│  │  └──────────┘  └───────────┘    │  │
└─────────────┘     │  └────────────────────────────────┘  │
                    └──────────────────────────────────────┘
                                │
                    ┌───────────┴─────────────┐
                    │                         │
                    ▼                         ▼
           ┌──────────────────┐   ┌──────────────────────┐
           │   BPMN Elements  │   │    AI System           │
           │  (Events,        │   │  ┌─────────────────┐  │
           │   Gateways,      │   │  │ Model Router     │  │
           │   Activities,    │   │  │ (60+ models)     │  │
           │   Flows)         │   │  ├─────────────────┤  │
           └──────────────────┘   │  │ Provider Pool    │  │
                                   │  │ (OpenAI, Anthro,│  │
                                   │  │  OpenRouter...) │  │
                                   │  ├─────────────────┤  │
                                   │  │ RAG System      │  │
                                   │  │ (Embedding +    │  │
                                   │  │  Vector Store)  │  │
                                   │  ├─────────────────┤  │
                                   │  │ Multi-Agent     │  │
                                   │  │  Executor       │  │
                                   │  ├─────────────────┤  │
                                   │  │ Guardrails      │  │
                                   │  │ (PII, Cost,     │  │
                                   │  │  Token, HITL)   │  │
                                   │  ├─────────────────┤  │
                                   │  │ Response Cache  │  │
                                   │  │ Fallback Gateway│  │
                                   │  │ Prompt Mgr      │  │
                                   │  │ Tool Registry   │  │
                                   │  │ Schema Validator│  │
                                   │  └─────────────────┘  │
                                   └──────────────────────┘
```

---

## State Machine

Every process instance follows this state machine:

```
CREATED ──→ IN_PROGRESS ──→ COMPLETED
    │            │
    │            ├──→ WAITING ──→ IN_PROGRESS
    │            │       └──→ TERMINATED
    │            ├──→ SUSPENDED ──→ IN_PROGRESS
    │            └──→ ERROR ──→ IN_PROGRESS
    └──→ ERROR
```

| State | Meaning |
|---|---|
| `CREATED` | Instance created, not yet started |
| `IN_PROGRESS` | Actively executing elements |
| `WAITING` | Waiting for external input (user task, message, timer, signal) |
| `SUSPENDED` | Paused, can be resumed |
| `COMPLETED` | Successfully finished |
| `ERROR` | Execution error, can be retried |
| `TERMINATED` | Killed by terminate event or manual action |

---

## Quick Start

### 1. Configuration

Create a `.env` file:

```bash
# AI Provider (choose one)
AI_OPENROUTER_API_KEY=sk-or-...
# or
AI_API_KEY=sk-...
AI_PROVIDER=openai

# Optional: additional providers
AI_ANTHROPIC_API_KEY=sk-ant-...
AI_GROQ_API_KEY=gsk_...

# Database (optional, defaults to in-memory)
DATABASE_URL=postgres://postgres:postgres@localhost:5432/bpmn

# AI defaults
AI_DEFAULT_MODEL=gpt-4o
AI_DEFAULT_PROFILE=auto
AI_MAX_TOKENS=4096
```

### 2. Run the Engine

```bash
go run ./cmd/engine/
```

### 3. Deploy a Process

```bash
curl -X POST http://localhost:8080/api/v1/processes \
  -F "file=@testdata/ai_task.bpmn"
```

### 4. Start a Case

```bash
curl -X POST http://localhost:8080/api/v1/processes/{id}/start
```

### 5. Check Results

```bash
curl http://localhost:8080/api/v1/cases/{caseID}
```

---

## Repository Structure

| Path | Purpose |
|---|---|
| `cmd/engine/` | CLI entry point |
| `internal/engine/` | Core BPMN engine (loop, router, registry, failsafe) |
| `internal/element/` | BPMN element implementations |
| `internal/process/` | State machine, instance & thread lifecycle |
| `internal/queue/` | Job queue with retry & dead letter |
| `internal/observability/` | Logging, metrics, event system, audit |
| `pkg/bpmn/` | BPMN model types & XML parser |
| `pkg/store/` | Storage interfaces (in-memory, PostgreSQL) |
| `pkg/ai/` | AI provider system, model routing, RAG, guardrails |
| `api/http/` | REST API with chi router |
| `api/middleware/` | HTTP middleware |
| `config/` | Configuration system |
| `testdata/` | BPMN test files |
