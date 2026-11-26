# Bhajanlal Pro Max 2.5 Free

Bhajanlal Pro Max 2.5 Free is a free coding assistant API built on a LoRA fine-tune of
[Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct), served through
an OpenAI-compatible HTTP endpoint.

## Base Model

- Architecture: Qwen2.5-0.5B-Instruct (0.5B parameters)
- Fine-tune: LoRA merge (v1-v4) trained on coding, agentic tool-use, and reasoning data
- Context window: 32,768 tokens
- Max output: 8,192 tokens

## API Endpoint

- Base URL: `https://bhajanlal-api-production.up.railway.app/v1`
- Chat completions: `POST /v1/chat/completions`
- Models list: `GET /v1/models`
- Health check: `GET /health`

## Authentication

All requests require a Bearer token via the `BHAJANLAL_API_KEY` environment variable:

```
Authorization: Bearer $BHAJANLAL_API_KEY
```

## Supported Parameters

| Parameter | Supported | Notes |
|-----------|-----------|-------|
| `temperature` | No | Hardcoded server-side (0.0-0.2) |
| `top_p` | No | Not configurable |
| `top_k` | No | Not supported |
| `max_tokens` | Yes | Capped at 8,192 |
| `stream` | Yes | SSE streaming supported |
| `tools` | Yes | OpenAI function-calling format |
| `reasoning` | Yes | Outputs `reasoning_content` field |

## Pricing

Free tier: $0.00 input / $0.00 output per 1M tokens.

## Quickstart (curl)

```bash
curl -X POST https://bhajanlal-api-production.up.railway.app/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $BHAJANLAL_API_KEY" \
  -d '{
    "model": "pro-max-2.5-free",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": false
  }'
```

## OpenCode Configuration

Add to `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai",
  "provider": {
    "bhajanlal": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Bhajanlal",
      "options": {
        "baseURL": "https://bhajanlal-api-production.up.railway.app/v1"
      },
      "models": {
        "pro-max-2.5-free": {
          "name": "Bhajanlal Pro Max 2.5 Free"
        }
      }
    }
  }
}
```

Set `export BHAJANLAL_API_KEY="your-key"` in your terminal.

## License

MIT
