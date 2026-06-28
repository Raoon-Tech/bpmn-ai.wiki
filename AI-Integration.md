# AI Integration

The BPMN-AI engine provides **native, first-class AI integration** — not as an afterthought or external plugin, but as a core element type that participates in the same execution model as every other BPMN construct.

This is the key differentiator of this engine: you can model a business process visually and drop AI agents anywhere in the flow, with full access to process variables, tool calling, RAG context, structured output, and multi-agent orchestration.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      AITask Element                          │
│  (internal/element/activities/ai_task.go)                    │
│                                                              │
│  Execute(ctx, execCtx)                                       │
│    ├─ buildPrompt()        → Template + variable substitution│
│    ├─ resolveSystemPrompt()→ From field or context variable  │
│    ├─ resolveModel()       → ModelRouter.Resolve()            │
│    ├─ resolveTools()       → ToolRegistry.GetFunctions()      │
│    ├─ RAG enrich           → RAGSystem.EnrichPrompt()         │
│    ├─ gw.Generate()        → Forward to AI provider           │
│    └─ setOutputVariables() → Store results in process vars    │
│                                                              │
│  executeMultiAgent() → MultiAgentExecutor.Execute()           │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼
┌──────────────────────────────────────────────────────────────┐
│                    Model Router                                │
│  (pkg/ai/router.go)                                           │
│                                                               │
│  Resolve(profile, model, needsTools, needsSchema)              │
│    ├─ Resolve profile → get model name from profile            │
│    ├─ Resolve alias   → "gpt-4o" → "openai/gpt-4o"           │
│    ├─ Check catalog   → 60+ models, capability checking       │
│    ├─ Check provider  → ProviderPool.Get("openai")             │
│    └─ Fallback        → any available provider                 │
└───────────────────────┬─────────────────────────────────────┘
                        │
          ┌─────────────┼──────────────┐
          ▼             ▼              ▼
    ┌──────────┐  ┌──────────┐  ┌──────────┐
    │ OpenAI   │  │Anthropic │  │OpenRouter│  ← 200+ models
    │ Provider │  │ Provider │  │ Gateway  │
    └──────────┘  └──────────┘  └────┬─────┘
                                      │
                           ┌──────────┴──────────┐
                           ▼                     ▼
                    ┌──────────────┐   ┌──────────────────┐
                    │ Fallback     │   │ Cross-Provider   │
                    │ Gateway      │   │ Gateway          │
                    │ (primary→sec)│   │ (ordered list)   │
                    └──────────────┘   └──────────────────┘
                           │                     │
                           ▼                     ▼
                    ┌─────────────────────────────────────┐
                    │        CachedGateway                 │
                    │   (MemoryCache or RedisCache)         │
                    └─────────────────────────────────────┘
