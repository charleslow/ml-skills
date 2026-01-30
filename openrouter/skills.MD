# OpenRouter Provider Routing

Route requests to specific providers via the `provider` object in the request body.

## Basic Usage

```python
response = client.chat.completions.create(
    model="meta-llama/llama-3.3-70b-instruct",
    messages=[{"role": "user", "content": "Hello"}],
    extra_body={
        "provider": {
            "order": ["groq", "cerebras"],
            "allow_fallbacks": False
        }
    }
)
```

## Provider Object Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `order` | string[] | - | Provider slugs to try in order |
| `allow_fallbacks` | bool | `true` | Fall back to other providers if preferred unavailable |
| `only` | string[] | - | *Only* allow these providers |
| `ignore` | string[] | - | Skip these providers |
| `sort` | string | - | `"price"`, `"throughput"`, or `"latency"` |
| `quantizations` | string[] | - | Filter by quantization: `int4`, `int8`, `fp8`, `fp16`, `bf16` |
| `data_collection` | string | `"allow"` | `"allow"` or `"deny"` (privacy filtering) |
| `require_parameters` | bool | `false` | Only use providers supporting all request params |

## Model Slug Shortcuts

Append to any model slug:

- `:nitro` — sort by throughput (fastest)
- `:floor` — sort by price (cheapest)

```python
model="meta-llama/llama-3.3-70b-instruct:nitro"
```

## Common Provider Slugs

`groq`, `cerebras`, `together`, `fireworks`, `deepinfra`, `lepton`, `sambanova`, `anyscale`, `replicate`, `azure`, `openai`, `anthropic`, `google`

## Examples

**Force single provider, no fallback:**
```python
"provider": {"order": ["groq"], "allow_fallbacks": False}
```

**Fastest provider:**
```python
"provider": {"sort": "throughput"}
```

**Cheapest provider:**
```python
"provider": {"sort": "price"}
```

**Exclude a provider:**
```python
"provider": {"ignore": ["together"]}
```

**Require FP16 quantization:**
```python
"provider": {"quantizations": ["fp16"]}
```

## Notes

- Provider slugs are lowercase
- Copy exact slug from model page (some have variants like `deepinfra/turbo`)
- Default behavior: load-balanced by price with automatic fallbacks
- Setting `order` or `sort` disables load balancing
