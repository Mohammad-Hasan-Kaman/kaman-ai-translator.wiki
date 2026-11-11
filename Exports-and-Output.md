# Exports and Output

A translation is only finished when it leaves the app. **Kaman AI Translator offers
three export formats**, and each one answers a different need: a single page for
pasting somewhere, a whole book as portable text, and a complete HTML edition —
right-to-left or left-to-right, following the target language — that prints to a
finished PDF.

---

## The three formats

| Action | Function | Produces | Best for |
|---|---|---|---|
| **ترجمهٔ صفحهٔ فعلی (TXT)** | `export_page_text` | One `.txt` file with a header and the page's translation | Pasting into another program, sharing a single page. |
| **کل کتاب (Markdown)** | `export_markdown` | One `.md` file, one `## صفحهٔ N` section per translated page | Version control, diffing, importing into another tool. |
| **کل کتاب با تصاویر (HTML)** | `export_html` | one self-contained `index.html` with the page images embedded (base64 JPEG) | Reading and printing the finished book. |

All three are reached from the **"💾 ذخیره"** button, which opens a menu with exactly
these entries. While a translation is running, the Save button is disabled and the
export actions refuse to run: the job store is being mutated by the worker thread,
and the HTML export renders from the same document the single-page worker reads —
exporting mid-run raced both, so v3.1.0 guards it instead.

---

## 1 — Single page as TXT

```python
def export_page_text(text, source_name, page, path):
    header = f"ترجمهٔ {source_name} — صفحهٔ {page + 1}\n" + "=" * 40 + "\n\n"
    with open(path, "w", encoding="utf-8-sig") as fh:
        fh.write(header + text + "\n")
```

Two details worth noting:

* The page number in the header is `page + 1` — the **displayed** page number, not the
  zero-based index used internally.
* The file is written as **`utf-8-sig`**, which prepends a byte-order mark. That is
  what makes Windows Notepad and older Microsoft Office render Persian text correctly
  instead of showing mojibake. This is a Windows-first application, and the BOM is the
  cheapest way to be sure the file opens correctly in the user's default editor.

---

## 2 — Whole book as Markdown

```python
def export_markdown(job, source_name, path):
    lines = [f"# ترجمهٔ {source_name}", ""]
    for page in job.ordered_pages():
        lines.append(f"## صفحهٔ {page + 1}")
        lines.append("")
        lines.append(job.get(page) or "")
        lines.append("")
    with open(path, "w", encoding="utf-8") as fh:
        fh.write("\n".join(lines))
```

The structure is deliberately plain: a top-level title, then one `##` heading per
page in numeric order, then the page's translation. No HTML, no styling, no images —
Markdown that any tool can read.

`ordered_pages()` sorts the page numbers **as integers**, not as strings, so page 10
comes after page 9 rather than after page 1.

Only pages that actually have a translation are exported. A book translated up to
page 40 of 300 exports 40 sections — the export always reflects the real state of the
job, never placeholder sections for unfinished pages.

---

## 3 — Whole book as HTML with page images

This is the flagship format. `export_html(job, doc, source_name, out_dir, direction)`
produces a **complete, standalone HTML book** in the *target language's* direction —
open it in any browser and *Print → Save as PDF* gives a finished PDF with the
original page images alongside the translation. (Until v3.1.0 the document was
hard-coded RTL/Persian, which broke English-target books; the direction now comes
from the job's translation direction.)

### The page images

For each translated page, the original page is rendered from the source document and
embedded directly in the HTML as a base64 data URI. Until v3.2.0 the images were saved
as PNG files in an `images/` folder next to `index.html` — and broke as soon as the
HTML file was moved or sent on its own; since v3.2.1 the export is one self-contained
file:

```python
pix = doc.load_page(page).get_pixmap(matrix=pymupdf.Matrix(1.3, 1.3))
raw = pix.tobytes("jpg", jpg_quality=78)
uri = "data:image/jpeg;base64," + base64.b64encode(raw).decode("ascii")
```

* The zoom is **1.3×** — lower than the 1.5× used for the on-screen preview and the
  2× used for the translation request, because these images are for *reference*, not
  for a model to read.
* JPEG at quality 78 keeps the single file reasonably small; a page that cannot be
  encoded as JPEG falls back to PNG.
* Rendering is wrapped in a `try/except`; a page that fails to render simply gets no
  image, and its translation is still exported.

### The document

The generated HTML is self-contained — inline CSS, no external stylesheet, no
JavaScript. Shown here for a Persian target (an English target produces
`<html dir="ltr" lang="en">` with the mirrored rules; Arabic is RTL like Persian):

```html
<!DOCTYPE html>
<html dir="rtl" lang="fa">
<head>
<meta charset="utf-8">
<title>ترجمهٔ …</title>
<style>
  body { font-family: "Vazirmatn", "Tahoma", "Segoe UI", sans-serif; direction: rtl;
         line-height: 1.9; max-width: 860px; margin: 0 auto; padding: 24px;
         color: #0f172a; background: #ffffff; }
  section { margin: 28px 0; page-break-inside: avoid; }
  .page-num { color: #2563eb; font-weight: bold; text-align: center; }
  .translation { white-space: pre-wrap; font-size: 15px; text-align: justify; }
  .page-img { width: 100%; border: 1px solid #e2e8f0; border-radius: 8px; }
  @media print { .page-img { max-height: 90vh; object-fit: contain; } }
</style>
</head>
<body>
<h1>ترجمهٔ …</h1>
<section id="page-1"> … </section>
…
```

The CSS choices that matter:

| Rule | Why |
|---|---|
| `dir="rtl" lang="fa"` | For a Persian target the document is Persian, and it says so — browser hyphenation, justification, and cursor behaviour all follow. Other targets get their own `dir`/`lang` (English is `ltr`/`en`). |
| `line-height: 1.9` | Persian text has tall ascenders and descenders; a generous line height keeps diacritics from colliding. |
| `text-align: justify` | Justified Persian text looks like a book. |
| `white-space: pre-wrap` | The translation contains blank lines between paragraphs; `pre-wrap` preserves them without collapsing them. |
| `page-break-inside: avoid` | A page section never splits across a printed page. |
| `@media print { max-height: 90vh }` | On paper, the page image shrinks to fit one printed page instead of overflowing. |
| `html_mod.escape(text)` | The translation is HTML-escaped, so a `&` or `<` in the text cannot break the document. |

### The output directory

```python
images_dir = os.path.join(out_dir, "images")
os.makedirs(images_dir, exist_ok=True)
```

The user picks a directory; the app creates it if needed and writes `index.html` at
its root. The function returns the path to `index.html`.

---

## Why HTML rather than a direct PDF writer

The project tracks **direct PDF output with embedded RTL font rendering** as a roadmap
item, and the reasoning is visible in the choice made here: producing a correct
right-to-left PDF requires embedding a Persian font and handling bidi text layout
properly. Doing that in a Python PDF library is a large amount of work for a feature
that a browser already does correctly.

Printing to PDF from the browser gives a good result immediately, and the fonts
already installed on the user's machine are used — which is exactly the set of fonts
they can read. The roadmap item remains because an in-app export is more convenient
than opening a browser, not because the HTML output is inadequate.

---

## Related pages

* [Job Store and Resume](Job-Store-and-Resume) — where the exported pages come from.
* [User Interface](User-Interface) — the save menu and the copy button.
* [Security and Privacy](Security-and-Privacy) — where the exported files end up.