```

---

## AITask BPMN Element

The `AITask` is a custom BPMN element that integrates AI/LLM calls directly into process execution. Defined in `internal/element/activities/ai_task.go`.

### How It Works

When the engine encounters an AITask during execution:

1. **Prompt Resolution** — The prompt is built from the element's `scriptBody` field or resolved from the `PromptManager` by `promptRef`. Variables in `{{varName}}` format are substituted from process variables.

2. **System Prompt** — Resolved from the element's `systemPrompt` field, from the `ai_system_prompt` context variable, or left empty.

3. **Model Selection** — The model is resolved through the `ModelRouter`:
   - From the element's `model` field
   - From the `ai_model` context variable
   - From the profile's default model ("auto" profile → `gpt-4o`)
   - Profile resolves: "auto", "fast" (gpt-4o-mini), "complex" (gpt-4o), "cheap" (gpt-4o-mini)

4. **Tool Resolution** — If `tools` are specified, they are loaded from the `ToolRegistry` and passed to the AI provider (function calling).

5. **RAG Context Enrichment** — If a RAG collection is specified, the prompt is enriched with relevant documents retrieved via embedding similarity search.

6. **AI Call** — The resolved `Gateway` (which could be OpenAI, Anthropic, OpenRouter, or a wrapped version like `FallbackGateway` or `CachedGateway`) executes the request.

7. **Output Processing** — The AI response is stored as process variables:
   - `{id}_result` — Raw text response
   - `{id}_model` — Model used
   - `{id}_tokens_in` / `{id}_tokens_out` — Token counts
   - `{id}_cost` — Estimated cost for this call
   - `ai_total_cost` — Cumulative cost across all AI calls
   - `{id}_tool_calls` — Tool calls made (JSON)
   - `{id}_parsed` — Parsed structured output (if `outputSchema` is set)
   - `{id}_validation_error` — Schema validation error (if any)

8. **Flow Continues** — Returns `ActionRoute` — execution proceeds to the next element as usual.

### Multi-Agent Execution

If the `agents` field is set, the AITask switches to multi-agent mode:

```json
[
  {
    "name": "researcher",
    "prompt": "Research {{topic}} and provide key findings",
    "model": "gpt-4o",
    "systemPrompt": "You are a research assistant",
    "outputKey": "research"
  },
  {
    "name": "writer",
    "prompt": "Write a report based on: {{research}}",
    "model": "gpt-4o-mini",
    "outputKey": "report"
  }
]
```

- Agents execute **sequentially**, with results from previous agents available via `{{outputKey}}` substitution
- Each agent's output is stored as `{id}_agent_{outputKey}`
- If an agent fails, execution continues with an error message as its output
- All agents share the same `Gateway` (but can use different models)

---

## XML Configuration Reference

### Basic AITask

```xml
<scriptTask id="classify-ticket" name="Classify Support Ticket" scriptType="ai">
  <script>Classify this ticket: {{ticket_description}}</script>
  <extensionElements>
    <bpmn:systemPrompt>You are a support ticket classifier.</bpmn:systemPrompt>
  </extensionElements>
</scriptTask>
```

### AITask with Tool Calling

```xml
<scriptTask id="search-order" name="Search Order Details" scriptType="ai">
  <extensionElements>
    <bpmn:model>gpt-4o</bpmn:model>
    <bpmn:profile>auto</bpmn:profile>
    <bpmn:systemPrompt>You are an order assistant. Use tools to find order info.</bpmn:systemPrompt>
    <bpmn:tools>search-orders,get-customer</bpmn:tools>
    <bpmn:promptRef>order-lookup@2</bpmn:promptRef>
  </extensionElements>
</scriptTask>
```

### AITask with Structured Output (JSON Schema)

```xml
<scriptTask id="extract-invoice" name="Extract Invoice Data" scriptType="ai">
  <extensionElements>
    <bpmn:model>gpt-4o</bpmn:model>
    <bpmn:outputSchema>{
      "type": "object",
      "properties": {
        "invoice_number": {"type": "string"},
        "total_amount": {"type": "number"},
        "currency": {"type": "string"},
        "line_items": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "description": {"type": "string"},
              "quantity": {"type": "integer"},
              "unit_price": {"type": "number"}
            }
          }
        }
      },
      "required": ["invoice_number", "total_amount"]
    }</bpmn:outputSchema>
  </extensionElements>
</scriptTask>
```

### AITask with RAG (Retrieval-Augmented Generation)

```xml
<scriptTask id="answer-query" name="Answer from Knowledge Base" scriptType="ai">
  <extensionElements>
    <bpmn:systemPrompt>Answer based on the provided context.</bpmn:systemPrompt>
    <bpmn:rag>default</bpmn:rag>
    <bpmn:promptRef>kb-qa</bpmn:promptRef>
  </extensionElements>
</scriptTask>
```

### AITask with Multi-Agent Orchestration

```xml
<scriptTask id="research-write" name="Research and Write Report" scriptType="ai">
  <extensionElements>
    <bpmn:agents>[
      {"name":"researcher","prompt":"Research {{topic}}","model":"gpt-4o","outputKey":"research"},
      {"name":"writer","prompt":"Write report based on: {{research}}","model":"gpt-4o-mini","outputKey":"report"}
    ]</bpmn:agents>
  </extensionElements>
</scriptTask>
```

### AITask with Streaming

```xml
<scriptTask id="stream-response" name="Stream AI Response" scriptType="ai">
  <extensionElements>
    <bpmn:stream>true</bpmn:stream>
    <bpmn:promptRef>chat-response</bpmn:promptRef>
  </extensionElements>
