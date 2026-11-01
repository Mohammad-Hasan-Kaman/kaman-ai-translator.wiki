# Book Structure Templates

A 300-page book is not a bag of sentences. The same label — "Preface", "Activities",
"Did you know?" — recurs on dozens of pages, and if the model renders it five different
ways, the book reads like it was written by five translators.

**Kaman AI Translator solves this by building a structure template for each book and
injecting it into every prompt.** The template is derived from the file itself, so it
describes *this* book's headings and labels, not a generic style guide.

---

## The three switches

The feature is split into three independent switches, exposed in both
**Settings → Book structure and template** and the **batch dialog**:

| Switch | Config key | Default | What it does | Cost |
|---|---|---|---|---|
| **Auto-analyze structure on file open** | `structure_auto` | On | Detects headings and recurring labels **locally, as the file is opened**, using font sizes and repetition counts. | Free — no API call. |
| **AI deep structure pass** | `structure_ai` | Off | Sends one extra request that reads the table of contents and extracts headings, labels, and a summary. | One API request per book. |
| **Show template editor** | `structure_editor` | On | Displays two text areas — headings and recurring labels, one item per line — that you can edit by hand. | Free. |

The editor is deliberately **per open book**, not global: the headings of one volume
have nothing to do with another. Edits are written into that book's job store and are
merged with whatever the analysis detected.

---

## Local detection: `analyze_structure`

The local pass is a pure function of the PDF's own text and font metadata. It samples
up to **15 pages** (the first 8, then a strided sample of the rest) and, for every text
line on those pages, records:

* the **maximum span font size** on the line, rounded to one decimal;
* whether any span is **bold** (span flag bit 16);
* the line's trimmed text.

Two counters are then built from that data.

### Body font size

`body_size` is the most common rounded size across all sampled lines. This is the
statistical definition of "body text" for that particular book — the size that the
majority of the content is set in.

### Headings

A line is treated as a heading when **all** of the following hold:

* it is at most 90 characters, and
* it does **not** end with `.`, `,`, `;` or `:`, and
* its font size is at least 1.0, and
* it is shorter than 60 characters, and
* **either** it is bold, **or** it matches a chapter-opening pattern:
  `^(chapter|part|section|appendix|book|\d+(\.\d+)*\s+\S)` (case-insensitive).

A trailing page number is then stripped from the candidate with
`re.sub(r"\s+\d{1,3}$", "", text)`, and a candidate shorter than 3 characters is
discarded. Duplicates are removed, and the result is capped at **20 headings**.

### Recurring labels

A line is a label candidate when it is between **3 and 45 characters** long and does
not end with sentence punctuation. Labels that appear at least **twice** across the
sampled pages are kept, and the list is capped at **12**.

That twofold threshold is the important part: a short line that appears once is probably
just a fragment, while a short line that appears on many pages is a recurring
structural label.

### What it returns

```python
{
    "body_size": 11.0,
    "headings": ["Chapter 1", "Chapter 2", "Preface", ...],   # ≤ 20
    "labels": ["Activities", "Did you know?", ...],            # ≤ 12
    "sampled_pages": 15,
}
```

---

## The AI pass: `ai_structure_pass`

When `structure_ai` is on, one extra request is made against a sample of the book's
text (up to 12,000 characters). The AI pass returns headings, labels, and a short
summary — and the result is **merged with the local detection**, not substituted for
it. Local headings and labels are kept, and anything the AI found that the local pass
missed is added.

The deep pass is worth exactly one request per book. For a 300-page translation that
is a rounding error, and it can catch structural conventions that font-size heuristics
cannot see — a label set in the same size as the body but in a different typeface, for
instance.

The worker that runs the pass carries a reference to **the job it was started for**,
and the merged template is saved into that job — even if the user has meanwhile
opened a different book. (Before v3.1.0 the result was written into whichever job
happened to be current when the request returned, so one book's template could land
in another book's store.)

---

## How the template reaches the model

`structure_prompt_block(structure)` renders the template into a block that is appended
to the **system instruction**, not the user message. This matters: system instructions
carry more weight with the model, and the block is identical for every page of the
book, so the instruction is stable while the content changes.

```
BOOK STRUCTURE CONTEXT (extracted automatically from THIS book — use it to keep the
translation book-specific and consistent):
- Recurring headings/chapters detected: Chapter 1; Chapter 2; Preface
- Recurring section labels detected (translate each one ALWAYS the same way):
  Activities; Did you know?; Summary
- Book structure summary: A cognitive-science textbook in twelve chapters.
- When these strings appear in the source, render them with ONE consistent
  translation every time.
```

The final line is the operative one: it does not merely describe the headings, it
instructs the model to render each of them in exactly one way.

---

## The template editor

When `structure_editor` is on, the settings dialog shows two multi-line text areas
alongside the switches:

* **Headings** — one heading per line.
* **Recurring labels** — one label per line.

Whatever you type is merged with the detected template and stored in the current
book's job store under `structure`. This is how you override a detection that was
wrong, or add a convention the app could not infer — a series name, a preferred
rendering of a recurring term, a house style the editor wants applied to every book.

The editor is intentionally book-scoped. A glossary of one volume's terms is
meaningless for another, and the project tracks cross-book glossary export and import
as a roadmap item rather than shipping a misleading global editor.

---

## Why this matters in practice

Without a template, a book that repeats "Part One" on 12 pages can easily produce
"بخش اول", "قسمت یک", and "بخش ۱" on different pages. With a template, the model is
told, once, that this string is a recurring heading and must be rendered identically
everywhere. The same mechanism fixes labels like "Learning objectives" that appear in
every chapter's sidebar.

The template is also cheap to produce. A font-size histogram and a repetition counter
cost nothing and run in milliseconds on the pages that were already parsed.

---

## Related pages

* [Translation Pipeline](Translation-Pipeline) — where the structure block is injected.
* [Job Store and Resume](Job-Store-and-Resume) — where the template is persisted.
* [Settings Reference](Settings-Reference) — the exact configuration keys.
* [Testing](Testing) — the checks that cover structure detection and merging.