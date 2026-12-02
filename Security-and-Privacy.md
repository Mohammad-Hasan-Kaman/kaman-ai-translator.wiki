# Security and Privacy

The threat model here is narrow and honest: **one API key, one local folder, one
outbound connection to a provider the user chose.** This page describes exactly what
the app does with each of them.

---

## The API key

### How it is stored

The key is **never written to disk in plain text.** It is encrypted with **Windows
DPAPI** — the Data Protection API that every modern Windows version exposes — and the
encrypted blob is what lands in `config.json`.

The implementation is direct `ctypes` calls into `crypt32.dll`, with no extra
dependency:

```python
class DATA_BLOB(ctypes.Structure):
    _fields_ = [
        ("cbData", wintypes.DWORD),
        ("pbData", ctypes.POINTER(ctypes.c_char)),
    ]

crypt32 = ctypes.WinDLL("crypt32", use_last_error=True)
func = crypt32.CryptUnprotectData if unprotect else crypt32.CryptProtectData
```

The entropy is a **fixed application-specific string**:

```python
_DPAPI_ENTROPY = b"kaman-ai-translator|dpapi|v3"
```

The encrypted value is stored with a prefix that identifies the format:

| Prefix | Meaning |
|---|---|
| `dpapi:` | Windows DPAPI ciphertext, base64-encoded. |
| `b64:` | The fallback format (see below). |
| *(none)* | The legacy plain-text format — automatically migrated on first load. |

Since v3.1.0 the config additionally keeps a **profile per provider**: the Gemini,
OpenAI-compatible and Anthropic keys are stored (and encrypted) separately, so no
engine's credential can overwrite another's. The Anthropic profile additionally
remembers whether the direct Anthropic endpoint or a custom gateway address is used.

The file itself is written **atomically** — serialized to `config.json.tmp` and then
moved over `config.json` with `os.replace` — so a crash or power loss mid-save can
never leave a half-written file behind. If a `config.json` is nevertheless found
corrupt on load, it is first renamed to `config.json.corrupt.bak` (the encrypted key
inside stays recoverable by hand) and the app continues with defaults instead of
discarding the file silently.

### What DPAPI buys you

The ciphertext is bound to the **Windows user account** and the **machine**. A
different Windows user on the same machine, or the same user on a different machine,
cannot decrypt it. The plaintext key exists only in the app's memory while the app is
running.

### The fallback — and it is not hidden

If DPAPI is unavailable — a non-Windows platform, an exotic environment, a locked
profile — `encrypt_secret` falls back to base64:

```python
except Exception as exc:
    # اگر DPAPI در دسترس نبود، به رمزنگاری ضعیف‌تر برمی‌گردیم —
    # ولی علت خطا را بی‌صدا دور نمی‌ریزیم: در encrypt_fallback.log ثبت می‌شود.
    _log_encrypt_fallback(exc)
return _PREFIX_B64 + base64.b64encode(plain.encode("utf-8")).decode("ascii")
```

This is worth being explicit about: **base64 is encoding, not encryption.** It provides
no confidentiality. The fallback exists so the app keeps working on a platform without
DPAPI, not to pretend the key is protected there.

The fallback is **never silent**. `_log_encrypt_fallback` writes
`encrypt_fallback.log` in the app's data folder, containing a timestamp and the error
message — and **never any part of the secret**. The log is a diagnostic record, not a
key dump.

There is a test for exactly this failure mode — a section of the suite is titled
"رفع بلعیدن بی‌صدا در encrypt_secret" (fixing the silent swallowing in
`encrypt_secret`) — asserting that the fallback is logged rather than hidden.

### Reading it back

`decrypt_secret` handles all three formats, and used directly it reports a failure
with a clear Persian message that names the likely cause:

> بازگردانی کلید API رمزنگاری‌شده شکست خورد (احتمالاً کلید روی حساب کاربری دیگری
> ذخیره شده است)

At startup, however, `load_config` deliberately reads keys through `_safe_decrypt`:
a key that cannot be decrypted — the classic case is a config folder copied from
another Windows account, whose DPAPI blobs are bound to the original user — is
treated as **empty**, and the app opens normally so the user can simply re-enter the
key. An earlier version raised the error during startup and the app died before any
window appeared; that crash was fixed in v3.1.0.