</scriptTask>
```

When streaming is enabled, the `{id}_partial` variable is continuously updated with the partial response text.

### Extension Data Reference

| Key | Type | Description |
|---|---|---|
| `scriptBody` | string | Inline prompt text |
| `model` | string | Model name (e.g., `gpt-4o`, `claude-sonnet-4-6`) |
| `profile` | string | Routing profile: `auto`, `fast`, `cheap`, `complex` |
| `systemPrompt` | string | System prompt |
| `outputSchema` | JSON | JSON Schema for structured output validation |
| `promptRef` | string | Reference to PromptManager template (`name`, `name@2`, `name#sha256`) |
| `rag` | string | RAG collection name |
| `agents` | JSON | Multi-agent definitions array |
| `tools` | string | Comma-separated tool names |
| `stream` | bool | Enable token streaming (true/false) |

---

## Model Router

The `ModelRouter` (`pkg/ai/router.go:221-413`) is the brain of the AI system. It routes requests to the best available provider based on model requirements, capabilities, and configured profiles.

### Supported Models (60+)

The `DefaultCatalog` (`pkg/ai/router.go:39-124`) includes models from:

| Provider | Models |
|---|---|
| **OpenAI** | GPT-4o, GPT-4o-mini, GPT-5.5, GPT-5.5-pro, GPT-5.4, GPT-5.4-mini, GPT-5.4-nano, o4-mini, o3 |
| **Anthropic** | Claude Opus 4-8, Claude Sonnet 4-6, Claude Haiku 4-5, Claude Fable 5 |
| **Google** | Gemini 3.5 Flash, Gemini 3.1 Pro, Gemini 3.1 Flash Lite |
| **DeepSeek** | DeepSeek V4 Pro, DeepSeek V4 Flash, DeepSeek Chat |
| **Mistral** | Mistral Large, Mistral Medium 3.5, Mistral Small |
| **Meta** | Llama 4, Llama Nemotron 3 Super |
| **xAI** | Grok 4.3, Grok Build 0.1 |
| **Cohere** | Command A+ |
| **Zhipu** | GLM 5.2, GLM 5.1 |
| **Moonshot** | Kimi K2.6 |
| **Alibaba** | Qwen 3.6 Plus, Qwen 3.6 Max, Qwen 3.5 122B |
| **Nvidia** | Nemotron 3 Super, Nemotron 3 Nano |
| **Xiaomi** | MiMo V2.5 Pro |
| **Groq** | Llama 4, Llama 3.3 70B, Mixtral 8x7B (ultra-fast) |
| **OpenRouter** | Routes to 200+ models through single API |

### Model Capabilities (Bitmask)

```go
CapabilityToolCall   = 1 << 0  // Function/tool calling
CapabilityStructured = 1 << 1  // JSON structured output
CapabilityVision     = 1 << 2  // Image input
CapabilityReasoning  = 1 << 3  // Reasoning models (o1, o3, etc.)
CapabilityStreaming  = 1 << 4  // Token streaming
```

### Routing Resolution Order

When `Resolve(profile, model, tools, schema)` is called:

```
1. Profile lookup     → If no model specified, resolve from profile
2. Alias resolution   → "gpt-4o" → "openai/gpt-4o"
3. Catalog check      → Find the model in DefaultCatalog
4. Capability check   → Does the model support required tools/schema?
   ├─ Yes → Return provider from ProviderPool
   └─ No  → findBestMatch() with same provider
5. Provider check     → Is the provider available in the pool?
   ├─ Yes → Return it
   └─ No  → findBestMatch() across all providers
6. Fallback           → Any available provider
```

### Profiles

| Profile | Default Model | Max Tokens | Priority |
|---|---|---|---|
| `auto` | gpt-4o | 4096 | quality |
| `fast` | gpt-4o-mini | 2048 | speed |
| `cheap` | gpt-4o-mini | 1024 | cost |
| `complex` | gpt-4o | 8192 | quality |

When OpenRouter is configured, profiles use `openrouter/`-prefixed model names.

### Model Aliases

