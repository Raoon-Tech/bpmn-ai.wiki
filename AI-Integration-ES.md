# Integración de IA

El motor BPMN-AI proporciona **integración de IA nativa y de primera clase** — no como una ocurrencia tardía o un complemento externo, sino como un tipo de elemento central que participa en el mismo modelo de ejecución que cualquier otra construcción BPMN.

Este es el diferenciador clave de este motor: puedes modelar un proceso de negocio visualmente y colocar agentes de IA en cualquier punto del flujo, con acceso completo a variables de proceso, llamadas a herramientas, contexto RAG, salida estructurada y orquestación multi-agente.

---

## Descripción General de la Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                  Elemento AITask                              │
│  (internal/element/activities/ai_task.go)                    │
│                                                              │
│  Execute(ctx, execCtx)                                       │
│    ├─ buildPrompt()        → Template + sustitución vars     │
│    ├─ resolveSystemPrompt()→ Del campo o variable contexto   │
│    ├─ resolveModel()       → ModelRouter.Resolve()            │
│    ├─ resolveTools()       → ToolRegistry.GetFunctions()      │
│    ├─ Enriquecimiento RAG → RAGSystem.EnrichPrompt()          │
│    ├─ gw.Generate()        → Reenviar al proveedor de IA     │
│    └─ setOutputVariables() → Almacenar resultados en vars     │
│                                                              │
│  executeMultiAgent() → MultiAgentExecutor.Execute()           │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼
┌──────────────────────────────────────────────────────────────┐
│                    Router de Modelo                            │
│  (pkg/ai/router.go)                                           │
│                                                               │
│  Resolve(perfil, modelo, necesitaTools, necesitaSchema)        │
│    ├─ Resolver perfil → obtener nombre del modelo del perfil  │
│    ├─ Resolver alias  → "gpt-4o" → "openai/gpt-4o"           │
│    ├─ Verificar catálogo → 60+ modelos, verificación caps     │
│    ├─ Verificar proveedor → ProviderPool.Get("openai")         │
│    └─ Respaldo → cualquier proveedor disponible                │
└───────────────────────┬─────────────────────────────────────┘
                        │
          ┌─────────────┼──────────────┐
          ▼             ▼              ▼
    ┌──────────┐  ┌──────────┐  ┌──────────┐
    │ OpenAI   │  │Anthropic │  │OpenRouter│  ← 200+ modelos
    │ Provider │  │ Provider │  │ Pasarela │
    └──────────┘  └──────────┘  └────┬─────┘
                                      │
                           ┌──────────┴──────────┐
                           ▼                     ▼
                    ┌──────────────┐   ┌──────────────────┐
                    │ Pasarela de  │   │ Pasarela         │
                    │ Respaldo     │   │ Multi-Proveedor  │
                    │ (primario→sec)│   │ (lista ordenada) │
                    └──────────────┘   └──────────────────┘
                           │                     │
                           ▼                     ▼
                    ┌─────────────────────────────────────┐
                    │        Pasarela con Caché            │
                    │   (MemoryCache o RedisCache)          │
                    └─────────────────────────────────────┘
