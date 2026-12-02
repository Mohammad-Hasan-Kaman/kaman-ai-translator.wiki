# Scanned Pages and Image Translation

A book that was scanned has no text layer. A naive translator sees an empty page and
either skips it or produces a blank translation — and a 300-page scanned book becomes
a 300-page gap.

**Kaman AI Translator does not skip scanned pages.** When the extracted text comes
back empty, the page is rendered as an image and sent to a vision-capable model that
reads it and translates it.

---

## The detection: empty text means scan

The branch is in `translate_page`, immediately after extraction:

```python
source = extract_page_text(page_obj).strip()

# صفحهٔ اسکن‌شده: یک درخواست تصویری
if not source:
    # صفحه‌ای که فقط هدر/شماره داشته و بعد از پاک‌سازی خالی شده اسکن‌شده
    # نیست: درخواست تصویری نفرست (هزینه + خروجی توهمی روی صفحهٔ خالی)
    try:
        has_image = bool(page_obj.get_images())
    except Exception:
        has_image = True
    if not has_image:
        ...  # genuinely blank: return ("", context_tail, None) — no request
    pix = page_obj.get_pixmap(matrix=pymupdf.Matrix(2, 2))
    raw = engine.generate(
        build_image_prompt(direction), system=system, image_png=pix.tobytes("png")
    )
    out = response_to_output(raw, direction)
    ...
    return out, rolling_context(out, cfg), None
```

Two refinements came with v3.1.0. A page whose text layer is empty **and which
contains no image at all** — a chapter separator carrying only a running header,
which the cleaner strips — is *not* a scan: it is blank, and the branch returns an
empty translation without spending a request on it (previously the model was asked
to "translate" a near-blank image and could hallucinate content onto it). And the
returned context tail is now `rolling_context(out, cfg)` — capped like every other
page — instead of the entire page translation.

The detection is deliberately conservative: it triggers on **completely empty text**,
not on "short text" or "low-confidence text". A page with a partial text layer (a
scanned illustration with a caption typed in) is treated as a text page. That is the
right trade-off — a page with *some* extractable text is usually better handled by the
text path, and misrouting it to the expensive image path would cost a request per
page for no benefit.

---

## The render: 2× matrix

The page is rasterised with PyMuPDF at a **2× zoom**:

```python
pix = page_obj.get_pixmap(matrix=pymupdf.Matrix(2, 2))
```

At the default 72 DPI page size, a 2× matrix yields roughly **144 DPI**. That is a
deliberate compromise: high enough that small print is legible to a vision model,
low enough that the base64-encoded PNG stays a reasonable payload size.

The bytes are produced with `pix.tobytes("png")` — PNG rather than JPEG, because
text edges survive PNG's lossless compression far better. A scanned page of Persian
or Latin body text compresses to PNG efficiently, and the visual artefacts that JPEG
introduces around glyph edges are exactly what a vision model struggles with.

---

## The prompt

`build_image_prompt(direction)` is a distinct prompt from the text one. It tells the
model that the input is an **image of a book page** and that it must:

1. read the text in the image,
2. translate it according to the same completeness and structure rules,
3. return the same JSON shape the text path uses.

The system instruction is the same direction prompt (plus the structure block, when
one exists), so the completeness rules, the consistency requirement, and the output
labels all still apply.

---

## The output is the same shape

The image path returns `(out, rolling_context(out, cfg), None)`:

* `out` — the rendered translation,
* the new context tail — the capped tail of the translation, exactly as on the text
  path, so the next page continues in the same register (until v3.1.0 this was the
  *entire* page, which inflated every following prompt),
* `source` — **`None`**.

The third value matters. `BatchWorker` runs the optional QC loop only when `source`
is truthy:

```python
if self.qc and source:
    text = review_translation(engine, source, text, self.direction, self.cfg)
```

A scanned page has no extracted source text, so there is nothing to compare the
translation against. **The QC loop is therefore skipped for scanned pages** — the
model that read the image did the reading and the translation in one step, and there
is no independent source text to verify it against. This is a real limitation, not an
oversight, and it is why scanned pages deserve a human "Reviewed ✓" mark more than
text pages do.

---

## Requirements and limits

**The provider must accept images.**

| Provider | Image support | Notes |
|---|---|---|
| **Google Gemini** | Yes | The first content part is a PNG `Part`; the vision models handle the page natively. |
| **Anthropic Claude** | Yes | The image is sent as a base64 `image` block in the Messages API content array. |
| **OpenAI-compatible** | Depends | The request uses the OpenAI vision content shape (`image_url` with a `data:` URL). A text-only local model will reject it. |

This is a practical constraint for local-model users: Ollama and llama.cpp text models
cannot translate a scanned page. They need either a vision-capable local model, or the
Gemini or Anthropic provider for scanned books.

**Cost.** A scanned page is one request per page, and it is a *large* request — the
image payload dominates the token count. A 300-page scanned book is a considerably more
expensive run than a 300-page text book. With the Anthropic engine, each scanned page
adds roughly 1,600 input tokens to the cost estimate shown before the run.

**Accuracy.** A vision model reads what it can see. Low-resolution scans, skewed
pages, faded ink, or a hand-written marginal note will produce errors that a text-layer
extraction would never introduce. The app's own guard is the per-page **"✓ بازبینی
شد"** review mark.

---

## The local path is not a scanner

It is worth being explicit about what this feature is **not**: there is no local OCR
engine in the project. No Tesseract, no PaddleOCR, no proprietary OCR SDK. The
recognition is done by the *same* remote model that does the translation, in a single
combined request.

That design has one clear benefit — there is no OCR step that can disagree with the
translator about what the text says, and no local dependency to install. Its cost is
that the page must be legible to a multimodal model, and that the request is more
expensive than a text request.

---

## Where the page image is also shown

Independently of the translation path, the app renders every page as an image for
display. `render_page_image` produces the preview shown in the source panel, and the
same image can be saved alongside the translation in the HTML export. See
[Exports and Output](Exports-and-Output).

During a batch run, the app also **follows the page being translated live** — the
source panel shows the current page while the model works on it. See
[User Interface](User-Interface).

---

## Related pages

* [Translation Pipeline](Translation-Pipeline) — the full per-page routine.
* [Engines and Providers](Engines-and-Providers) — the three image payload formats.
* [Exports and Output](Exports-and-Output) — page images in the HTML book.