Short names for convenience:
```go
"gpt-4o"            → "openai/gpt-4o"
"claude-sonnet-4-6" → "anthropic/claude-sonnet-4-6"
"gemini-3.5-flash"  → "google/gemini-3.5-flash"
"deepseek-v4-flash" → "deepseek/deepseek-v4-flash"
// ... 15+ aliases
```

### Lab Aliases (Cross-Provider Fallback)

When a model from a lab (e.g., `zhipuai/glm-5.2`) is requested but the provider isn't registered, the router checks `LabAliases`:

```go
"zhipu"   → "openrouter"  // Route through OpenRouter
"alibaba" → "openrouter"
"moonshot"→ "openrouter"
// ... 15+ lab aliases
```

---

## Provider Pool

The `ProviderPool` (`pkg/ai/router.go:189-219`) is a thread-safe registry of named `Gateway` instances.

### Registration in main.go

```go
providerPool := ai.NewProviderPool()

// OpenRouter (primary)
providerPool.Add("openrouter", openRouterGateway)

// Classic providers
providerPool.Add("primary", primaryGateway)
providerPool.Add("anthropic", anthropicGateway)
providerPool.Add("groq", groqGateway)

// Extra custom providers
providerPool.Add("my-custom", customGateway)
```

### Provider Creation (`pkg/ai/provider.go`)

The `ProviderRegistry` manages factory functions:

```go
registry := ai.NewProviderRegistry()
registry.Register("openai", ai.NewOpenAIProvider)    // OpenAI-compatible
registry.Register("anthropic", ai.NewAnthropicProvider)

// Create instances
openAI, _ := registry.Create("openai", apiKey, baseURL)
anthropic, _ := registry.Create("anthropic", apiKey, "")
```

### Gateway Implementations

| Gateway | File | Description |
|---|---|---|
| `OpenAIProvider` | `pkg/ai/openai.go` | OpenAI-compatible APIs (GPT, OpenRouter, Groq, etc.) |
| `AnthropicProvider` | `pkg/ai/anthropic.go` | Anthropic Claude API |
| `FallbackGateway` | `pkg/ai/fallback.go` | Primary → Secondary failover |
| `CrossProviderGateway` | `pkg/ai/cross_provider.go` | Ordered list with model override per option |
| `CachedGateway` | `pkg/ai/cache.go` | Caches responses (memory or Redis) |

---

## RAG System

The RAG system (`pkg/ai/rag.go:15-101`) enriches AI prompts with relevant context from a document store.

### Architecture

```
User Prompt
     │
     ▼
┌──────────────────────┐
│  RAGSystem           │
│  EnrichPrompt()      │
│                      │
│  1. Embed query      │───▶ Embedder (OpenAI text-embedding-3-small)
│  2. Search store     │───▶ VectorStore.Search() via cosine similarity
│  3. Append context   │───▶ Returns enriched prompt
└──────────────────────┘
     │
     ▼
Enriched Prompt with relevant context
```

### Components

| Component | File | Description |
|---|---|---|
| `Embedder` (interface) | `pkg/ai/embedding.go:23` | Any embedding provider |
| `OpenAIEmbedder` | `pkg/ai/embedding.go:27-67` | OpenAI embeddings (text-embedding-3-small) |
| `VectorStore` (interface) | `pkg/ai/vectorstore.go:23-28` | Vector database abstraction |
| `InMemoryVectorStore` | `pkg/ai/vectorstore.go:30-116` | In-memory with cosine similarity search |
| `RAGSystem` | `pkg/ai/rag.go:15-101` | Orchestrates embedding + search + enrichment |

### Usage

```go
// Setup
embedder, _ := ai.NewOpenAIEmbedder(apiKey, baseURL)
rag := ai.NewRAGSystem(embedder)
rag.AddCollection("knowledge-base", ai.NewInMemoryVectorStore())

// Index documents
rag.Index(ctx, "knowledge-base", []ai.Document{
    {ID: "doc-1", Content: "Our return policy allows 30-day returns..."},
    {ID: "doc-2", Content: "Shipping takes 3-5 business days..."},
})

// Enrich a prompt
enriched, _ := rag.EnrichPrompt(ctx, "knowledge-base", "What is your return policy?", 3)
// Result: "What is your return policy?\n\nRelevant context:\n[1] Our return policy allows 30-day returns..."
```

