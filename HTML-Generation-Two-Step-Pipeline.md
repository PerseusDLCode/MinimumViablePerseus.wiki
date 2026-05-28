# Two-Step Chunking Pipeline — Design Notes

This document describes an experimental two-step pipeline for transforming
TEI-encoded texts into static HTML reading pages. It was developed against the
Thucydides texts in `data/` as a testbed for the broader MVP build system.

## Motivation

The existing one-step pipeline (XSLT → HTML) couples two concerns that benefit
from being separated:

1. **Semantic extraction** — understanding TEI structure, computing CTS URNs,
   chunking by citation unit. This is XSLT's strength.
2. **HTML rendering** — layout, navigation, styling. This is where a Python
   templating tool like Jinja2 is more accessible and easier to iterate on.


## Architecture

```
TEI source XML
      │
      │  python -m tei_tagger.generate_protopages
      │  (or: saxon … generate_protopages.xsl)
      ▼
Proto-page XML (one file per chunk) + index.json
      │
      │  python -m tei_tagger.render_chunks
      ▼
HTML pages (one file per chunk)
```

Both steps are independently restartable: re-running step 2 without re-running
step 1 is safe and cheap.

## Step 1 — TEI → proto-page XML

**Stylesheet:** `generate_protopages.xsl`  
**CLI wrapper:** `python -m tei_tagger.generate_protopages` (uses saxonche)

**Input:** A TEI file conforming to the Perseus encoding conventions:
- `body/@xml:base` carries the CTS base URN
- Citation structure declared in `encodingDesc/refsDecl/citeStructure`
- Currently handles Family 1 texts with a `book → chapter → section` div
  hierarchy; Thucydides is the reference case

**Output:** One `chunk_{book}.{chapter}.xml` proto-page per chapter, plus `index.json`

**Parameters:**

| Parameter | Default | Purpose |
|-----------|---------|---------|
| `output-dir` | `.` | Directory for output files |

**Usage:**
```bash
# Python CLI (recommended)
python -m tei_tagger.generate_protopages \
    data/tlg0003.tlg001.perseus-grc2.xml \
    /tmp/thucydides-grc

python -m tei_tagger.generate_protopages \
    data/tlg0003.tlg001.perseus-eng6.xml \
    /tmp/thucydides-eng

# Direct Saxon invocation
saxon -s:data/tlg0003.tlg001.perseus-grc2.xml \
      -xsl:generate_protopages.xsl             \
      output-dir=/tmp/thucydides-grc
```

## Step 2 — Python: intermediate XML → HTML

**Module:** `src/tei_tagger/render_chunks.py`

**Input:** A directory produced by step 1 (chunk XML files + `index.json`)

**Output:** One `chunk_{book}.{chapter}.html` per chunk

**Template:** `src/tei_tagger/templates/chunk.html` (Jinja2). A custom template
directory can be supplied with `--templates` to override the built-in.

**Usage:**
```bash
python -m tei_tagger.render_chunks /tmp/thucydides-grc /tmp/thucydides-grc-html

python -m tei_tagger.render_chunks /tmp/thucydides-eng /tmp/thucydides-eng-html \
    --templates path/to/custom/templates/
```

## The proto-page XML vocabulary

The proto-page format uses **no namespace** — element names are plain, with no
`xmlns` declarations. This keeps lxml access simple (`root.find('meta')` rather
than `root.find('{...}meta')`).

### Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<chunk cts-urn="urn:cts:greekLit:tlg0003.tlg001.perseus-grc2:1.1"
       prev-urn="…"
       next-urn="urn:cts:greekLit:tlg0003.tlg001.perseus-grc2:1.2">

  <meta>
    <title>Ἱστορίαι</title>
    <base-urn>urn:cts:greekLit:tlg0003.tlg001.perseus-grc2</base-urn>
    <language>grc</language>
  </meta>

  <content>
    <section n="1" cts-urn="urn:cts:greekLit:tlg0003.tlg001.perseus-grc2:1.1.1">
      <p>Θουκυδίδης Ἀθηναῖος ξυνέγραψε τὸν πόλεμον…</p>
    </section>
    <section n="2" cts-urn="urn:cts:greekLit:tlg0003.tlg001.perseus-grc2:1.1.2">
      <p>κίνησις γὰρ αὕτη μεγίστη…</p>
    </section>
  </content>
