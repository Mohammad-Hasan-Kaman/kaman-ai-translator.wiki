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
| **Engine** | `provider` | `"gemini"` | `gemini` \| `openai` | Which transport `make_engine` builds. |
| **Base URL** | `base_url` | `"http://localhost:11434/v1"` | string | The OpenAI-compatible endpoint. **Ignored for Gemini.** The placeholder in the UI is the same value. |
| **Model** | `model` | `"gemini-2.5-flash"` | string | The model id sent to the provider. |
| **Direction** | `direction` | `"en2fa"` | `en2fa` \| `fa2en` | The translation direction. Set by the language bar, **remembered across sessions and books**. |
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

---

## Validation

`validate_config(cfg)` returns a Persian error message, or `None` when the
configuration is usable. The rules differ by provider:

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

The Gemini path additionally checks the key at engine-construction time
(`make_engine` raises `TranslationError` if the key is blank), so a missing key is
caught both before a run and before the first request.

---

## The settings dialog, field by field

| UI element | Bound to | Notes |
|---|---|---|
| **موتور ترجمه** (combo) | `provider` | Two items: "Google Gemini" and "سرور سازگار با OpenAI (لوکال/ابری)". Switching to Gemini **fills the model field with `gemini-2.5-flash`**; switching away **clears it**. |
| **آدرس سرور (Base URL)** | `base_url` | Placeholder `http://localhost:11434/v1`. Only meaningful for the OpenAI-compatible provider. |
| **API Key** | `api_key` | `QLineEdit.Password` echo mode by default, with a **نمایش** (show) checkbox that switches to normal echo mode. |
| **مدل** | `model` | Free text — the model id differs per provider. |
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
template. See [Book Structure Templates](Book-Structure-Templates).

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
| **On save** | `save_config(cfg)` writes the file with the key **re-encrypted**. The plain-text key is never written to disk. |
| **While a batch is paused** | The settings dialog stays editable. On save, the running worker receives the new config via `update_settings()`, sets `_cfg_dirty`, and **rebuilds the engine at the next page boundary** — so a new key, model, or endpoint applies from the very next page, without restarting the run. |
| **On provider change** | The model field is pre-filled or cleared, so the user does not have to remember a model id for the new provider. |

### The key migration

`load_config` contains a migration path:

```python
if raw_key and not is_encrypted(raw_key):
    cfg["api_key"] = raw_key
    save_config(cfg)     # re-saves with the key encrypted
else:
    cfg["api_key"] = decrypt_secret(raw_key)
```

If the stored key is in the **old plain-text format**, the app encrypts it and saves
the file again immediately. The user never has to re-enter the key after upgrading,
and the plain-text key is gone from disk after the first launch of the new version.

---

## Related pages

* [Security and Privacy](Security-and-Privacy) — how the key is protected.
* [Engines and Providers](Engines-and-Providers) — what each provider field does.
* [Translation Pipeline](Translation-Pipeline) — chunk size and context tail in action.