### How EnrichPrompt Works

```go
func (r *RAGSystem) EnrichPrompt(ctx, collection, prompt string, topK int) (string, error) {
    // 1. Embed the user's prompt as a query
    queryEmbedding := r.embedder.Embed(ctx, prompt)

    // 2. Search the vector store for similar documents
    docs := r.vectorStore.Search(ctx, queryEmbedding, topK)

    // 3. Append relevant context to the prompt
    return prompt + "\n\nRelevant context:\n[1] doc1\n[2] doc2...", nil
}
```

---

## Tool Registry

The `ToolRegistry` (`pkg/ai/tools.go:8-93`) manages AI-callable tools (function calling).

```go
registry := ai.NewToolRegistry()

registry.Register(ai.ToolDefinition{
    Name:        "search-orders",
    Description: "Search orders by customer ID or order ID",
    Parameters:  json.RawMessage(`{
        "type": "object",
        "properties": {
            "query": {"type": "string"},
            "limit": {"type": "integer", "default": 10}
        },
        "required": ["query"]
    }`),
    Function: func(ctx context.Context, args json.RawMessage) (string, error) {
        // Call your business logic here
        return `{"orders": [...]}`, nil
    },
})
```

**Methods:**
- `Register(def)` — Register a tool definition
- `Get(name)` — Get single tool with function
- `GetDefinitions(names...)` — Get tools without functions (for API serialization)
- `GetFunctions(names...)` — Get tools with functions (for execution)
- `List()` — List all registered tool names

---

## Guardrails

The guardrail system (`pkg/ai/guardrail.go:12-285`) provides safety constraints for AI calls.

### Available Guardrails

| Guardrail | Description |
|---|---|
| `TimeoutGuardrail` | Ensures context has a deadline — prevents hanging calls |
| `TokenLimitGuardrail` | Rejects requests exceeding max token limit |
| `CostLimiterGuardrail` | Estimates cost before execution, checks actual cost after |
| `PIIRedactorGuardrail` | Redacts PII from requests (email, phone, SSN, credit card, IP) |
| `HumanInTheLoopGuardrail` | Flags low-confidence responses for human review |

### Usage

```go
chain := ai.NewGuardrailChain(
    ai.NewTimeoutGuardrail(60*time.Second),
    ai.NewTokenLimitGuardrail(32000),
    ai.NewPIIRedactorGuardrail(),
    ai.NewCostLimiterGuardrail(0.05, ai.DefaultCostEstimator),
    ai.NewHumanInTheLoopGuardrail(0.8, ai.LowConfidenceChecker),
)

// Before AI call
if err := chain.Before(ctx, &request); err != nil {
    return err // Rejected by guardrail
}

// Make AI call
response, err := gateway.Generate(ctx, request)

// After AI call
if err := chain.After(ctx, &request, &response); err != nil {
    return err // Flagged by guardrail
}
```

### PII Redaction (Default Patterns)

| Pattern | Replaces With |
|---|---|
| Email | `[EMAIL]` |
| Phone number | `[PHONE]` |
| SSN (###-##-####) | `[SSN]` |
| Credit card (16-digit) | `[CC]` |
| IP address | `[IP]` |

### Human-in-the-Loop Confidence Check

The built-in `LowConfidenceChecker` function checks:
- Empty response → 0.0 confidence
- Very short response (< 3 chars) → 0.3
- Contains "I'm not sure" or "I don't know" → 0.4
- Fewer than 3 words in a long response → 0.5
- Otherwise → 0.9

---

## Response Cache

The caching system (`pkg/ai/cache.go:11-200`) reduces costs and latency for repeated AI calls.

### Implementations

| Cache | Description |
|---|---|
| `NoopCache` | No caching (default) |
| `MemoryCache` | In-memory with configurable TTL |
| `redisCache` | Redis-backed (structure defined, client injection needed) |

### CachedGateway (Decorator Pattern)

```go
cache := ai.NewMemoryCache(5 * time.Minute)
cachedGW := ai.NewCachedGateway(innerGateway, cache, 5*time.Minute)

// First call → goes to provider, cached
resp, _ := cachedGW.Generate(ctx, req)

// Second call (same model + system + messages) → returns from cache
resp, _ = cachedGW.Generate(ctx, req) // Cache hit!
```

**Cache key** is based on SHA-256 of: `model + "\x00" + system + "\x00" + messages`

---

## Schema Validation

The schema validator (`pkg/ai/schema.go:10-62`) validates AI responses against JSON Schema using `gojsonschema`.

```go
validator := ai.NewSchemaValidator()
schema := json.RawMessage(`{
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "age": {"type": "integer"}
    },
    "required": ["name"]
}`)

result, err := validator.Validate(schema, `{"name": "John", "age": 30}`)
if err == nil {
    fmt.Println(result["name"]) // "John"
}
```