```

---

## Elemento BPMN AITask

El `AITask` es un elemento BPMN personalizado que integra llamadas de IA/LLM directamente en la ejecución del proceso. Definido en `internal/element/activities/ai_task.go`.

### Cómo Funciona

Cuando el motor encuentra un AITask durante la ejecución:

1. **Resolución del Prompt** — El prompt se construye desde el campo `scriptBody` del elemento o se resuelve desde el `PromptManager` mediante `promptRef`. Las variables en formato `{{varName}}` se sustituyen de las variables del proceso.

2. **Prompt del Sistema** — Se resuelve desde el campo `systemPrompt` del elemento, desde la variable de contexto `ai_system_prompt`, o se deja vacío.

3. **Selección del Modelo** — El modelo se resuelve a través del `ModelRouter`:
   - Desde el campo `model` del elemento
   - Desde la variable de contexto `ai_model`
   - Desde el modelo predeterminado del perfil (perfil "auto" → `gpt-4o`)
   - Los perfiles resuelven: "auto", "fast" (gpt-4o-mini), "complex" (gpt-4o), "cheap" (gpt-4o-mini)

4. **Resolución de Herramientas** — Si se especifican `tools`, se cargan desde el `ToolRegistry` y se pasan al proveedor de IA (function calling).

5. **Enriquecimiento RAG** — Si se especifica una colección RAG, el prompt se enriquece con documentos relevantes recuperados mediante búsqueda de similitud de embeddings.

6. **Llamada de IA** — La `Gateway` resuelta (que podría ser OpenAI, Anthropic, OpenRouter, o una versión envuelta como `FallbackGateway` o `CachedGateway`) ejecuta la solicitud.

7. **Procesamiento de Salida** — La respuesta de la IA se almacena como variables de proceso:
   - `{id}_result` — Respuesta de texto sin procesar
   - `{id}_model` — Modelo utilizado
   - `{id}_tokens_in` / `{id}_tokens_out` — Conteos de tokens
   - `{id}_cost` — Costo estimado para esta llamada
   - `ai_total_cost` — Costo acumulado en todas las llamadas de IA
   - `{id}_tool_calls` — Llamadas a herramientas realizadas (JSON)
   - `{id}_parsed` — Salida estructurada analizada (si se establece `outputSchema`)
   - `{id}_validation_error` — Error de validación de esquema (si lo hay)

8. **El Flujo Continúa** — Devuelve `ActionRoute` — la ejecución procede al siguiente elemento como de costumbre.

### Ejecución Multi-Agente

Si el campo `agents` está establecido, el AITask cambia al modo multi-agente:

```json
[
  {
    "name": "investigador",
    "prompt": "Investiga {{topic}} y proporciona hallazgos clave",
    "model": "gpt-4o",
    "systemPrompt": "Eres un asistente de investigación",
    "outputKey": "research"
  },
  {
    "name": "escritor",
    "prompt": "Escribe un informe basado en: {{research}}",
    "model": "gpt-4o-mini",
    "outputKey": "report"
  }
]
```

- Los agentes se ejecutan **secuencialmente**, con resultados de agentes anteriores disponibles mediante sustitución `{{outputKey}}`
- La salida de cada agente se almacena como `{id}_agent_{outputKey}`
- Si un agente falla, la ejecución continúa con un mensaje de error como su salida
- Todos los agentes comparten la misma `Gateway` (pero pueden usar diferentes modelos)

---

## Referencia de Configuración XML

### AITask Básico

```xml
<scriptTask id="clasificar-ticket" name="Clasificar Ticket" scriptType="ai">
  <script>Clasifica este ticket: {{ticket_description}}</script>
  <extensionElements>
    <bpmn:systemPrompt>Eres un clasificador de tickets de soporte.</bpmn:systemPrompt>
  </extensionElements>
</scriptTask>
```

### AITask con Llamada a Herramientas

```xml
<scriptTask id="buscar-pedido" name="Buscar Detalles de Pedido" scriptType="ai">
  <extensionElements>
    <bpmn:model>gpt-4o</bpmn:model>
    <bpmn:profile>auto</bpmn:profile>
    <bpmn:systemPrompt>Eres un asistente de pedidos. Usa herramientas para encontrar info.</bpmn:systemPrompt>
    <bpmn:tools>search-orders,get-customer</bpmn:tools>
    <bpmn:promptRef>order-lookup@2</bpmn:promptRef>
  </extensionElements>
</scriptTask>
```

### AITask con Salida Estructurada (JSON Schema)

```xml
<scriptTask id="extraer-factura" name="Extraer Datos de Factura" scriptType="ai">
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

### AITask con RAG (Generación Aumentada por Recuperación)

