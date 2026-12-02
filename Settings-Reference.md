# Settings Reference

Every setting in the app, its default, where it is stored, and what changing it
actually does.

---

## Where the configuration lives

```
%APPDATA%\kaman-ai-translator\config.json
```

The path comes from `config_dir()`, which uses the `APPDATA` environment variable and
falls back to the directory of `kaman_core.py` if `APPDATA` is not set or the folder
cannot be created.

The file is written with `indent=2` and `ensure_ascii=False`, so it is human-readable
and greppable — you can open it in a text editor and see exactly what is stored.

**Unknown keys are ignored on load.** `load_config` copies only the keys that exist in
`CONFIG_DEFAULTS`, so a config file written by a newer version never breaks an older
one, and a hand-added key is simply dropped.

---

## The full field list

| Setting | Config key | Default | Type | What it does |
|---|---|---|---|---|
| **API key** | `api_key` | `""` | string | The provider credential. **Stored encrypted** — see [Security and Privacy](Security-and-Privacy). |
| **Engine** | `provider` | `"gemini"` | `gemini` \| `openai` \| `anthropic` | Which transport `make_engine` builds. |
| **Base URL** | `base_url` | `"http://localhost:11434/v1"` | string | The endpoint for the active provider: the OpenAI-compatible server address, or the Anthropic server address (the direct Anthropic endpoint in Default mode, a custom gateway address in Custom mode). **Ignored for Gemini.** The placeholder in the UI follows the provider. |
| **Anthropic server** | `anthropic_base_mode` | `"default"` | `default` \| `custom` | Which Anthropic endpoint to use: the direct Anthropic endpoint, or a custom Anthropic-compatible gateway address. The address field is editable only in Custom mode. |
| **Model** | `model` | `"gemini-2.5-flash"` | string | The model id sent to the provider. |
| **Direction** | `direction` | `"en2fa"` | `en2fa` \| `fa2en` \| `en2ar` \| `ar2en` \| `fa2ar` \| `ar2fa` | The translation direction. Set by the language bar, **remembered across sessions and books**. |
| **App language** | `ui_lang` | `"fa"` | `fa` \| `en` | The interface language (Persian / English). The layout direction follows it; core error messages use the same language. Applies fully after a restart. |
| **Theme** | `theme` | `"system"` | `system` \| `dark` \| `light` | The application theme. |
| **Temperature** | `temperature` | `0.1` | float | Sampling temperature sent to the provider. Low by design — a translation should be reproducible, not creative. |
| **Chunk size** | `chunk_max_chars` | `6000` | int | The character budget per request. Larger chunks cost more per request but need fewer requests; smaller chunks risk losing context. |
| **Context tail** | `context_tail_chars` | `700` | int | How many characters of the previous translation are carried into the next prompt. **0 disables the rolling context entirely.** |
| **Request delay** | `request_delay_sec` | `0` | int | Seconds between requests (0–30 in the UI). For rate-limited providers. |
| **Auto-analyze structure** | `structure_auto` | `True` | bool | Local structure detection when a file is opened. **Free.** |
| **AI deep structure pass** | `structure_ai` | `False` | bool | One extra API request per book. |
| **Show template editor** | `structure_editor` | `True` | bool | Shows the per-book headings/labels editor. |

The defaults live in one dict, `CONFIG_DEFAULTS`, at the top of `kaman_core.py`. That
dict is also the **allow-list** for what is read from disk.

**Per-engine profiles.** The API key, base URL and model are additionally kept in a
`profiles` object in the same file — one entry per provider (`gemini`, `openai`, `anthropic`). The Anthropic entry additionally stores `base_mode` — whether the direct endpoint or a custom address is used.
The flat fields above always hold the *active* provider's values; switching providers
swaps the flat fields with that provider's stored profile, so each engine's values
survive a switch away and back. A config written by an older version (flat fields
only) is migrated into the active provider's profile on first load.

---

## Validation

`validate_config(cfg)` returns an error message, or `None` when the
configuration is usable. The message is produced in the app's current UI language
(Persian by default; the Persian texts are shown below). The rules differ by provider:

**For `provider == "openai"`:**

| Condition | Message |
|---|---|
| `base_url` is empty | آدرس سرور (Base URL) خالی است. |
| `model` is empty | نام مدل را وارد کنید (مثلاً llama3.2 یا qwen2.5:14b). |

Note that **no key is required** — a local server usually needs none.

**For `provider == "gemini"`:**

| Condition | Message |
|---|---|
| `api_key` is empty | API key گوگل تنظیم نشده است. از دکمهٔ «تنظیمات» آن را وارد کنید. |

**For `provider == "anthropic"`:**

| Condition | Message |
|---|---|
| `api_key` is empty | API key آنتروپیک تنظیم نشده است. از دکمهٔ «تنظیمات» آن را وارد کنید. |
| Custom mode and `base_url` is empty | آدرس سرور Anthropic (Base URL) خالی است. |
| Custom mode and `base_url` is not a full http/https address | آدرس سرور Anthropic معتبر نیست. یک آدرس http یا https کامل وارد کنید. |

