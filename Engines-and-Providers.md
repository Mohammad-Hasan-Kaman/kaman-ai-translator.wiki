# Engines and Providers

The translation model is deliberately **not** baked into the app. Kaman AI Translator
ships three transports behind one interface, and you choose the provider in Settings.

| Provider | Transport | Best for |
|---|---|---|
| **Google Gemini** | The official `google-genai` SDK | Highest-quality results with a hosted model, and native support for the image/scanned-page flow. |
| **Any OpenAI-compatible server** | A plain `urllib.request` POST to `/chat/completions` | Local models (Ollama, LM Studio, llama.cpp), self-hosted vLLM, or a cloud aggregator — anything that speaks the OpenAI chat-completions shape. |
| **Anthropic Claude** | Anthropic's native Messages API over plain `urllib.request` | A hosted Claude model (default `claude-sonnet-5-5`); the only paid engine, with a cost estimate shown before long runs. |

---

## The engine interface

All three engines subclass `BaseEngine` and implement the same method:

```python
def generate(self, prompt, system=None, image_png=None, json_mode=True) -> str
```

`make_engine(cfg)` picks the implementation from the saved configuration:

```python
def make_engine(cfg):
    provider = cfg.get("provider", "gemini")
    if provider == "openai":
        return OpenAICompatEngine(base_url, api_key, model, temperature)
    if provider == "anthropic":
        # key required; a blank model (or the Gemini default) becomes
        # claude-sonnet-5-5; default base mode forces https://api.anthropic.com
        return AnthropicEngine(api_key, model, temperature, base_url=base_url)
    key = (cfg.get("api_key") or "").strip()
    if not key:
        raise TranslationError("API key گوگل تنظیم نشده است.")
    return GeminiEngine(key, model, temperature)
```

Notice the asymmetry: the OpenAI-compatible path does **not** require a key — a local
server usually needs none, so the key defaults to the literal string `not-needed`. The
Gemini path refuses to construct without one. The Anthropic path also refuses to
construct without a key, and it substitutes the Claude default model
(`claude-sonnet-5-5`) when the configured model is blank or still the Gemini
default — a raw config carries the Gemini model id, which is not a Claude model.

The Gemini SDK is imported **lazily**, inside `GeminiEngine.__init__`. A user running
purely against a local Ollama server never pays the import cost, and the app starts
even if the SDK is not installed.

---

## Google Gemini

`GeminiEngine` wraps `genai.Client(api_key=...)` and issues
`client.models.generate_content(...)`.

### Getting an API key