```xml
<scriptTask id="responder-consulta" name="Responder desde Base de Conocimiento" scriptType="ai">
  <extensionElements>
    <bpmn:systemPrompt>Responde basado en el contexto proporcionado.</bpmn:systemPrompt>
    <bpmn:rag>default</bpmn:rag>
    <bpmn:promptRef>kb-qa</bpmn:promptRef>
  </extensionElements>
</scriptTask>
```

### AITask con Orquestación Multi-Agente

```xml
<scriptTask id="investigar-escribir" name="Investigar y Escribir Informe" scriptType="ai">
  <extensionElements>
    <bpmn:agents>[
      {"name":"investigador","prompt":"Investiga {{topic}} en detalle","model":"gpt-4o","outputKey":"research"},
      {"name":"escritor","prompt":"Escribe resumen ejecutivo basado en: {{research}}","model":"gpt-4o","outputKey":"summary"},
      {"name":"formateador","prompt":"Formatea como HTML: {{summary}}","model":"gpt-4o-mini","outputKey":"html"}
    ]</bpmn:agents>
  </extensionElements>
</scriptTask>
```

### Referencia de Datos de Extensión

| Clave | Tipo | Descripción |
|---|---|---|
| `scriptBody` | string | Texto del prompt en línea |
| `model` | string | Nombre del modelo (ej., `gpt-4o`, `claude-sonnet-4-6`) |
| `profile` | string | Perfil de enrutamiento: `auto`, `fast`, `cheap`, `complex` |
| `systemPrompt` | string | Prompt del sistema |
| `outputSchema` | JSON | JSON Schema para validación de salida estructurada |
| `promptRef` | string | Referencia a plantilla de PromptManager (`name`, `name@2`, `name#sha256`) |
| `rag` | string | Nombre de la colección RAG |
| `agents` | JSON | Array de definiciones de agentes |
| `tools` | string | Nombres de herramientas separados por comas |
| `stream` | bool | Habilitar streaming de tokens (true/false) |

---

## Router de Modelo

El `ModelRouter` (`pkg/ai/router.go:221-413`) es el cerebro del sistema de IA. Enruta solicitudes al mejor proveedor disponible según los requisitos del modelo, capacidades y perfiles configurados.

### Modelos Soportados (60+)

El `DefaultCatalog` (`pkg/ai/router.go:39-124`) incluye modelos de:

| Proveedor | Modelos |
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
| **Groq** | Llama 4, Llama 3.3 70B, Mixtral 8x7B (ultra-rápido) |
| **OpenRouter** | Enruta a 200+ modelos a través de una sola API |

### Capacidades del Modelo (Máscara de Bits)

```go
CapabilityToolCall   = 1 << 0  // Llamada a funciones/herramientas
CapabilityStructured = 1 << 1  // Salida estructurada JSON
CapabilityVision     = 1 << 2  // Entrada de imágenes
CapabilityReasoning  = 1 << 3  // Modelos de razonamiento (o1, o3, etc.)
CapabilityStreaming  = 1 << 4  // Streaming de tokens
```

### Orden de Resolución de Enrutamiento

Cuando se llama a `Resolve(perfil, modelo, herramientas, esquema)`:

```
1. Búsqueda de perfil    → Si no se especifica modelo, resolver desde perfil
2. Resolución de alias   → "gpt-4o" → "openai/gpt-4o"
3. Verificación catálogo → Encontrar el modelo en DefaultCatalog
4. Verificación capacidad→ ¿El modelo soporta herramientas/esquema requeridos?
   ├─ Sí → Devolver proveedor de ProviderPool
   └─ No → findBestMatch() con el mismo proveedor
5. Verificación proveedor→ ¿Está el proveedor disponible en el pool?
   ├─ Sí → Devolverlo
   └─ No → findBestMatch() en todos los proveedores
6. Respaldo → Cualquier proveedor disponible
```

### Perfiles

| Perfil | Modelo Predeterminado | Máx Tokens | Prioridad |
|---|---|---|---|
| `auto` | gpt-4o | 4096 | calidad |
| `fast` | gpt-4o-mini | 2048 | velocidad |
| `cheap` | gpt-4o-mini | 1024 | costo |
| `complex` | gpt-4o | 8192 | calidad |

