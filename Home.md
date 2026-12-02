# Kaman AI Translator — Wiki

> **A Persian-first desktop studio that turns PDF and EPUB books into academic
> translations between English, Persian and Arabic — one page or an entire book,
> with a quality pipeline built for long documents.**
> Windows desktop app · PyQt6 · MIT licensed · current release **v3.3.0**

---

## What this is, and who it is for

Kaman AI Translator is a **Windows desktop application for translating whole books** with
a large language model. You open a PDF or EPUB, and the app translates it page by page
into academic Persian, English or Arabic, handling the parts of the job that a chat window
cannot: chunking long text without losing sentences, keeping terminology consistent
across hundreds of pages, stripping running headers and page numbers before the model
sees them, and saving every finished page so a crash or a quota stop never costs you
the work.

It serves two audiences at once:

* **The translator** — a bilingual (Persian/English) interface where a person can translate a
  300-page book in the background, watch the page being translated live, pause, resume,
  cancel, correct a page by hand, and mark it reviewed.
* **The developer** — a deliberately Qt-free core (`kaman_core.py`) that holds every
  hard part of the pipeline, so the whole thing can be tested headlessly with fake
  engines and no API key.

The part worth understanding before reading further: **the "AI" is not a hosted service
inside the app.** It is a thin, replaceable engine layer — the official Google Gemini
SDK, any OpenAI-compatible endpoint (Ollama, LM Studio, llama.cpp, or a cloud
aggregator), or Anthropic's native Messages API (Claude). The translation *strategy* — chunking, context rolling, structure
templates, quality control — is local, deterministic code that you can read in about
2,600 lines.

---

## Quick navigation

| Page | What you will find there |
|---|---|
| [Architecture](Architecture) | The two-layer split (Qt-free core + PyQt6 UI), the single-page translation lifecycle, and why the core imports no Qt. |
| [Translation Pipeline](Translation-Pipeline) | Paragraph- and sentence-aware chunking, the rolling context tail, the JSON contract with the model, and the completeness-enforcing prompts. |
| [Book Structure Templates](Book-Structure-Templates) | How the app detects each book's headings and recurring labels locally, merges an optional AI pass, and injects them into every prompt. |
| [Engines and Providers](Engines-and-Providers) | Gemini and OpenAI-compatible transports, retry and backoff, quota handling, and the structured-output fallbacks. |
| [Scanned Pages and Image Translation](Scanned-Pages-and-Image-Translation) | What happens when a page has no text layer — the 2× render, the vision prompt, and the limits of that path. |
| [Job Store and Resume](Job-Store-and-Resume) | The per-book JSON state file, the atomic write, the "continue or restart" decision, and the reviewed-page marks. |
| [Exports and Output](Exports-and-Output) | The three export formats — single page as TXT, the whole book as Markdown, and a print-ready HTML edition with page images whose direction follows the target language. |
| [User Interface](User-Interface) | Every screen, button, and interaction, including the live page-following behaviour and the RTL conventions. |
| [Settings Reference](Settings-Reference) | Every configuration field, its default, where it is stored, and what changing it actually does. |
| [Security and Privacy](Security-and-Privacy) | How the API key is protected with Windows DPAPI, what the fallback means, and the app's complete network surface. |
| [Testing](Testing) | The offline test suite — 422 checks, no network, no API key — and what each group of them covers. |
| [Build and Release](Build-and-Release) | The PyInstaller command, the icon packaging detail that breaks builds, and what ships in each release. |
| [Development](Development) | Repository layout, coding conventions, the RTL rules, and how to contribute a change. |

---

## The feature set, and where each piece lives

