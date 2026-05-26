# Code Review and Cleanup — May 2026

**Branch:** `cleanup`  
**Commits:** `9961212`, `a3f5a5e`, and this one  
**Tests:** 362 passed, 8 skipped (unchanged from before cleanup)

This document summarizes a targeted cleanup pass over the MVP Python codebase. The goals were to fix confirmed bugs, remove dead code, eliminate naming collisions, and improve internal coherence — without introducing new features or premature abstractions.

---

## What was done

### 1. Extract `XSLTCompiler` (commit `9961212`)

`generate_html_from_tei.py` (a CLI tool for one-off transforms) and `PageCompiler` in `compilers.py` both contained nearly identical Saxon boilerplate. We extracted a shared `XSLTCompiler` class that owns the `PySaxonProcessor` lifecycle. Both callers now compose it.

**Files changed:** `src/python/mvp/compilers.py`, `src/python/generate_html_from_tei.py`, `tests/test_compilers.py`

---

### 2. Bug fixes

**`run_build.py` — parameter name mismatch**  
`BuildPipeline.__init__` expects `driver: Path` but the caller was passing `xslt_root=args.xslt_root`. This was a `TypeError` at runtime. Fixed by passing `driver=args.xslt_root / "html" / "driver.xsl"`.

**`models.py` — duplicate `WordIndex` definition**  
`WordIndex` was defined twice: once with `entries: dict[str, set[WordOccurrence]]` and again with `entries: dict[str, set[str]]`. Python silently uses the second definition, making the first unreachable. Since `indexers.py` stores `WordOccurrence` objects, the second definition was wrong. Removed it.

---

### 3. Dead code removed

**`mvp/linters.py`** — marked obsolete in CLAUDE.md, superseded by `auditors.py`. Also had three `NameError` bugs (undefined `NS`) that would blow up on first use. No remaining importers. Deleted.

**`src/python/utils/`** — three pre-MVP linting scripts (`greek_linter.py`, `tei_linter.py`, `lint.py`) written before the auditor framework existed. None are imported by any active code. Deleted.

---

### 4. Naming collision resolved: two `TEIDocument` classes

`document.py` and `tei_document.py` both exported a class named `TEIDocument`. They are distinct:

| Class | Parser | Purpose |
|-------|--------|---------|
| `document.TEIDocument` | strict | compilation pipeline — metadata extraction |
| `tei_document.TEIDocument` | recover-mode | auditing, citation parsing |

The recover-mode class was renamed `LenientTEIDocument`. All callers updated: `citation_index.py`, `auditors.py`, `pipeline.py`, `reference_parser.py`, `run_audit.py`, and the relevant test files.

---

### 5. Shared namespace constants centralized

`TEI_NS = "http://www.tei-c.org/ns/1.0"` and `NS = {"tei": TEI_NS}` were independently defined in at least three modules. Extracted to `mvp/tei_constants.py`, which also defines `XML_NS`, `XML_BASE`, `XML_ID`, and `XML_LANG`. All three original files now import from there.

**New file:** `src/python/mvp/tei_constants.py`

---

### 6. `compilers.py` — HTML duplication eliminated

Two issues addressed:

- **`_LANGUAGE_NAMES` dict** lived in `compilers.py` but logically belongs next to `normalize_lang()` in `document.py`. Moved there and re-exported as `LANGUAGE_NAMES`.
- **HTML page shell** — `CatalogCompiler.compile()` and `compile_index()` each emitted a nearly identical HTML skeleton (DOCTYPE, head, body, site-header, footer). Extracted a private `_render_page(title, css, header_html, main_html) → str` helper.

---

### 7. `strategy.py` — three targeted fixes

**`DivCandidate` dataclass**  
`_collect_div_candidates()` returned positional 3-tuples `(div_type, subtype_or_None, [elements])`. Replaced with a `@dataclass class DivCandidate` with named fields. Callers now read `g.div_type`, `g.subtype`, `g.elements` instead of `g[0]`, `g[1]`, `g[2]`.

**`nonlocal` replaces Python 2 mutation hack**  
`_div_depth()` used `max_depth = [0]` — a list-as-mutable-closure-cell pattern carried over from Python 2. Replaced with `max_depth = 0` and `nonlocal max_depth`.

**`_override_candidates()` extracted**  
Both `select()` and `select_all()` enumerated the same three candidate strategies for an editorial override hint. Extracted as `_override_candidates(hint) → list[ChunkingStrategy]`.

---

### 8. `reference_parser.py` — duplicate recursive helpers merged

`_citations_recursive()` (yields `str` URNs) and `_records_recursive()` (yields `CitationRecord`) were ~90% identical. Removed `_citations_recursive()`. `citations()` now delegates to `_records_recursive()` and yields `record.urn`.

---

### 9. `corpus.py` — parse errors surfaced

`documents()` was printing one warning per failed file during iteration. Replaced with an accumulated failure list printed as a single summary block after iteration completes. Callers now see `"Warning: skipped N file(s) due to parse errors:"` followed by the list.

---

### 10. `auditors.py` — base-correctness checkers consolidated

`_check_div_base_correctness()` and `_check_leaf_base_correctness()` were nearly identical — they differed only in which `expected_*` function they called and whether elements without `@n` were skipped. Replaced with:

- `_check_base_correctness(elements, base_urn, expected_fn, require_n=False)` — unified checker parameterized by the expected-value function and an optional `@n` guard.
- `_summarize_elements(elements, base_urn, expected_fn, require_n=False)` — wraps the checker and adds the `with_n` / `with_base` / `with_id` counts, eliminating the repeated `sum(1 for e in ... if ...)` pattern that appeared in both the div and leaf branches of `_get_citation_levels()`.

---

## What was not done

The following items were discussed but deliberately deferred:

- **`BuildPipeline` redesign** — the user observed that TEI refinement, index generation, and HTML compilation are distinct processing steps, not phases of a single pipeline. Redesigning `pipeline.py` into separate standalone tools is a separate design sprint.
- **`indexers.py` / `citation_resolver.py` wiring** — these are part of the larger indexing workflow, not yet wired into the build.
- **`auditors.py` — `_get_citation_levels` further consolidation** — the div and leaf loops still share structure beyond what `_summarize_elements` captures (depth computation, element sampling). Further extraction is possible but was judged low-priority.
- **Type narrowing** (`Literal` types for `text_type`, `language` fields) — low priority.

---

## Architecture note

The session surfaced one architectural question worth a dedicated discussion: the concept of a "build pipeline" may no longer be the right frame. The current `BuildPipeline` monolith bundles steps that are better understood as independent tools operating on the corpus in sequence:

1. TEI refinement (auditing, normalizing)
2. Index generation (citation indexes, word indexes, morphology)
3. HTML compilation (XSLT, catalog generation)

Each step reads from the corpus and writes artifacts; none requires the others to be in-process. Decomposing `pipeline.py` would make each step independently runnable, testable, and schedulable.
