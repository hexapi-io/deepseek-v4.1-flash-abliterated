![DeepSeek V4.1 Flash Abliterated API cover](cover.jpg)

# DeepSeek V4.1 Flash Abliterated API on HEX

DeepSeek V4.1 Flash Abliterated API on HEX. OpenAI-compatible streaming, exact model ID, current token pricing, and OpenCode configuration.

[Get a HEX key](https://hexapi.io/app/chat) · [API docs](https://hexapi.io/docs) · [Model pricing](https://hexapi.io/pricing) · [Telegram bot](https://t.me/hexapi_app)

## Quickstart

Send the exact model ID `deepseek-v4.1-flash-abliterated` to the OpenAI-compatible Chat Completions endpoint. Set `HEX_API_KEY` in your shell before running the example.

```bash
curl --fail-with-body https://api.hexapi.io/v1/chat/completions \
  -H "Authorization: Bearer $HEX_API_KEY" \
  -H 'Content-Type: application/json' \
  --data '{"model":"deepseek-v4.1-flash-abliterated","messages":[{"role":"user","content":"Summarize three practical ways to reduce duplicate rows in a CSV. Return a three-item list."}],"max_tokens":512}'
```

## Working with DeepSeek V4.1 Flash Abliterated

For interactive workflows, consume the stream as it arrives and handle transient failures with bounded backoff. Use a representative prompt and check the current pricing before rolling out at volume.

Use `"stream": true` for a server-sent event stream. Read chunks incrementally and retry with backoff if the service returns HTTP 429.

## OpenCode and model catalog

Refresh your HEX setup in the bot, then select **DeepSeek V4.1 Flash Abliterated** in OpenCode. See the [HEX OpenCode setup](https://github.com/hexapi-io/hex-opencode-setup) and the [Abliterated and uncensored AI model catalog](https://github.com/hexapi-io/hex-model-catalog) for related models.

HEX provides hosted API access. Use the model under the [HEX Terms](https://hexapi.io/terms).
