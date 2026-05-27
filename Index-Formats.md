# Perseus MVP — Index Formats

This document describes the **ChunkIndex** and **WordIndex** formats produced
by the MVP indexing pipeline. These indexes define the *annotation surface* of
the Perseus corpora: the set of citable, annotatable units that NLP tools
consume, enrich, and return to the compiler.

---

## Purpose

The Perseus corpora are TEI-encoded texts. NLP tools that perform morphological
analysis, lemmatisation, and dependency parsing operate on plain text; they
cannot directly consume TEI XML. The indexes bridge this gap.

- **ChunkIndex** — identifies the text units to be annotated. Each entry is a
  semantically meaningful chunk of text (a prose paragraph, a verse line, a
  line group, etc.) with its location in the source XML and its CTS citation
  identifier.

- **WordIndex** — identifies every word token in a document with its location
  and character offsets within its containing element.

These are per-document artifacts. Each TEI source file produces one
`chunks.json` and one `words.jsonl`.

---

## Conceptual Background: CTS URNs and the Annotation Surface

Perseus uses **Canonical Text Services (CTS) URNs** to identify citable
locations in texts. A CTS URN looks like:

```
urn:cts:greekLit:tlg0001.tlg001.perseus-grc2:1.247
```

This uniquely identifies passage 1.247 (book 1, line 247) of a specific
edition of the Argonautica. URNs are stable across structural changes to the
source XML; XPaths are not.

The `urn` field in both ChunkIndex and WordIndex records is the authoritative,
long-term identifier for a citable location. It is **null** in documents that
have not yet been migrated to the new encoding conventions
(`<body @xml:base>` + `<citeStructure>`) — roughly the current state of the
full Perseus corpus. As corpus migration progresses, URNs will be populated
automatically by the build pipeline.

### Chunk-level URNs

A chunk URN identifies a citable passage element:
```
urn:cts:greekLit:tlg0001.tlg001.perseus-grc2:1.247
```

### Word-level URNs (reserved; format pending)

CTS URNs can in principle be extended to word-level precision. One candidate
implementation uses the character offsets already carried by each
`WordOccurrence` to form a subreference within the containing chunk:

```
urn:cts:greekLit:tlg0001.tlg001.perseus-grc2:1.247@0:10
```

where `0` and `10` are the start and end character offsets of the word within
the cited element's text content.

This approach is language-agnostic, maps directly to the `start`/`end` fields
on every `WordOccurrence`, and does not require agreement on a definition of
"word." The exact format is under consideration; the `urn` field is reserved
in the serialized format so that it can be populated without changing the
schema once consensus is reached.

---

## Data Structures

### `ChunkOccurrence`

One entry per annotatable chunk element in a TEI document.

```python
@dataclass(frozen=True)
class ChunkOccurrence:
    xpath: str           # tei:-prefixed XPath locating the element in the source XML
    element: str         # tag name: "l" | "p" | "lg" | "ab"
    chunk: str           # plain-text content (markup stripped, exclusions removed)
    urn: str | None      # CTS URN for this passage; null until corpus migration
```

**`xpath`** uses the TEI namespace prefix and sibling indices:
```
/tei:TEI[1]/tei:text[1]/tei:body[1]/tei:div[1]/tei:l[247]
```

**`chunk`** is the full plain-text content of the element after stripping
markup and suppressing excluded elements (`<note>`, `<del>`, `<head>`, etc.).
Tail text after excluded elements is preserved, since it belongs to the parent
in the flow of the text.

**`element`** allows NLP consumers to filter or treat element types differently
— a `<l>` (verse line) and a `<p>` (prose paragraph) may warrant different
tokenisation strategies.

**Chunk elements collected**: `<l>`, `<p>`, `<lg>`, `<ab>`. This list may
grow as new structural families are encountered in the corpus.

### `ChunkIndex`

```python
@dataclass
class ChunkIndex:
    entries: list[ChunkOccurrence]   # in document order
```

### `WordOccurrence`

One entry per word token in a TEI document body.

```python
@dataclass(frozen=True)
class WordOccurrence:
    xpath: str           # tei:-prefixed XPath of the *containing element*
    start: int           # character offset of the word's first character
    end: int             # character offset one past the word's last character
    urn: str | None      # word-level CTS citation; null (format pending)
```

**`xpath`** points to the element whose text or tail contains this word.
Tail text is attributed to the parent element, not to the element whose tail
it follows — so a word in `<hi>.tail` has the XPath of `<hi>`'s parent.

**`start`** and **`end`** are offsets into the element's `.text` (or `.tail`
if the word is in tail text). They are character offsets, not byte offsets.
The word form can be recovered with `element_text[start:end]`.

### `WordIndex`

```python
@dataclass
class WordIndex:
    entries: dict[str, set[WordOccurrence]]
```

Keys are lowercased word forms. Values are sets of all locations where that
form appears. Multiple occurrences of the same form in the same element at
different offsets produce separate `WordOccurrence` objects.

**Excluded content**: words in `<teiHeader>`, `<del>`, `<note>`, `<cit>`,
`<bibl>`, `<rdg>`, and `<head>` elements are excluded from the index.

---

## Serialization: ChunkIndex → JSON

One JSON file per TEI document: `chunks.json`.

### Format