---

## The complete network surface

This is the entire list of network activity the application performs:

| Destination | When | What is sent |
|---|---|---|
| **The provider you configured** | On every translation, QC review, AI structure pass, and connection test | The chunk text, the system prompt, the structure template, and — for scanned pages — a PNG of the page. |

**There is nothing else.** Specifically, the app has:

* **No telemetry.** No usage counters, no crash reports, no analytics.
* **No update checker.** It does not phone home to check for a new version. The
  releases page is a link in the README, not a background request.
* **No third-party services.** No CDN, no font server, no crash-reporter SDK, no
  advertising identifier, no analytics tag.
* **No network access in the core beyond the provider call.** The core imports
  `urllib.request` and `urllib.error` for the OpenAI-compatible transport and the
  Anthropic Messages API, and the Gemini SDK for its transport. Nothing else opens
  a socket.

Because the HTML export inlines its own CSS and embeds its images as local files, the
exported book also makes **no** network requests when opened in a browser.

---

## Where the data lives

Everything is on the user's own machine, under one folder:

```
%APPDATA%\kaman-ai-translator\
├── config.json            # settings + the DPAPI-encrypted key
├── jobs\<hash>.json       # your translations and review marks
└── encrypt_fallback.log   # only if DPAPI was ever unavailable
```

The Settings dialog **shows this exact path** (copyable) and has an
**"📂 باز کردن پوشه"** button. Nothing about the location is hidden, and the user can
back it up, move it, or delete it at any time.

The job files are named by a **SHA-1 hash of the book's absolute path** (truncated to
16 hex characters) — the path itself is not exposed in the file name, though the
original path is stored inside the file so that the app can verify it is loading the
right state. Each job also records a **fingerprint** of the source file (size and
modification time): if the file at that path has been replaced — a new edition
downloaded over the old one — the old job is kept as a `.bak` and a fresh job starts,
rather than silently applying the previous file's translations to a different book.

---

## Secrets in the repository and releases

* The API key is entered once, in the settings dialog, and is masked in the UI
  (`QLineEdit.Password` mode, with an explicit "نمایش" toggle).
* The key never appears in the source code, in the repository, in the releases, or in
  the executable.
* The settings dialog shows the key masked by default.

The repository has a `.gitignore`, and the project's contribution guide states the
rule that the key must never be committed. The release checklist repeats it.

---

## What the app deliberately does not do

| Not implemented | Why it matters |
|---|---|
| No telemetry or analytics | The app has no reason to know who uses it. |
| No update checker | A background request to a third party on every launch would contradict the "nothing leaves this machine except the provider" property. |
| No crash reporting to a server | A crash report containing the user's book text would be a data leak. |
| No cloud state, no accounts, no sync | There is no server to trust, because there is no server. |
| No local OCR engine | The scanned-page path uses the provider's vision model, so no extra dependency can phone home. |

---

## Honest limitations

* **The base64 fallback is not encryption.** If you run the app on a platform without
  DPAPI, the key in `config.json` is only encoded. The fallback log tells you this
  happened. The project's roadmap tracks a keyring backend for Linux and macOS, which
  would close the gap properly.
* **The provider still sees your text.** That is the entire point of the application —
  the text is sent to the model you chose, in order to be translated. If the book is
  under an NDA, that is a decision to make deliberately.
* **Local models are the private option.** Pointing the OpenAI-compatible provider at
  Ollama on the same machine means the text never leaves the computer at all — the
  base URL default points at `http://localhost:11434/v1` for exactly that reason.
* **The job files are plaintext.** Your translations are stored as plain text JSON so
  that a human can read and recover them. They are protected by the operating system's
  file permissions, not by encryption.

---

## Related pages

* [Settings Reference](Settings-Reference) — where each field is stored.
* [Job Store and Resume](Job-Store-and-Resume) — the job files.
* [Engines and Providers](Engines-and-Providers) — the only outbound requests.