# Build and Release

How the Windows executable is produced, and what is attached to a release.

---

## Two ways to run the app

| | What you get | What you need |
|---|---|---|
| **Option A â€” the executable** | A single self-contained `.exe`, no Python required | Nothing. Download and run. |
| **Option B â€” from source** | The full repository, editable | Python 3.11+, `pip install -r requirements.txt` |

---

## The PyInstaller build

```bash
pip install pyinstaller
pyinstaller --noconfirm --clean --onefile --windowed ^
  --icon icon.ico ^
  --add-data "icon.png;." ^
  --collect-data google.genai ^
  --collect-all pydantic --collect-all pydantic_core ^
  --name kaman-ai-translator-3.3.0 ^
  translator_app_v3.py
```

The flags, and why each one is there:

| Flag | Reason |
|---|---|
| `--onefile` | A single executable rather than a folder of files. |
| `--windowed` | No console window on Windows. |
| `--icon icon.ico` | The multi-resolution `.ico` for the executable icon. |
| `--add-data "icon.png;."` | Bundles `icon.png` **inside** the executable. **Without this, the window and taskbar icon is missing in packaged builds** â€” the icon is loaded at runtime from the bundle. |
| `--collect-data google.genai` | Bundles the Gemini SDK's data files, including its protobuf and gRPC assets. Without it the packaged app fails to import the SDK. |
| `--collect-all pydantic --collect-all pydantic_core` | Bundles pydantic, which the Gemini SDK depends on. |
| `--name kaman-ai-translator-3.3.0` | The output file name, carrying the version. |
| `--clean` | No stale cache â€” a fresh build every time. |

**The `;` separator is Windows-specific.** On Linux and macOS use `:` instead â€”
`--add-data "icon.png:."`.

The entry point is `translator_app_v3.py`. `kaman_core.py` is imported by it and is
bundled automatically as a module.

---

## The icon assets

The repository tracks two icon files:

| File | Use |
|---|---|
| `icon.ico` | Multi-resolution Windows icon, used by `--icon` at build time. |
| `icon.png` | The PNG shown in the README and **loaded at runtime** by the app for the window and taskbar â€” which is why it must be inside the bundle. |

The `.gitignore` excludes build output, and the repository has no committed `dist/`
or `build/` directory.

---

## The releases

Seven releases are published on GitHub. Since v3.2.1 each release ships exactly one asset â€” the Inno Setup installer (`kaman-ai-translator-<version>-setup.exe`); the PyInstaller executable itself is no longer attached.

### v3.3.0

Published **2026-12-02**. Tag `v3.3.0`, pointing at commit `3fce826`.

Anthropic Claude joins as a third translation engine (native Messages API, no extra
dependency), with a configurable Base URL â€” the direct Anthropic endpoint or a
custom Anthropic-compatible gateway â€” and a rough token/USD cost estimate with a
confirmation prompt at $1.00 or more before a long Anthropic run starts. Single
asset: `kaman-ai-translator-3.3.0-setup.exe` (130,590,518 bytes).

### v3.2.3

Published **2026-11-12**. Tag `v3.2.3`, pointing at commit `4025e3d`.

OpenAI-compatible model discovery is capability-aware: when a server's catalog carries capability metadata, the first explicitly chat-capable model is selected instead of the first advertised model (which could be an embedding, speech or image model on a multi-purpose gateway), and a catalog with no identifiable chat model stops with a clear message asking for the exact model ID. Catalogs with no capability metadata at all - the norm for local servers such as Ollama and LM Studio - keep the previous first-model behavior. The discovery change arrived through issue #1 and PR #2. Single asset: `kaman-ai-translator-3.2.3-setup.exe` (130,579,289 bytes).

### v3.2.2

Published **2026-11-11**. Tag `v3.2.2`, pointing at commit `de0f6d5`.

The status bar now appears only while the app is working (or briefly, for feedback such as "Copied") and hides itself a few seconds after the app goes idle; a paused batch keeps it visible, because its resume and cancel buttons live in that bar. Single asset: `kaman-ai-translator-3.2.2-setup.exe` (130,579,022 bytes).

