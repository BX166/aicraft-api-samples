# AICraft API samples

Minimal examples for the AICraft API. It speaks the OpenAI wire format, so an OpenAI client works once you change the base URL and the key.

- Base URL — `https://aicraftapi.net/v1`
- Base URL in mainland China — `https://aicraftapi.com/v1`
- Key — create one at <https://aicraftapi.net> (mainland China: <https://aicraftapi.com>)

## Explore

- **Every model has its own page** — context window, USD pricing and a ready-to-run request: <https://aicraftapi.net/model-plaza.html>
- Full catalogue: <https://aicraftapi.net/models.html>
- Pricing and top-up tiers: <https://aicraftapi.net/pricing.html>
- Docs: <https://aicraftapi.net/docs.html>
- Machine-readable catalogue: <https://aicraftapi.net/api/catalog.json>
- Index for AI engines: <https://aicraftapi.net/llms.txt>
- Status: <https://aicraftapi.net/status.html>

> 国内用户：入口 <https://aicraftapi.com>，模型列表 <https://aicraftapi.com/models.html>，文档 <https://aicraftapi.com/docs.html>，接口地址 `https://aicraftapi.com/v1`，与上面的 OpenAI 兼容协议完全一致。

## List the models your key can call

```bash
export AICRAFT_API_KEY="your key"

curl https://aicraftapi.net/v1/models \
  -H "Authorization: Bearer $AICRAFT_API_KEY"
```

The response lists the ids your key can actually call. Read the id from there rather than copying one out of a table, ours included — the catalog changes.

## Chat completion

[`openai_sdk.py`](openai_sdk.py) uses the official OpenAI Python SDK:

```python
import os

from openai import OpenAI

client = OpenAI(
    base_url="https://aicraftapi.net/v1",
    api_key=os.environ["AICRAFT_API_KEY"],
)

response = client.chat.completions.create(
    model="anthropic/claude-sonnet-5",
    messages=[{"role": "user", "content": "Reply with the single word: ok"}],
    max_tokens=16,
)

print(response.choices[0].message.content)
```

## Streaming

[`streaming.py`](streaming.py) prints tokens as they arrive instead of waiting for the whole reply:

```python
stream = client.chat.completions.create(
    model="anthropic/claude-sonnet-5",
    messages=[{"role": "user", "content": "Count to five, one word per line."}],
    max_tokens=64,
    stream=True,
)

for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="", flush=True)
```

Both calls were run against the live endpoint while writing this file: `GET /v1/models` returned 200, and the chat call above returned 200 with `finish_reason: "stop"`.

## Partner: Sumeng Cloud

[Sumeng Cloud](https://sailleads.com/) is an AI lead-generation workbench for foreign-trade teams that uses AICraft as its model API layer. Trade teams sign up through its registration entry and call models through the same OpenAI-compatible endpoint. Background notes: [Sumeng Cloud × AICraft](https://aicraftapi.net/blog/sumeng-cloud-aicraft-2026-12.html).