Cuando OpenRouter está configurado, los perfiles usan nombres de modelo con prefijo `openrouter/`.

---

## Pool de Proveedores

El `ProviderPool` (`pkg/ai/router.go:189-219`) es un registro seguro para hilos de instancias `Gateway` con nombre.

### Registro en main.go

```go
providerPool := ai.NewProviderPool()

// OpenRouter (principal)
providerPool.Add("openrouter", openRouterGateway)

// Proveedores clásicos
providerPool.Add("primary", primaryGateway)
providerPool.Add("anthropic", anthropicGateway)
providerPool.Add("groq", groqGateway)

// Proveedores personalizados adicionales
providerPool.Add("my-custom", customGateway)
```

### Implementaciones de Gateway

| Gateway | Archivo | Descripción |
|---|---|---|
| `OpenAIProvider` | `pkg/ai/openai.go` | APIs compatibles con OpenAI (GPT, OpenRouter, Groq, etc.) |
| `AnthropicProvider` | `pkg/ai/anthropic.go` | API de Anthropic Claude |
| `FallbackGateway` | `pkg/ai/fallback.go` | Conmutación por error Primario → Secundario |
| `CrossProviderGateway` | `pkg/ai/cross_provider.go` | Lista ordenada con anulación de modelo por opción |
| `CachedGateway` | `pkg/ai/cache.go` | Almacena en caché respuestas (memoria o Redis) |

---

## Sistema RAG

El sistema RAG (`pkg/ai/rag.go:15-101`) enriquece los prompts de IA con contexto relevante de un almacén de documentos.

### Componentes

| Componente | Archivo | Descripción |
|---|---|---|
| `Embedder` (interfaz) | `pkg/ai/embedding.go:23` | Cualquier proveedor de embeddings |
| `OpenAIEmbedder` | `pkg/ai/embedding.go:27-67` | Embeddings de OpenAI (text-embedding-3-small) |
| `VectorStore` (interfaz) | `pkg/ai/vectorstore.go:23-28` | Abstracción de base de datos vectorial |
| `InMemoryVectorStore` | `pkg/ai/vectorstore.go:30-116` | En memoria con búsqueda de similitud coseno |
| `RAGSystem` | `pkg/ai/rag.go:15-101` | Orquesta embedding + búsqueda + enriquecimiento |

### Uso

```go
// Configuración
embedder, _ := ai.NewOpenAIEmbedder(apiKey, baseURL)
rag := ai.NewRAGSystem(embedder)
rag.AddCollection("base-conocimiento", ai.NewInMemoryVectorStore())

// Indexar documentos
rag.Index(ctx, "base-conocimiento", []ai.Document{
    {ID: "doc-1", Content: "Nuestra política de devolución permite devoluciones de 30 días..."},
    {ID: "doc-2", Content: "El envío toma de 3 a 5 días hábiles..."},
})

// Enriquecer un prompt
enriquecido, _ := rag.EnrichPrompt(ctx, "base-conocimiento", "¿Cuál es tu política de devolución?", 3)
// Resultado: "¿Cuál es tu política de devolución?\n\nContexto relevante:\n[1] Nuestra política de devolución permite devoluciones de 30 días..."
```

---

## Registro de Herramientas

El `ToolRegistry` (`pkg/ai/tools.go:8-93`) gestiona herramientas invocables por IA (function calling).

```go
registry := ai.NewToolRegistry()

registry.Register(ai.ToolDefinition{
    Name:        "buscar-pedidos",
    Description: "Buscar pedidos por ID de cliente o ID de pedido",
    Parameters:  json.RawMessage(`{
        "type": "object",
        "properties": {
            "query": {"type": "string"},
            "limit": {"type": "integer", "default": 10}
        },
        "required": ["query"]
    }`),
    Function: func(ctx context.Context, args json.RawMessage) (string, error) {
        // Tu lógica de negocio aquí
        return `{"orders": [...]}`, nil
    },
})
```

---