If validation fails, `{id}_validation_error` is set with the error message, but the raw response is still stored in `{id}_result`.

---

## Multi-Agent Executor

The multi-agent executor (`pkg/ai/agent.go:10-68`) runs multiple AI agents sequentially, passing results between them.

```go
executor := ai.NewMultiAgentExecutor(gateway)

agents := []ai.SubAgentTask{
    {Name: "planner", Prompt: "Plan {{task}}", OutputKey: "plan"},
    {Name: "executor", Prompt: "Execute plan: {{plan}}", OutputKey: "result"},
}

results, _ := executor.Execute(ctx, agents, map[string]string{
    "task": "Build a marketing strategy",
})

fmt.Println(results["plan"])   // The plan
fmt.Println(results["result"]) // The execution result
```

**Variable substitution:**
- `{{varName}}` in agent prompts is replaced from `globalVars` (passed at start)
- After each agent, its output is available to subsequent agents via `{{outputKey}}`
- If an agent fails, its output is set to `"error: ..."` and execution continues

---

## Cost Tracking

The `AITask` includes built-in cost estimation based on token usage and model pricing:

```go
pricing := map[string]struct{ in, out float64 }{
    "gpt-4o":            {0.01, 0.03},
    "gpt-4o-mini":       {0.0015, 0.006},
    "claude-sonnet-4-6": {0.03, 0.15},
    "claude-haiku-4-5":  {0.008, 0.04},
    // ... more models
}

cost = (tokensIn/1000 * pricePer1KIn) + (tokensOut/1000 * pricePer1KOut)
```

The cumulative cost across all AI calls in an instance is tracked in the `ai_total_cost` process variable.

---

## AI Configuration Reference

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `AI_OPENROUTER_API_KEY` | — | OpenRouter API key (takes precedence) |
| `AI_API_KEY` | — | Provider API key |
| `AI_PROVIDER` | `openai` | Provider name (openai, anthropic) |
| `AI_BASE_URL` | — | Custom API base URL |
| `AI_DEFAULT_MODEL` | `gpt-4o` | Default model for "auto" profile |
| `AI_FALLBACK_MODEL` | `gpt-4o-mini` | Fallback model |
| `AI_MAX_TOKENS` | `4096` | Max tokens per request |
| `AI_TEMPERATURE` | `0.7` | Generation temperature |
| `AI_TIMEOUT` | `60s` | AI call timeout |
| `AI_DEFAULT_PROFILE` | `auto` | Default routing profile |
| `AI_ANTHROPIC_API_KEY` | — | Additional Anthropic provider |
| `AI_GROQ_API_KEY` | — | Additional Groq provider |
| `AI_EXTRA_PROVIDERS` | — | `name:key:url,name:key:url` |
| `AI_CACHE_ENABLED` | `false` | Enable response caching |
| `AI_CACHE_TTL` | `5m` | Cache TTL |
| `AI_CACHE_TYPE` | `memory` | Cache type (memory, redis) |

### Wiring in main.go (`cmd/engine/main.go:90-207`)

