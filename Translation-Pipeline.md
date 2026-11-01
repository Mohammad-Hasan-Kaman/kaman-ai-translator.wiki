# Translation Pipeline

This page covers the part of the app that decides *what* gets sent to the model and
*what* comes back: prompt construction, chunking, context rolling, and response
cleaning.

---

## The directions

`DIRECTIONS` in `kaman_core.py` holds one entry per direction, each with a `label`, a
`source` name, a `target` name, an `rtl` flag for the target, a `source_rtl` flag, a
`system` prompt, and a set of output `labels`. Since v3.1.0 there are **six**
directions — English, Persian and Arabic in every pairing:

| Key | Direction | Target RTL | Output labels |
|---|---|---|---|
| `en2fa` | English → Persian | Yes | ✍️ نویسنده/نویسندگان · 🔖 عنوان · 🔍 عنوان فرعی · 🏢 ناشر |
| `fa2en` | Persian → English | No | ✍️ Author(s) · 🔖 Title · 🔍 Subtitle · 🏢 Publisher |
| `en2ar` | English → Arabic | Yes | ✍️ المؤلف/المؤلفون · 🔖 العنوان · 🔍 العنوان الفرعي · 🏢 الناشر |
| `ar2en` | Arabic → English | No | ✍️ Author(s) · 🔖 Title · 🔍 Subtitle · 🏢 Publisher |
| `fa2ar` | Persian → Arabic | Yes | ✍️ المؤلف/المؤلفون · 🔖 العنوان · 🔍 العنوان الفرعي · 🏢 الناشر |
| `ar2fa` | Arabic → Persian | Yes | ✍️ نویسنده/نویسندگان · 🔖 عنوان · 🔍 عنوان فرعی · 🏢 ناشر |

The chosen direction is stored in the configuration and therefore **survives restarts**;
the UI restores it on startup and writes it back whenever the language bar changes.

All six system prompts open with the same role — an elite academic translator
specialising in psychology and philosophy books — and then state the same set of hard
rules:

* **Do not translate word-for-word.** Translate meaning-for-meaning using academic
  idioms in the target language.
* **Completeness.** Translate every sentence; never omit, skip, summarise, or truncate
  — even if the text repeats or looks unusual.
* **Preserve structure.** Paragraph breaks, headings, lists, captions, footnote markers,
  and emphasis must survive in the same order.
* **Leave numbers alone.** Numbers, units, equations, variable names, code, URLs, and
  citation markers such as `[12]` stay unchanged; only the words around them are
  translated.
* **One term per concept.** Use a single consistent equivalent throughout the book, and
  follow the house style when a book structure context is supplied.
* **Keep tables and captions intact.** If the text looks like table cells or figure
  captions, preserve the cell separation and the caption labels.
* **Keep the JSON clean.**

The `fa2en` prompt is the mirror image: it asks for natural academic English and
carries the same seven rules, minus the book-structure sentence, which is expressed
through the structure block instead. The four Arabic directions follow the same
pattern, with the rules stated for an Arabic target (or an Arabic source read with
the same care), and the native Arabic labels above.

---

## Chunking

`split_into_chunks(text, max_chars)` breaks a page's text into units that fit within a
character budget (default **6,000**, configurable). The order of preference is
deliberate — it never cuts a sentence in half if it can avoid it:

1. **Paragraph boundaries.** The text is split on blank lines (`\n\s*\n`).
2. **Sentence boundaries.** A paragraph longer than the budget is split with
   `re.split(r"(?<=[.!?؟…:])\s+", unit)` — note the set covers Latin `.`, `!`, `?` and
   the Persian `؟` and the ellipsis `…`.
3. **Word boundaries.** A single sentence still longer than the budget is split on
   whitespace.
4. **Repack.** `_pack_units` then greedily re-combines the units under the budget,
   separated by a blank line, so a short paragraph is not sent alone when it could ride
   along with the next one.

The result is that each request carries a coherent block of prose rather than an
arbitrary character offset.

---

## Rolling context

`rolling_context(translation, cfg)` takes the last `context_tail_chars` characters of
the previous translation (default **700**) and returns them as the tail for the next
chunk. The cut is made at the first space in that window, so the context always starts
on a word boundary rather than mid-word.