In Default mode there is no address to validate — the direct Anthropic endpoint is
used whatever the stored address says.

The Gemini and Anthropic paths additionally check the key at engine-construction time
(`make_engine` raises `TranslationError` if the key is blank), so a missing key is
caught both before a run and before the first request.

---

## The settings dialog, field by field

The dialog itself is **height-capped to the screen's available space and its body
scrolls**, with the status line and the Test / Save / Cancel buttons pinned below the
scroll area — on short screens the buttons can no longer slide under the Windows
taskbar (a bug reported by a user and fixed in v3.1.0).

| UI element | Bound to | Notes |
|---|---|---|
| **موتور ترجمه** (combo) | `provider` | Three items: "Google Gemini", "سرور سازگار با OpenAI (لوکال/ابری)", and "Anthropic Claude". Switching providers **restores that provider's own stored base URL, API key and model** (per-engine profiles); nothing is cleared or carried over from the other engine. |
| **زبان برنامه** (combo) | `ui_lang` | "فارسی" / "English". A hint under it notes the change applies fully after a restart. |
| **آدرس سرور (Base URL)** | `base_url` | Placeholder `http://localhost:11434/v1` for the OpenAI-compatible provider, `https://api.anthropic.com` for Anthropic in Custom mode. For the OpenAI-compatible provider the dialog also shows a local-server hint (recommended models and the Ollama context-window warning). For Anthropic the row is preceded by a **سرور Anthropic** dropdown — "Anthropic (پیش‌فرض)" locks the field to the direct endpoint, "آدرس دلخواه" unlocks it — and a hint that Claude is a paid API with a cost estimate before long runs. |
| **API Key** | `api_key` | `QLineEdit.Password` echo mode by default, with a **نمایش** (show) checkbox that switches to normal echo mode. The placeholder follows the provider ("Anthropic API key (sk-ant-...)" for Claude). |
| **مدل** | `model` | Free text — the model id differs per provider (placeholder `claude-sonnet-5-5` for Anthropic). |
| **تم برنامه** (combo) | `theme` | "سیستم (خودکار)" / "دارک" / "لایت". |
| **تحلیل خودکار ساختار هنگام باز شدن فایل** | `structure_auto` | Checkbox. |
| **تشخیص عمیق ساختار با هوش مصنوعی** | `structure_ai` | Checkbox — the label states the cost: "۱ درخواست API برای هر فایل". |
| **نمایش ویرایشگر تمپلیت** | `structure_editor` | Checkbox. |
| **🧪 تست اتصال** | — | Runs a real request through `ApiTestWorker` and reports the result. |
| **📂 باز کردن پوشه** | — | Opens `%APPDATA%\kaman-ai-translator\` in Explorer. |

---

## The template editor

When `structure_editor` is on, two text areas appear — one for **headings** and one for
**recurring labels**, one item per line. They are **per open book**, stored in that
book's job store under `structure`, and merged with the automatically detected
template. Clearing **both** areas and saving removes the book's stored template.
See [Book Structure Templates](Book-Structure-Templates).

---

## The data folder

The dialog shows the exact folder path in a selectable monospace label, above the
button that opens it. The folder contains:

```
%APPDATA%\kaman-ai-translator\
├── config.json              # these settings, with the key encrypted
├── jobs\<hash>.json         # translations + review marks, one file per book
└── encrypt_fallback.log     # only if DPAPI was unavailable
```

---

## How the settings are applied

| Moment | Behaviour |
|---|---|
| **On startup** | `load_config()` reads the file, applies the allow-list, and **decrypts** the key into memory. |
| **On save** | `save_config(cfg)` writes the file **atomically** (write to a temp file, then replace) with the keys **re-encrypted** — each profile's key separately. The plain-text key is never written to disk. |
| **While a batch is paused** | The settings dialog stays editable. On save, the running worker receives the new config via `update_settings()`, sets `_cfg_dirty`, and **rebuilds the engine at the next page boundary** — so a new key, model, or endpoint applies from the very next page, without restarting the run. |
| **On provider change** | The current field values are first stored into the old provider's profile, then the new provider's stored base URL, API key and model are loaded into the fields (`switch_provider`) — switching back restores exactly what that engine had. |

### The key migration

`load_config` contains two migration paths:

* A stored key in the **old plain-text format** is encrypted and the file is saved
  again immediately. The user never has to re-enter the key after upgrading, and the
  plain-text key is gone from disk after the first launch of the new version.
* A config with only the legacy **flat fields** is folded into the active provider's
  entry in `profiles`, so the per-engine memory starts from the values the user
  already had.

Keys are read back through `_safe_decrypt`: if a stored key cannot be decrypted at
all (for example the config folder was copied from another Windows account), the app
treats it as empty and starts normally instead of crashing at launch — the user
simply re-enters the key.

---

## Related pages

* [Security and Privacy](Security-and-Privacy) — how the key is protected.
* [Engines and Providers](Engines-and-Providers) — what each provider field does.
* [Translation Pipeline](Translation-Pipeline) — chunk size and context tail in action.