```go
// 1. Create provider registry
aiRegistry := ai.NewProviderRegistry()
aiRegistry.Register("openai", ai.NewOpenAIProvider)
aiRegistry.Register("anthropic", ai.NewAnthropicProvider)

// 2. Create pools and registries
providerPool := ai.NewProviderPool()
toolRegistry := ai.NewToolRegistry()
promptManager := ai.NewPromptManager()

// 3. Configure AI gateway (OpenRouter takes precedence)
if openRouterKey != "" {
    // Create OpenRouter gateway(s)
    // Add to pool as "openrouter"
    // Optionally wrap in FallbackGateway
}

// 4. Create model router
modelRouter := ai.NewModelRouter(providerPool)
modelRouter.SetProfiles(customProfiles)

// 5. Create RAG system
embedder, _ := ai.NewOpenAIEmbedder(apiKey, baseURL)
ragSystem := ai.NewRAGSystem(embedder)
ragSystem.AddCollection("default", ai.NewInMemoryVectorStore())

// 6. Register AITask element
registry.Register(bpmn.ElementTypeAITask,
    activities.NewAITaskConstructor(gateway, toolRegistry, modelRouter, ragSystem, promptManager))
```

---

## Examples

### Example 1: Simple Document Classification

**BPMN Process:**
```
[Start] → [Classify Document (AI)] → [Route by Type] → [End]
                            │
                    ┌───────┴───────┐
                    ▼               ▼
              [Process Invoice] [Process Report]
```

**AITask Configuration:**
```xml
<scriptTask id="classify" scriptType="ai">
  <script>Classify this document as "invoice", "report", or "other": {{doc_text}}</script>
  <extensionElements>
    <bpmn:model>gpt-4o-mini</bpmn:model>
    <bpmn:profile>fast</bpmn:profile>
    <bpmn:outputSchema>{
      "type": "object",
      "properties": {
        "category": {"type": "string", "enum": ["invoice", "report", "other"]},
        "confidence": {"type": "number"}
      },
      "required": ["category"]
    }</bpmn:outputSchema>
  </extensionElements>
</scriptTask>
```

**Next exclusive gateway condition:**
```xml
<script>classify_parsed.category == "invoice"</script>
```

### Example 2: Customer Support with RAG

**BPMN Process:**
```
[Start] → [Answer Query (AI+RAG)] → [Human Review] → [End]
```

**AITask Configuration:**
```xml
<scriptTask id="answer-query" scriptType="ai">
  <extensionElements>
    <bpmn:systemPrompt>You are a support agent. Answer based on provided context.</bpmn:systemPrompt>
    <bpmn:rag>knowledge-base</bpmn:rag>
    <bpmn:tools>lookup-order, check-shipping-status</bpmn:tools>
  </extensionElements>
</scriptTask>
```

### Example 3: Multi-Agent Report Generation

**BPMN Process:**
```
[Start] → [Research & Write (Multi-Agent AI)] → [Review] → [End]
```

**AITask Configuration:**
```xml
<scriptTask id="research-write" scriptType="ai">
  <extensionElements>
    <bpmn:agents>[
      {"name":"researcher","prompt":"Research {{topic}} in detail","model":"gpt-4o","outputKey":"research"},
      {"name":"writer","prompt":"Write executive summary based on: {{research}}","model":"gpt-4o","outputKey":"summary"},
      {"name":"formatter","prompt":"Format this as HTML: {{summary}}","model":"gpt-4o-mini","outputKey":"html"}
    ]</bpmn:agents>
  </extensionElements>
</scriptTask>
```

**Output variables available after execution:**
- `research-write_agent_research` — Research findings
- `research-write_agent_summary` — Executive summary
- `research-write_agent_html` — HTML-formatted report

---

## Performance Considerations

1. **Model Selection**: Use `profile="fast"` with `gpt-4o-mini` for simple classification, `profile="auto"` with `gpt-4o` for complex reasoning
2. **RAG Optimizations**: Keep documents concise, use appropriate `topK` values (3-5 is usually sufficient)
3. **Caching**: Enable for deterministic calls (same input → same output), especially in development/testing
4. **Streaming**: Use for user-facing interactions where latency matters
5. **Multi-Agent vs Single-Agent**: Multi-agent is powerful but slower (sequential calls). Use single-agent with tools for parallel-capable workflows
6. **Cost Management**: Set `CostLimiterGuardrail` and monitor `ai_total_cost` variable for budget control