The engine needs a free Google AI Studio key (no card): sign in at [aistudio.google.com](https://aistudio.google.com), choose **Get API key** -> **Create API key**, then paste the key into the Gemini profile in Settings and run the connection test. AI Studio is available only in supported regions; if it does not open, connect from a supported region - the app needs the same route when calling the API.

**The request configuration:**

| Setting | Value |
|---|---|
| `temperature` | From the config (default **0.1**) |
| `system_instruction` | The direction's system prompt, plus the structure block when one exists |
| `response_mime_type` | `"application/json"` when JSON output is requested |

The system prompt is passed as a proper `system_instruction` rather than being
concatenated into the user message, so the model treats it as a standing instruction
rather than as text to translate.

### Retry and backoff

`GeminiEngine._call` retries up to **4 attempts**:

| Condition | Behaviour |
|---|---|
| `APIError` with code `429` or `503`, attempt < 3 | Sleep, then retry |
| `APIError` with code `429`, attempt == 3 (the last one) | Raise `QuotaExhaustedError` |
| Any other `APIError` | Raise `TranslationError` immediately |
| Transport-level failure (connection reset, DNS, SDK timeout) | Retried with the same backoff; after the last attempt, raised as a `TranslationError` describing the connection failure |

The backoff is **exponential with a 4-second base**: the delay starts at 4 seconds and
doubles on each retry (4 → 8 → 16). A non-retryable error is not retried at all — it
fails fast so the user sees the real cause instead of waiting through four timeouts.

### The recitation guard

Gemini can refuse a passage on copyright grounds, and it does so by returning an empty
body with `finish_reason = RECITATION`. The engine detects that specific case and
**retries once** with an added instruction:

> "If a direct translation is blocked, paraphrase the passage in your own words while
> preserving the meaning."

If the second attempt also comes back empty, the app raises a `TranslationError`
explaining that the passage was blocked by the copyright guard and should be marked
for manual review — rather than silently producing an empty page.

---

## OpenAI-compatible servers

`OpenAICompatEngine` posts to `{base_url}/chat/completions` with `urllib.request` —
no third-party HTTP client, so there is no extra dependency and nothing to keep
updated.

**The request payload:**

```json
{
  "model": "...",
  "messages": [
    {"role": "system", "content": "<system prompt + structure block>"},
    {"role": "user",   "content": "<chunk text>"}
  ],
  "temperature": 0.1,
  "response_format": {"type": "json_object"}
}
```

The `Authorization: Bearer ***` header is always sent, even when the key is
`not-needed`; local servers ignore it.

### Retry and backoff

`_post` also retries up to **4 attempts**, with a **2-second base** that doubles
(2 → 4 → 8):

| Condition | Behaviour |
|---|---|
| HTTP `429` on the last attempt | Raise `QuotaExhaustedError` (the server's body is included, truncated to 300 characters) |
| HTTP `429`, `500`, `502`, `503` before the last attempt | Sleep, then retry |
| `TimeoutError` before the last attempt | Sleep, then retry |
| `URLError` (connection refused, DNS failure) before the last attempt | Sleep, then retry — a local server that is still starting up recovers on its own |
| `URLError` on the last attempt | Raise `TranslationError` naming the base URL and the reason |
| Any other HTTP error | Raise `TranslationError` with the status code and the server's response body |

The request timeout is **600 seconds**, which matters for large local models on CPU.

### The structured-output fallback

Some OpenAI-compatible servers do not implement `response_format`. The engine handles
this by catching the error and checking the message for `response_format`, `HTTP 400`,
or `HTTP 422`; on a match it **removes the `response_format` key and retries the
request once** without it.

The same applies to the response shape: `_extract_content` reads
`choices[0].message.content` as a string, and if the server returns a list of content
parts instead, it joins the `text` parts. Both shapes are common in the wild.

### Truncation detection

All three engines watch the provider's finish signal. If the OpenAI-compatible server
answers with `finish_reason` `length`/`max_tokens`, Gemini stops with
`MAX_TOKENS`, or Claude stops with `stop_reason` `max_tokens`, the reply was cut off — almost always because the context window is
too small for a book chunk. `generate` raises a specific error that says exactly
that and names the remedies (raise Ollama's `num_ctx`, or reduce the chunk size),
instead of letting the half-reply surface as a generic "invalid JSON" failure.

---

## Anthropic Claude

`AnthropicEngine` posts to `{base_url}/v1/messages` with `urllib.request` — no
third-party HTTP client and no extra dependency, like the OpenAI-compatible engine.

**The request payload:**

```json
{
  "model": "claude-sonnet-5-5",
  "max_tokens": 8192,
  "temperature": 0.1,
  "system": "<system prompt + structure block>",
  "messages": [{"role": "user", "content": [{"type": "text", "text": "<chunk text>"}]}]
}
```

The headers are `Content-Type: application/json`, `x-api-key: <key>` and
`anthropic-version: 2023-06-01`. The system prompt is a top-level `system` field, not
a message. `max_tokens` is mandatory in this API, so a default of **8192** is always
sent.

Anthropic has no `response_format` flag, so JSON is requested by appending
"Return only valid JSON, nothing else." to the system instruction; the translation
prompts already demand a JSON object, so the shape the app parses is the same as for
the other engines.

### The Base URL

The engine's default endpoint is `https://api.anthropic.com`. Settings offers a
server choice: **"Anthropic (default)"** uses the direct endpoint whatever the stored
address says, and **"Custom Base URL"** uses the stored address — an
Anthropic-compatible gateway, for users who do not want to call Anthropic directly.
The address field is editable only in Custom mode; the choice and the custom address
are stored in the Anthropic profile, validated, and used for the `/v1/messages` call.
A stored loopback address from the OpenAI profile is never adopted as the Anthropic
endpoint.

### Retry and backoff

`_post` retries up to **4 attempts**, with a **2-second base** that doubles
(2 → 4 → 8):

| Condition | Behaviour |
|---|---|
| HTTP `401` or `403` | Raise `TranslationError` (invalid key) immediately |
| HTTP `404` | Raise `TranslationError` naming the model (unavailable model id) immediately |
| HTTP `429` on the last attempt | Raise `QuotaExhaustedError` |
| HTTP `429`, `500`, `502`, `503` before the last attempt | Sleep, then retry |
| `URLError` or `TimeoutError` before the last attempt | Sleep, then retry |
| `URLError` or `TimeoutError` on the last attempt | Raise `TranslationError` naming the failure |
| Any other HTTP error | Raise `TranslationError` with the status code and the server's response body (truncated to 300 characters) |

The request timeout is **600 seconds**, the same as the OpenAI-compatible engine.

### Truncation

If the reply stops with `stop_reason` `max_tokens`, the engine raises the same
truncation error as the other transports — the reply was cut off because the output
budget was too small for the chunk.

### Cost estimate

`estimate_anthropic_cost` turns a page range into a rough token and USD figure
before a run starts: Latin text runs about 4 characters per token, Persian/Arabic
script about 2, one scanned page image about 1,600 input tokens, and output is
assumed to be about as long as the input. Prices are USD per million tokens from
Anthropic's published model prices (checked 2026-12-02); a model missing from the
price table is estimated at Sonnet rates and the dialog says so. See
[User Interface](User-Interface) for the confirmation dialog, which appears at
$1.00 or more.

---

## Quota handling

All three engines raise `QuotaExhaustedError` when the provider keeps returning `429` after
the final retry. That exception is handled specially by `BatchWorker`:

* the batch **pauses instead of failing**,
* every page translated so far is already saved,
* the status message tells the user that the translations are saved and that the
  **"ادامه" (resume)** button will continue from the same page.

This is the difference between losing an hour of work and losing nothing.

---

## The connection test

The Settings dialog has a **"🧪 تست اتصال"** button, backed by `ApiTestWorker`
(a `QThread`). It sends a small real request with the current provider, model, URL, and
key, and reports a clear success or failure message. For OpenAI-compatible servers the
probe goes one step further and also asks the model for a tiny **structured (JSON)**
reply — the format book translation actually depends on — and fails with a specific
message if the model cannot produce it; for local addresses it also appends the
context-window warning, since a one-word ping can succeed on a server whose context
is far too small for a book chunk. Because each provider keeps its own settings
(per-engine profiles), the model field always shows the current engine's own model —
there is nothing to pre-fill or clear by hand. The Anthropic probe is the plain
one-word test, like Gemini's — the structured-output check is specific to the
OpenAI-compatible path.

---

## Image support

All three engines accept an optional `image_png` argument:

* **Gemini** sends a `types.Part.from_bytes(data=..., mime_type="image/png")` followed
  by the prompt text.
* **OpenAI-compatible** sends a content array with a `text` part and an `image_url`
  part holding a `data:image/png;base64,...` URL.
* **Anthropic Claude** sends a content array with a `text` part and an `image` part
  holding a base64 `source` block (`media_type: image/png`).

The OpenAI form requires the server to accept the OpenAI vision content shape. A
local text-only model will reject it — which is one reason the scanned-page path
needs the Gemini or Anthropic provider. See
[Scanned Pages and Image Translation](Scanned-Pages-and-Image-Translation).

---

## Output quality

The engines return exactly what the configured provider and model produce, so translation quality, completeness and accuracy are properties of that provider and model - of their current load, and of the account's plan limits - not of the app. An overloaded, rate-limited or entry-level model can return weaker, incomplete or occasionally incorrect text, and when the selected Gemini model is unavailable the engine's fallback model may answer instead (see the retry sections above; the connection test reports which model actually responded). If output looks off, verify the provider and model first, or move to a stronger model, and review important translations before relying on them.

## Related pages

* [Translation Pipeline](Translation-Pipeline) — how a request is assembled.
* [Scanned Pages and Image Translation](Scanned-Pages-and-Image-Translation) — the
  image branch.
* [Security and Privacy](Security-and-Privacy) — what happens to the key.
* [Settings Reference](Settings-Reference) — provider, model, URL, and key fields.