### v3.2.1

Published **2026-11-11**. Tag `v3.2.1`, pointing at commit `0e866b3`.

UI language switching completed in both directions (every engine error message follows the selected UI language), a light-theme readability pass, visible Copy feedback, and the HTML export became a single self-contained file with the page images embedded. This was the first release to ship the installer as its only asset: `kaman-ai-translator-3.2.1-setup.exe` (130,577,308 bytes).

### v3.2.0

Published **2026-11-10**. Tag `v3.2.0`, pointing at commit `c0c5822`.

A presentation-only redesign of the interface (layout, themes, dialogs); the translation core was unchanged apart from the version string.

### v3.1.0

Published **2026-11-01**. Tag `v3.1.0`, pointing at commit `015167b`.

The user-feedback release: Arabic joins English and Persian (all six directions),
the interface becomes bilingual (Persian/English with automatic RTL/LTR), each
engine gets its own remembered settings profile, truncated replies are detected and
explained, the connection test verifies structured output, and a series of
robustness bugs found by a deep code review are fixed (startup crash on an
undecryptable key, batch crash on non-string JSON fields, cross-book template leak,
job fingerprinting, atomic config writes). The full list is in the release notes and
in `CHANGELOG.md`. The test suite grows to **329 checks** (sections Y and Z).

### v3.0.0 â€” "Complete Rewrite & Major Update"

Published **2026-10-10**. Tag `v3.0.0`, commit `b57a6c2`.

| Asset | Size | Downloads |
|---|---|---|
| `kaman-ai-translator-3.0.0.exe` | 80,096,995 bytes (~76 MB) | 128 |
| `kaman-ai-translator-3.0.0-source.zip` | 892,226 bytes (~871 KB) | 24 |

The **source zip** is attached alongside the executable â€” so the complete source of
the exact release can be obtained without cloning, and the release is auditable
without a network fetch of the repository history.

The executable is roughly **90Ã— larger than the source zip** â€” that ratio is the
PyInstaller one-file bundle, which includes the Python runtime, PyQt6, and the whole
Gemini SDK.

### v2.0.0 â€” "AI PDF & EPUB Translator"

Published **2026-07-04**. Tag `v2.0.0`, commit `38e65a3`.

| Asset | Size | Downloads |
|---|---|---|
| `translator_app_v2.exe` | 393,607,114 bytes (~375 MB) | 112 |

This is the previous generation of the app, from before the v3 rewrite. It is roughly
**five times larger** than the v3 executable â€” the v3 rewrite removed the bundled
models and slimmed the packaging considerably.

**All seven releases are stable, non-prerelease, non-draft.** The tag and the release
share the same version string, so a clone at a tag is exactly the code that was
shipped.

---

## The version string

The application version is **`3.3.0`**, and it appears in three places that are kept
in sync:

* the `--name` of the PyInstaller build,
* the name of the released installer `.exe`,
* the release tag and the `v3.3.0` title.

The `README.md` badge and the README install instructions both point at
`../../releases/latest`, so the "latest release" link always resolves to the newest
published release rather than to a hard-coded version.

---

## The release checklist

The contribution guide (`CONTRIBUTING.md`) defines what a release has to satisfy
before it is cut:

* **The offline test suite passes** â€” `python tests/test_v3.py` ending in
  `ALL V3 TESTS PASSED`.
* **No secret is embedded** â€” the API key never appears in the source, the release
  assets, or the executable. The key is entered in the app and stored encrypted.
* **The version string is consistent** across the build name, the asset name, the
  tag, and the README.
* **The README's documented commands work** â€” the PyInstaller flags are verified
  against a real build, not written from memory.

The last point is not theoretical: a commit in the history
(`3466b04 docs: fix executable build command`) fixes the build command in the README
after the PyInstaller flags were **verified with the bundled icon**.

---

## Related pages

* [Development](Development) â€” running the tests before you commit.
* [Architecture](Architecture) â€” what gets bundled, and why the core is separate.