# Job Store and Resume

The single most important property of a book-length translation job is that **finished
work is never lost**. Not to a crash, not to a quota stop, not to an application
update, not to closing the laptop.

**Kaman AI Translator guarantees this with a per-book JSON state file, written
atomically after every single page.**

---

## Where the state lives

Everything is under one folder on the user's own machine:

```
%APPDATA%\kaman-ai-translator\
├── config.json          # settings + the DPAPI-encrypted API key
├── jobs\
│   ├── 3f2a9c1b8e7d6045.json   # one file per book
│   └── ...
└── encrypt_fallback.log  # only if DPAPI was ever unavailable
```

The job file is named by the **SHA-1 hash of the absolute source path**, truncated to
16 hex characters. The same book opened from the same location always maps to the
same file; a copy of the book at a different path is treated as a different book,
which is the correct behaviour — it is a different job.

The Settings dialog displays this exact folder path (copyable) and provides an
**"📂 باز کردن پوشه"** button, so nothing about where the data lives is hidden from
the user.

---

## The file format

```json
{
  "source": "C:\\Books\\psychology\\cognitive-psychology.pdf",
  "fingerprint": "81234567:1758400000",
  "translations": {
    "0": "…translation of page 1…",
    "1": "…translation of page 2…"
  },
  "reviewed": {
    "0": true
  },
  "structure": {
    "body_size": 11.0,
    "headings": ["Chapter 1", "…"],
    "labels": ["Activities", "…"],
    "ai_summary": "…"
  },
  "context_tail": "…last 700 characters of the previous translation…",
  "updated": 1758400000
}
```

| Field | Purpose |
|---|---|
| `source` | The absolute path of the book. On load, the file is **ignored unless this matches**, so a stale or copied state file can never be applied to the wrong book. |
| `fingerprint` | `size:mtime` of the source file when the job was created. If the file at the path has since been **replaced** (different size or mtime), the stored job is renamed to `.bak` and a fresh job starts — the previous file's translations are never silently applied to a different edition. |
| `translations` | Page number → translated text. Keys are **strings** (JSON object keys), values are **strings**. |
| `reviewed` | Page number → `true`. The human "Reviewed ✓" marks. |
| `structure` | The detected (and possibly hand-edited) book structure template. |
| `context_tail` | The rolling context carried into the next page — this is what makes a resumed run continue in the same register instead of starting cold. |
| `updated` | Unix timestamp of the last save. |

---

## The atomic write

`JobStore.save()` never writes the real file in place:

```python
def save(self):
    with self._lock:
        self.data["updated"] = int(time.time())
        if self._fingerprint:
            self.data["fingerprint"] = self._fingerprint
        tmp = self.path + ".tmp"
        with open(tmp, "w", encoding="utf-8") as fh:
            json.dump(self.data, fh, ensure_ascii=False)
        os.replace(tmp, self.path)
```

Two details make this safe:

* **Write to a temporary file, then `os.replace`.** On Windows, `os.replace` is
  atomic at the filesystem level, so the state file is never observed half-written —
  even if the process is killed mid-save.
* **A `threading.Lock` guards the whole operation**, so a save from the worker thread
  cannot interleave with another save.

`ensure_ascii=False` keeps the Persian text readable in the file rather than turning
it into `\uXXXX` escapes.

---

## Loading, and the safety check

`load()` reads the file and applies it **only if `stored["source"]` equals the current
absolute path** — and, since v3.1.0, only if the stored **fingerprint** still matches
the file on disk; on a mismatch the old job file is renamed to `<job>.bak` and the
book starts fresh (the backup keeps the old translations recoverable by hand). It
also sanitises the contents: `translations` is reduced to
string→string pairs and `reviewed` to string→`True` entries, so a corrupted or
hand-edited file cannot inject unexpected types into the running app.

Any `OSError` or `ValueError` during load is swallowed — a missing or corrupt state
file simply means "start fresh", never a crash on startup.

---

## Continue or restart

When the batch dialog opens and the job already contains pages, it shows the saved
count and offers two explicit choices:

> 🔄 ۱۲ صفحه قبلاً ترجمه و ذخیره شده است — انتخاب کنید:
>
> ○ **ادامه از اولین صفحهٔ ناتمام** (ذخیرهٔ قبلی حفظ می‌شود — سریع‌تر)
>
> ○ **ترجمه از اول شروع شود** (ذخیرهٔ قبلی حذف می‌شود)

**Continue** is the default. The worker then computes the work list as
`job.missing_pages(start, end)` — the pages in the requested range that are not in
`translations` — so already-finished pages are skipped entirely, not re-translated.

**Restart** calls `reset_translations()`, which clears `translations`, `reviewed`, and
`context_tail` — but **keeps the structure template**, because the book has not
changed and re-detecting it would be pure waste.

---

## Resume across restarts

Because the state is a plain file keyed by path, the resume works across:

* **an application restart** — close and reopen the book, choose "continue";
* **an app update** — the file format is stable, and the README documents that resume
  works across updates;
* **a crash** — the last completed page is on disk;
* **a quota stop** — the batch pauses rather than fails, and the resume button
  continues from the same page;
* **a cancel** — `CancelledError` unwinds the worker, and every page completed before
  the cancel is already saved.

The cost of a lost run is therefore **at most the page that was in flight** — and for
a page that splits into several chunks, only the chunks of that one page.

---

## The reviewed marks

`set_reviewed(page, flag)` adds or removes the page from the `reviewed` map. The
main window's **"✓ بازبینی شد (تأیید انسانی)"** checkbox calls it, and the status
line shows both counts — pages translated and pages reviewed — for the current book.

The marks are part of the same state file, so they survive restarts and are
available when the book is exported. They are the human half of the quality process:
the QC loop catches what a model can catch, and the review mark records what only a
person can judge.

---

## Related pages

* [Exports and Output](Exports-and-Output) — how the stored pages become a book.
* [User Interface](User-Interface) — the review checkbox and the statistics line.
* [Security and Privacy](Security-and-Privacy) — the folder, and the key beside it.