The tail is passed into `build_prompt` and appears in the prompt as a short preceding
excerpt. Its job is consistency: the model can see how it rendered the previous
paragraph, so it reuses the same terms and the same voice instead of drifting.

The tail is also persisted in the job store, so it survives an application restart and
a resumed run continues with the same context rather than starting cold.

---

## Prompt assembly

`build_prompt(text, direction, context_tail="")` composes the user message from three
parts:

* the direction's framing (source language, target language, and the instruction to
  translate the text below),
* the rolling context tail, when there is one,
* the chunk text itself.

Separately, `structure_prompt_block(structure)` returns a **BOOK STRUCTURE CONTEXT**
block that is appended to the *system* instruction — the detected headings, the detected
recurring labels (capped at 12), an optional AI summary, and the instruction to render
each of those strings the same way every time. See
[Book Structure Templates](Book-Structure-Templates).

---

## The response contract

The prompts ask the model for JSON with a fixed shape:

```json
{
  "title_or_headings": "…",
  "subtitles": "…",
  "authors": "…",
  "publisher": "…",
  "body_text": "…"
}
```

`response_to_output` is the single place that turns that into something a user can
read, and it tries four strategies in order:

1. **Valid JSON** → `assemble_output` renders the metadata fields with the direction's
   labels, then the `body_text`.
2. **Broken JSON** → `extract_body_text` digs the body out of a malformed reply.
3. **Plain text** → a model that answers without JSON (common for local and custom
   models) is taken at face value, after stripping a stray code fence.
4. **Nothing usable** → a `TranslationError` whose message is *diagnostic*: it names
   the two likely causes (a model too weak for structured output — with a stronger
   model suggested — or a reply truncated by a small context window, with the
   `num_ctx` remedy) instead of a bare "could not parse".

`assemble_output` is defensive about field types: a model that returns a field as a
JSON array or a number (a small-local-model habit) has the value normalised to text
by `_as_text` instead of crashing the whole run on a `.strip()` call.

`parse_json_response` is the tolerant parser behind step 1 and 2: it strips code
fences, locates the outermost JSON object, and repairs common defects such as trailing
commas and unescaped newlines rather than giving up on the first parse error.

The net effect is the guarantee the UI depends on: **the output box never shows raw
JSON.**

---

## Quality control (the QC loop)

`review_translation(engine, source, translation, direction, cfg)` runs an optional
second pass. `build_qc_prompt` asks the model to check five things — completeness,
terminology consistency, naturalness, well-formed output, and meaning fidelity — and
to return either `{"ok": true}` or `{"ok": false, "issues": [...], "corrected_translation":
"…"}`.

Two safeguards keep this from making things worse:

* If the review request itself fails with a `TranslationError`, the **original
  translation is returned unchanged** — a QC outage never destroys good output.
* A corrected translation is only accepted if it is at least `max(40, len(translation) // 2)`
  characters long, so a partial or summary "correction" cannot silently replace a
  complete page. (The floor was a third of the page until v3.1.0; half is the safer
  side of the trade-off.)

The QC loop is **on by default in the batch dialog** and roughly doubles API usage, which
the dialog states explicitly.

---

## Error shapes the pipeline raises

| Exception | Raised when | What the UI does |
|---|---|---|
| `TranslationError` | Any provider error, a malformed response, or a missing key. | Shows the Persian message in the status area. |
| `QuotaExhaustedError` | The provider answered `429` on the final retry. | Pauses the batch, keeps every finished page, and offers "ادامه" to continue from the same page. |
| `CancelledError` | The user pressed cancel. | Unwinds the worker cleanly; already-saved pages remain. |

---

## Related pages

* [Engines and Providers](Engines-and-Providers) — how the request actually leaves the machine.
* [Book Structure Templates](Book-Structure-Templates) — the structure block injected into the system prompt.
* [Scanned Pages and Image Translation](Scanned-Pages-and-Image-Translation) — the empty-text branch of the pipeline.
* [Job Store and Resume](Job-Store-and-Resume) — where the context tail and every finished page are kept.