## Guardrails (Barandillas de Seguridad)

El sistema de guardrails (`pkg/ai/guardrail.go:12-285`) proporciona restricciones de seguridad para llamadas de IA.

### Guardrails Disponibles

| Guardrail | Descripción |
|---|---|
| `TimeoutGuardrail` | Asegura que el contexto tenga un plazo — evita llamadas colgadas |
| `TokenLimitGuardrail` | Rechaza solicitudes que exceden el límite máximo de tokens |
| `CostLimiterGuardrail` | Estima el costo antes de la ejecución, verifica el costo real después |
| `PIIRedactorGuardrail` | Redacta PII de las solicitudes (email, teléfono, SSN, tarjeta, IP) |
| `HumanInTheLoopGuardrail` | Marca respuestas de baja confianza para revisión humana |

### Redacción de PII (Patrones Predeterminados)

| Patrón | Reemplaza con |
|---|---|
| Email | `[EMAIL]` |
| Teléfono | `[PHONE]` |
| SSN (###-##-####) | `[SSN]` |
| Tarjeta de crédito (16 dígitos) | `[CC]` |
| Dirección IP | `[IP]` |

---

## Caché de Respuestas

El sistema de caché (`pkg/ai/cache.go:11-200`) reduce costos y latencia para llamadas de IA repetidas.

### Implementaciones

| Caché | Descripción |
|---|---|
| `NoopCache` | Sin caché (predeterminado) |
| `MemoryCache` | En memoria con TTL configurable |
| `redisCache` | Respaldo en Redis (estructura definida, necesita inyección de cliente) |

### CachedGateway (Patrón Decorador)

```go
cache := ai.NewMemoryCache(5 * time.Minute)
cachedGW := ai.NewCachedGateway(gatewayInterno, cache, 5*time.Minute)

// Primera llamada → va al proveedor, se almacena en caché
resp, _ := cachedGW.Generate(ctx, req)

// Segunda llamada (mismo modelo + sistema + mensajes) → desde caché
resp, _ = cachedGW.Generate(ctx, req) // ¡Acierto de caché!
```

---

## Validador de Esquemas

El validador de esquemas (`pkg/ai/schema.go:10-62`) valida respuestas de IA contra JSON Schema usando `gojsonschema`.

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

result, err := validator.Validate(schema, `{"name": "Juan", "age": 30}`)
if err == nil {
    fmt.Println(result["name"]) // "Juan"
}
```

---

## Seguimiento de Costos

El `AITask` incluye estimación de costos incorporada basada en uso de tokens y precios del modelo:

```go
precios := map[string]struct{ in, out float64 }{
    "gpt-4o":            {0.01, 0.03},
    "gpt-4o-mini":       {0.0015, 0.006},
    "claude-sonnet-4-6": {0.03, 0.15},
    // ... más modelos
}

costo = (tokensIn/1000 * precioPor1KIn) + (tokensOut/1000 * precioPor1KOut)
```

El costo acumulado en todas las llamadas de IA en una instancia se rastrea en la variable de proceso `ai_total_cost`.

---

## Referencia de Configuración de IA

### Variables de Entorno

| Variable | Predeterminado | Descripción |
|---|---|---|
| `AI_OPENROUTER_API_KEY` | — | Clave API de OpenRouter (toma prioridad) |
| `AI_API_KEY` | — | Clave API del proveedor |
| `AI_PROVIDER` | `openai` | Nombre del proveedor (openai, anthropic) |
| `AI_BASE_URL` | — | URL base de API personalizada |
| `AI_DEFAULT_MODEL` | `gpt-4o` | Modelo predeterminado para perfil "auto" |
| `AI_FALLBACK_MODEL` | `gpt-4o-mini` | Modelo de respaldo |
| `AI_MAX_TOKENS` | `4096` | Máximo de tokens por solicitud |
| `AI_TEMPERATURE` | `0.7` | Temperatura de generación |
| `AI_TIMEOUT` | `60s` | Tiempo de espera de llamada de IA |
| `AI_DEFAULT_PROFILE` | `auto` | Perfil de enrutamiento predeterminado |
| `AI_ANTHROPIC_API_KEY` | — | Proveedor Anthropic adicional |
| `AI_GROQ_API_KEY` | — | Proveedor Groq adicional |
| `AI_EXTRA_PROVIDERS` | — | `nombre:clave:url,nombre:clave:url` |
| `AI_CACHE_ENABLED` | `false` | Habilitar caché de respuestas |
| `AI_CACHE_TTL` | `5m` | TTL de caché |
| `AI_CACHE_TYPE` | `memory` | Tipo de caché (memory, redis) |

---

## Ejemplos

### Ejemplo 1: Clasificación Simple de Documentos

**Proceso BPMN:**
```
[Inicio] → [Clasificar Documento (IA)] → [Enrutar por Tipo] → [Fin]
                            │
                    ┌───────┴───────┐
                    ▼               ▼
              [Procesar Factura] [Procesar Informe]
```

**Configuración AITask:**
```xml
<scriptTask id="clasificar" scriptType="ai">
  <script>Clasifica este documento como "factura", "informe" u "otro": {{doc_text}}</script>
  <extensionElements>
    <bpmn:model>gpt-4o-mini</bpmn:model>
    <bpmn:profile>fast</bpmn:profile>
    <bpmn:outputSchema>{
      "type": "object",
      "properties": {
        "category": {"type": "string", "enum": ["factura", "informe", "otro"]},
        "confidence": {"type": "number"}
      },
      "required": ["category"]
    }</bpmn:outputSchema>
  </extensionElements>
</scriptTask>
```

### Ejemplo 2: Soporte al Cliente con RAG

**Configuración AITask:**
```xml
<scriptTask id="responder-consulta" scriptType="ai">
  <extensionElements>
    <bpmn:systemPrompt>Eres un agente de soporte. Responde basado en el contexto proporcionado.</bpmn:systemPrompt>
    <bpmn:rag>base-conocimiento</bpmn:rag>
    <bpmn:tools>buscar-pedido, verificar-estado-envio</bpmn:tools>
  </extensionElements>
</scriptTask>
```

### Ejemplo 3: Generación de Informe Multi-Agente

**Configuración AITask:**
```xml
<scriptTask id="investigar-escribir" scriptType="ai">
  <extensionElements>
    <bpmn:agents>[
      {"name":"investigador","prompt":"Investiga {{topic}} en detalle","model":"gpt-4o","outputKey":"research"},
      {"name":"escritor","prompt":"Escribe resumen ejecutivo basado en: {{research}}","model":"gpt-4o","outputKey":"summary"},
      {"name":"formateador","prompt":"Formatea como HTML: {{summary}}","model":"gpt-4o-mini","outputKey":"html"}
    ]</bpmn:agents>
  </extensionElements>
</scriptTask>
```

**Variables de salida disponibles después de la ejecución:**
- `investigar-escribir_agent_research` — Hallazgos de investigación
- `investigar-escribir_agent_summary` — Resumen ejecutivo
- `investigar-escribir_agent_html` — Informe formateado en HTML

---

## Consideraciones de Rendimiento

1. **Selección de Modelo**: Usa `profile="fast"` con `gpt-4o-mini` para clasificación simple, `profile="auto"` con `gpt-4o` para razonamiento complejo
2. **Optimizaciones RAG**: Mantén los documentos concisos, usa valores `topK` apropiados (3-5 suele ser suficiente)
3. **Caché**: Actívala para llamadas deterministas (misma entrada → misma salida), especialmente en desarrollo/pruebas
4. **Streaming**: Úsalo para interacciones orientadas al usuario donde la latencia importa
5. **Multi-Agente vs Agente Único**: Multi-agente es potente pero más lento (llamadas secuenciales). Usa agente único con herramientas para flujos con capacidad paralela
6. **Gestión de Costos**: Establece `CostLimiterGuardrail` y monitorea la variable `ai_total_cost` para control de presupuesto
