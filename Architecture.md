# Architecture

Kaman AI Translator is split into **two files with a hard rule between them**: the core
contains no Qt at all, and the UI contains no translation logic.

| Layer | File | Responsibility |
|---|---|---|
| **Core** | `kaman_core.py` (~2,600 lines) | Configuration, key encryption, prompt construction, chunking, context rolling, structure analysis, engine transports, the job store, and the exporters. Imports only the standard library, `pymupdf`, and (lazily) the Google GenAI SDK. |
| **UI** | `translator_app_v3.py` (~2,600 lines) | PyQt6 windows, the `QThread` workers that drive the core, signal wiring, and the bilingual (RTL/LTR) styling. |

That separation is the reason the whole pipeline is testable: the test suite imports
`kaman_core` and drives it with fake engines, and even instantiates the real PyQt6
windows with `QT_QPA_PLATFORM=offscreen`, without ever touching a network.

---

## The module map of `kaman_core.py`

| Group | Symbols | Purpose |
|---|---|---|
| Errors | `TranslationError`, `QuotaExhaustedError`, `CancelledError` | Three failure shapes the UI distinguishes: a normal error, a retry-later quota stop, and a user-initiated abort. |
| Configuration | `CONFIG_DEFAULTS`, `config_dir`, `config_file_path`, `jobs_dir`, `load_config`, `save_config`, `validate_config`, `switch_provider` | Reads and writes `%APPDATA%\kaman-ai-translator\config.json`, ignoring unknown keys on load. `switch_provider` swaps the active fields with a provider's stored profile (per-engine memory). |
| Key protection | `_win_crypt`, `encrypt_secret`, `decrypt_secret`, `_safe_decrypt`, `is_encrypted`, `_log_encrypt_fallback` | Windows DPAPI encryption with an explicit, logged fallback. See [Security and Privacy](Security-and-Privacy). |
| Language | `MESSAGES`, `set_language`, `get_language`, `msg` | Core messages (validation, engine and parse errors) in Persian and English, following the UI language. |
| Prompts | `DIRECTIONS`, `build_prompt`, `build_image_prompt`, `build_qc_prompt` | The six translation directions among English, Persian and Arabic, the image prompt, and the quality-control prompt. |
| Chunking | `split_into_chunks`, `_split_long_unit`, `_pack_units`, `rolling_context` | Breaks a page into budget-sized units and carries context forward. See [Translation Pipeline](Translation-Pipeline). |
| Response handling | `parse_json_response`, `extract_body_text`, `response_to_output`, `assemble_output`, `response_text`, `finish_reason_name` | Turns whatever the model returned into clean translated text. |
| Structure | `analyze_structure`, `structure_prompt_block`, `ai_structure_pass` | Per-book heading and label detection. See [Book Structure Templates](Book-Structure-Templates). |
| Assets | `ensure_indicator_assets` | Generates the transparent PNG check, radio, and spinner-arrow images with Pillow. |
| Engines | `BaseEngine`, `GeminiEngine`, `OpenAICompatEngine`, `AnthropicEngine`, `make_engine`, `estimate_anthropic_cost`, `estimate_anthropic_cost_for_pages` | The three transports, the factory, and the Claude cost estimator. See [Engines and Providers](Engines-and-Providers). |
| Page text | `_page_text_flags`, `detect_repeated_lines`, `clean_page_text`, `extract_page_text` | The read path: extract, de-hyphenate, strip running headers. |
| Pipeline | `translate_page`, `review_translation` | The shared per-page routine used by both the single-page button and the batch worker. |
| State | `JobStore` | The per-book JSON state file. See [Job Store and Resume](Job-Store-and-Resume). |
| Output | `export_page_text`, `export_markdown`, `export_html` | The three export formats. See [Exports and Output](Exports-and-Output). |

---

## The UI layer of `translator_app_v3.py`