</chunk>
```

### Root element attributes

| Attribute | Always present | Value |
|-----------|---------------|-------|
| `cts-urn` | yes | CTS URN for this chunk (book + chapter level) |
| `prev-urn` | no (absent on first chunk) | CTS URN of preceding chapter |
| `next-urn` | no (absent on last chunk)  | CTS URN of following chapter |

### `<meta>` children

| Element | Value |
|---------|-------|
| `<title>` | Work title from `teiHeader/titleStmt/title[1]` |
| `<base-urn>` | CTS base URN (= `body/@xml:base`) |
| `<language>` | BCP 47 language code from `langUsage/language[1]/@ident` |

### `<section>` attributes

| Attribute | Value |
|-----------|-------|
| `n` | Section number (`div[@type='section']/@n`) |
| `cts-urn` | Full CTS URN for this section: `{base-urn}:{book}.{chapter}.{section}` |

Each `<section>` contains one or more `<p>` elements. Some sections in
Thucydides contain two paragraphs; the vocabulary supports this naturally.

### Inline elements within `<p>`

TEI inline elements are converted to a small, named set. Unknown elements
silently pass their text content through (no content is ever lost).

| Chunk element | Attributes | Maps from TEI |
|---------------|-----------|---------------|
| `<place key="…">` | `key` from `@key` | `tei:placeName` |
| `<person key="…">` | `key` from `@key` | `tei:persName` |
| `<q>` | — | `tei:q`, `tei:quote` |
| `<del>` | — | `tei:del` |
| `<add>` | — | `tei:add` |
| `<gap/>` | — | `tei:gap` |

`tei:milestone`, `tei:pb`, and `tei:note` are suppressed (no output, no text).

### `index.json`

```json
{
  "base_urn": "urn:cts:greekLit:tlg0003.tlg001.perseus-grc2",
  "title":    "Ἱστορίαι",
  "language": "grc",
  "chunks": [
    { "urn": "…:1.1", "file": "chunk_1.1.xml", "book": "1", "chapter": "1" },
    { "urn": "…:1.2", "file": "chunk_1.2.xml", "book": "1", "chapter": "2" },
    …
  ]
}
```

Step 2 reads `index.json` to discover and order chunks; it does not scan the
directory.

## Design decisions

**Chunk at the chapter level.** Thucydides has 8 books, 917 chapters, and
thousands of sections. Book-level chunks are too coarse for a reading page;
section-level is a single paragraph. Chapter is the natural reading unit — the
same granularity Perseus 4 used.

**No namespace in intermediate XML.** The namespace would add correctness
without adding value in this experimental context. If the vocabulary is
eventually schema-validated, adding `xmlns="http://perseus.tufts.edu/ns/chunk/1.0"`
is a one-line change in the XSLT and one constant in the Python.

**Navigation URNs on the chunk root, not in `<meta>`.** `prev-urn` and
`next-urn` are structural metadata about the chunk's position in the sequence;
they belong on the root element alongside `cts-urn`, not buried in `<meta>`.
Absent when there is no predecessor / successor (first and last chunks).

**HTML filenames derived from the CTS passage component.** `chunk_1.1.html`
comes from the `:1.1` passage of the URN. Both step 1 (the XML filename) and
step 2 (the HTML filename) use the same derivation, so the two directories stay
in sync without the steps needing to communicate beyond `index.json`.

**`index.json` drives step 2, not directory scanning.** This preserves document
order (guaranteed by the XSLT iterate) and avoids filesystem sort-order
surprises on different platforms.

## Open questions for team review

1. **Vocabulary completeness.** The inline element set (`place`, `person`, `q`,
   `del`, `add`, `gap`) was derived from the Thucydides texts. Other Family 1
   texts will have additional elements. What should the canonical inline
   vocabulary be? Should it be derived from the Perseus TEI schema?

2. **Namespace.** Should we adopt a namespace now, or keep the no-namespace
   convention for intermediate files throughout the experiment?

3. **Chunking level.** Chapter is right for Thucydides. How should the chunk
   unit be determined for other Family 1 texts? Options: explicit configuration
   per text, heuristic from `citeStructure` depth, or a default "one level above
   the leaf citation unit."

4. **`index.json` schema.** The current fields are minimal (`urn`, `file`,
   `book`, `chapter`). Does step 2 (or any downstream consumer) need additional
   fields — e.g., section count, first/last section URN for range display?

5. **Template ownership.** The built-in `chunk.html` template is intentionally
   minimal. Who owns the template going forward — the XSLT author or the Python
   author? The `--templates` override makes it possible to keep a separate
   template repository.