```json
{
  "version": "1",
  "document": {
    "source_path": "canonical-greekLit/data/tlg0001/tlg001/tlg0001.tlg001.perseus-grc2.xml",
    "base_urn": "urn:cts:greekLit:tlg0001.tlg001.perseus-grc2",
    "language": "grc"
  },
  "chunks": [
    {
      "xpath": "/tei:TEI[1]/tei:text[1]/tei:body[1]/tei:div[1]/tei:l[1]",
      "urn": null,
      "element": "l",
      "text": "ἀρχόμενος σέο, Φοῖβε, παλαιγενέων κλέα φωτῶν"
    },
    {
      "xpath": "/tei:TEI[1]/tei:text[1]/tei:body[1]/tei:div[1]/tei:l[2]",
      "urn": null,
      "element": "l",
      "text": "ἀείσω, οἳ Πόντοιο κατὰ στόμα καὶ διὰ πέτρας"
    }
  ]
}
```

### Field notes

| Field | Description |
|-------|-------------|
| `version` | Schema version; currently `"1"` |
| `document.source_path` | Path to the source TEI file (relative to corpus root where possible) |
| `document.base_urn` | CTS URN for the edition, without passage component |
| `document.language` | ISO 639-3 language code (`"grc"`, `"lat"`, `"eng"`) |
| `chunks[].xpath` | tei:-prefixed XPath locating the element |
| `chunks[].urn` | CTS passage URN; `null` until corpus migration |
| `chunks[].element` | Source element tag name |
| `chunks[].text` | Plain text content (note: the Python field is named `chunk`) |

Chunks appear in document order. Encoding is UTF-8; non-ASCII characters are
written directly, not escaped.

---

## Serialization: WordIndex → JSONL

One JSONL file per TEI document: `words.jsonl`. Each line is a
self-contained JSON object representing one word occurrence.

### Format

```jsonl
{"word": "ἀρχόμενος", "xpath": "/tei:TEI[1]/tei:text[1]/tei:body[1]/tei:div[1]/tei:l[1]", "urn": null, "start": 0, "end": 10}
{"word": "σέο", "xpath": "/tei:TEI[1]/tei:text[1]/tei:body[1]/tei:div[1]/tei:l[1]", "urn": null, "start": 12, "end": 15}
{"word": "φοῖβε", "xpath": "/tei:TEI[1]/tei:text[1]/tei:body[1]/tei:div[1]/tei:l[1]", "urn": null, "start": 17, "end": 23}
```

### Field notes

| Field | Description |
|-------|-------------|
| `word` | Lowercased word form |
| `xpath` | tei:-prefixed XPath of the containing element |
| `urn` | Word-level CTS citation; `null` (format pending) |
| `start` | Character offset of the word's first character in the element text |
| `end` | Character offset one past the word's last character |

Records are sorted by `(xpath, start)` — approximate document order. Because
`xpath` strings sort lexicographically rather than by document position, order
within a single element is exact, but cross-element ordering is approximate.
For NLP use cases where proximity within a chunk matters more than
cross-element ordering, this is adequate.

JSONL is chosen for the word index because a single document can produce
millions of tokens. Line-by-line processing avoids loading the entire index
into memory.

---

## CTS URN Status

| Index | Field | Current state | Populated when |
|-------|-------|---------------|----------------|
| ChunkIndex | `chunks[].urn` | `null` | After corpus migration (`transform1.xsl` + `ReferenceParser`) |
| WordIndex | `word.urn` | `null` | Format pending philological consensus |

**Corpus migration** involves replacing `<cRefPattern>` refsDecl with
`<citeStructure>` and setting `@xml:base` on `<body>`. Once a document has
been migrated, the build pipeline's `CitationIndexGenerator` can populate
chunk URNs. The index serialisers accept the populated URNs automatically —
no schema change is required.

---

## File Naming and Location

Index files are written by `SiteMap`, which owns all output-path logic:

```python
site_map.chunk_index_path(urn)  # → <output>/<namespace>/<tg>/<work>/<version>/chunks.json
site_map.word_index_path(urn)   # → <output>/<namespace>/<tg>/<work>/<version>/words.jsonl
```

For example, the Argonautica (`urn:cts:greekLit:tlg0001.tlg001.perseus-grc2`) produces:

```
output/greekLit/tlg0001/tlg001/perseus-grc2/chunks.json
output/greekLit/tlg0001/tlg001/perseus-grc2/words.jsonl
```

The indexes live alongside the compiled HTML chunk pages and the citation
index sidecar (`citations.json`).

---

## Building the Indexes

```bash
# Single file
python src/tools/run_index.py path/to/tlg0001.tlg001.perseus-grc2.xml /tmp/indexes

# Full corpus directory
python src/tools/run_index.py ../canonicalLit/canonical-greekLit/data /tmp/indexes/greekLit
```

Or, after `pdm install`:

```bash
run-index ../canonicalLit/canonical-greekLit/data /tmp/indexes/greekLit
```

---

## Out of Scope

This document describes the **corpus → NLP** direction only. The format of
annotation files produced by NLP tools and consumed by the MVP compiler (the
**NLP → compiler** direction) is a separate specification not yet written.
That format will need to address: linking annotations back to `xpath`/`urn`
identifiers, representing multiple analysis passes, and versioning.