| Class | Role |
|---|---|
| `ModernTranslatorApp` | The main window — file handling, page navigation, the side-by-side source/translation panels, the toolbar, and the status area. |
| `BatchDialog` | The whole-book dialog: page range, structure toggle, QC toggle, request delay, the continue-or-restart choice, and the Claude cost confirmation for Anthropic runs. |
| `SettingsDialog` | Engine (including the Anthropic server choice), endpoint, key, model, theme, the three structure switches, the per-book template editor, and the connection test. |
| `BatchWorker` | The `QThread` that runs a whole-book batch. |
| `SinglePageWorker` | The `QThread` that runs one page. |
| `AiStructureWorker` | The optional one-request AI structure pass. |
| `ApiTestWorker` | The "test connection" probe. |
| `fa_number`, `num`, `S`, `set_ui_lang`, `align_spin_value_right`, `section_label` | Small helpers for Persian digits, language-aware numbers and UI strings, spinbox alignment, and section headers. |

---

## The lifecycle of one page

Both the single-page button and the batch worker end up in the same function,
`translate_page`, which is why "translate this page" and "translate the whole book"
produce identical output for the same page.

1. **Extract.** `extract_page_text` pulls the text with MuPDF's `TEXT_DEHYPHENATE` flag
   and strips detected running headers.
2. **Empty? Render instead — or skip.** If the extracted text is empty *and the page
   carries an image*, the page is treated as a scan: it is rendered at 2× and sent to
   the model as an image. A page with neither text nor an image is genuinely blank
   (a chapter separator, say) and is skipped without any request. See
   [Scanned Pages and Image Translation](Scanned-Pages-and-Image-Translation).
3. **Chunk.** `split_into_chunks` splits the text into units under the configured
   character budget (default 6,000).
4. **Build the prompt.** `build_prompt` attaches the direction's system instruction,
   the book's structure block when one exists, the chunk text, and the rolling context
   tail.
5. **Call the engine.** `engine.generate(prompt, system=system)` — the transport is
   chosen by `make_engine` from the saved configuration.
6. **Clean the response.** `response_to_output` accepts the model's JSON, repairs
   broken JSON, or accepts plain text, and never surfaces raw JSON to the user.
7. **Optionally review.** When the QC loop is on, `review_translation` sends the source
   and the translation back for a fidelity check and may return a corrected version.
8. **Persist.** The result is written into the `JobStore` and the file is saved
   immediately, so an interrupted run loses at most the page in flight.

---

## Why the core is Qt-free

`kaman_core.py` imports `os`, `sys`, `json`, `re`, `time`, `base64`, `hashlib`,
`threading`, `html` (as `html_mod`), `urllib.request`, `urllib.error`,
`urllib.parse` and `collections.Counter` — and
that is the complete list besides `pymupdf`. There is no `PyQt6` import anywhere in
it.

The practical consequences:

* The entire translation pipeline can be exercised in a plain Python process, with no
  display, no event loop, and no widget.
* The test suite can substitute a `StubEngine` for the real transports and still
  exercise prompt construction, chunking, structure merging, the job store, the
  exporters, and the encrypted-config round trip.
* The core is portable to Linux and macOS in principle — the only platform-specific
  piece is the DPAPI key encryption, which the project tracks as a roadmap item.

---

## Threading model

| Worker | Thread | Signals |
|---|---|---|
| `BatchWorker` | `QThread` | `page_status`, `page_progress`, `page_done`, `page_started`, `paused`, `resumed`, `quota_paused`, `finished_batch`, `failed` |
| `SinglePageWorker` | `QThread` | `status`, `progress`, `partial`, `result_ready`, `failed` |
| `AiStructureWorker` | `QThread` | `done(job, merged)`, `failed` — the result is delivered with the job it belongs to, so it can never be saved into another book's store. |
| `ApiTestWorker` | `QThread` | `done` |

The rule the project observes is simple and stated in `CONTRIBUTING.md`: **background
work lives in a `QThread` subclass emitting signals; a worker never touches a widget.**
Widgets are updated only in the signal handlers, and each worker is deleted with
`deleteLater()` when it finishes.

Inside `BatchWorker` the pause mechanism is a `threading.Event` that the worker polls
every 100 ms between chunks, so a pause takes effect within a fraction of a second and
a cancel unwinds promptly. Settings changed while paused are applied by rebuilding the
engine at the next page boundary.

---

## Related pages

* [Translation Pipeline](Translation-Pipeline) — chunking, context, and prompts in depth.
* [Engines and Providers](Engines-and-Providers) — the transport layer.
* [Job Store and Resume](Job-Store-and-Resume) — state and crash recovery.
* [Testing](Testing) — how this design is verified.