| Capability | Implementation | What it actually does |
|---|---|---|
| **Six directions, three languages** | `DIRECTIONS` in `kaman_core.py` | One full system prompt per direction — English, Persian and Arabic in any pairing — with native output labels and the text direction of both source and target switched to match. |
| **Per-engine settings memory** | `switch_provider`, `profiles` in the config | Each engine keeps its own base URL, API key and model; switching engines restores that engine's values instead of leaking the other engine's into the fields. |
| **Anthropic Claude engine** | `AnthropicEngine`, `make_engine` in `kaman_core.py` | A third transport over Anthropic's native Messages API (`/v1/messages`), with no extra dependency: an Anthropic API key plus a Claude model id (default `claude-sonnet-5-5`), its own per-engine memory, and a configurable Base URL — the direct Anthropic endpoint, or a custom Anthropic-compatible gateway. |
| **Claude cost estimate** | `estimate_anthropic_cost`, `estimate_anthropic_cost_for_pages` in `kaman_core.py` | Before a long translation starts with the Anthropic engine, the app shows a rough token and USD estimate; at $1.00 or more it asks for confirmation first. Small translations start without the prompt. |
| **Bilingual interface** | `STRINGS`, `set_ui_lang` in `translator_app_v3.py` | The whole UI in Persian (RTL) or English (LTR), switchable in Settings; core error messages follow the same choice. |
| **Whole-book automation** | `BatchWorker` in `translator_app_v3.py` | A `QThread` translates a page range in the background, saving each page the moment it finishes. |
| **Resume vs. restart** | `JobStore.missing_pages`, `BatchDialog` | When saved pages exist, the dialog asks whether to continue from the first unfinished page or clear the store and start over. |
| **Pause / resume / cancel** | `BatchWorker.pause/resume/cancel` | Pause blocks between chunks; cancel raises `CancelledError` and unwinds cleanly. Settings stay editable while paused, and the new key or model applies from the next page. |
| **Smart chunking** | `split_into_chunks` | Splits on paragraph boundaries, then sentence boundaries, then words — never mid-sentence — and repacks units under a character budget. |
| **Rolling context** | `rolling_context` | Each chunk carries the tail of the previous translation (default 700 characters) so terminology and prose flow stay consistent. |
| **Book structure template** | `analyze_structure`, `structure_prompt_block` | Detects headings and recurring labels **per book, locally and for free**, and injects them into every prompt so a label is always translated the same way. |
| **Running-header removal** | `detect_repeated_lines`, `clean_page_text` | Lines that repeat on at least a quarter of sampled pages near the top or bottom edge are dropped before the model sees them. |
| **Hyphen rejoining** | `_page_text_flags` | MuPDF's `TEXT_DEHYPHENATE` flag repairs words broken across a line end. |
| **Image-based translation** | `translate_page` | A page with no text layer is rendered at 2× and sent to the model as an image, with a prompt that asks it to read and translate. |
| **Quality-control loop** | `review_translation` | An optional second pass compares the translation to its source and can return a corrected version. |
| **JSON safety** | `parse_json_response`, `response_to_output` | Raw model replies are unwrapped, repaired, or accepted as plain text — the user never sees JSON in the output box. |
| **Encrypted key storage** | `encrypt_secret` / `decrypt_secret` | The API key is encrypted with Windows DPAPI, tied to the Windows account, and never written in plain text. |
| **Per-page review marks** | `JobStore.set_reviewed` | A "✓ بازبینی شد" checkbox records human approval per page, and the counts are shown in the status bar. |
| **Three export formats** | `export_page_text`, `export_markdown`, `export_html` | One page as TXT, the whole book as Markdown, or a complete HTML edition with a page image per section — its direction follows the target language. |

---

## The numbers, and where they come from

| Fact | Value | Source |
|---|---|---|
| Current version | `3.3.0` | `APP_VERSION` in `kaman_core.py` |
| Core library | ~2,600 lines, Qt-free | `kaman_core.py` |
| UI application | ~2,600 lines | `translator_app_v3.py` |
| Test suite | 422 checks across three suites, fully offline | `tests/` |
| Runtime dependencies | 5 | `requirements.txt` |
| Repository history | 52 commits, oldest `b1c004a` (2026-10-10) | `git log` |
| Repository created | 2026-07-04, for the v2.0.0 release | GitHub API |
| Releases | `v3.3.0` (Windows installer), `v3.2.3`, `v3.2.2`, `v3.2.1`, `v3.1.0`, `v3.0.0`, `v2.0.0` | GitHub Releases |
| License | MIT | `LICENSE` |

---

## Where the code lives

```
kaman-ai-translator/
├── translator_app_v3.py   # PyQt6 UI and QThread workers — the entry point
├── kaman_core.py          # Qt-free core: config, DPAPI, prompts, chunking,
│                           #   structure analysis, engines, job store, exporters
├── tests/test_v3.py       # 380-check offline test suite
├── tests/test_reported_issues_310.py  # 24 reported-issue regression checks
├── tests/test_model_discovery.py  # 18 model-discovery checks
├── icon.png / icon.ico    # application icons
├── kaman-ai-translator.iss  # Inno Setup 6 installer script
├── requirements.txt
├── CONTRIBUTING.md
├── README.md
└── LICENSE
```

---

## Getting started

* **As an end user** — download the Windows executable from the
  [latest release](https://github.com/Mohammad-Hasan-Kaman/kaman-ai-translator/releases/latest).
  No Python needed.
* **As a developer** — clone, `pip install -r requirements.txt`, then
  `python translator_app_v3.py`. See [Development](Development).

---

*Wiki pages describe the code as it stands in `main`. Every claim here was checked
against the source — see [Testing](Testing) and [Development](Development).*