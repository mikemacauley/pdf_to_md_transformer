# PDF to MD Transformer — agent instructions

Offline, deterministic PDF-to-Markdown converter (CLI `pdf2md`, MCP server `pdf2md-mcp`, GUI `pdf2md-gui`, Python API, and additive `pdf_to_md.evidence` SDK). Current version: `1.2.0` (MIT).

## Communication (Simplified Technical English)

Write replies, explanations, PR summaries, and technical docs in ASD-STE100 Simplified Technical English:
- Keep sentences short (≤20 words for instructions, ≤25 words for descriptions) with one idea per sentence.
- Use active voice, clear actors, and simple verbs.
- Use one word per meaning; do not swap synonyms for variety.
- Put conditions before the action; remove filler and hedging.

## Developing this repository

### Layout & routing

| Area | Path |
| --- | --- |
| Core converter, CLI, MCP, GUI | `src/pdf_to_md/` |
| Additive document-evidence SDK (DEE-1, incomplete) | `src/pdf_to_md/evidence/`, [`docs/EVIDENCE-IMPLEMENTATION.md`](docs/EVIDENCE-IMPLEMENTATION.md), [`docs/DOCUMENT-EVIDENCE-ENGINEERING-SPEC.md`](docs/DOCUMENT-EVIDENCE-ENGINEERING-SPEC.md) |
| Generated PDF fixtures & pytest suite | `tests/` (`tests/make_*_fixture.py`, `tests/test_*.py`) |
| Cross-platform installers & CI | `packaging/`, [`.github/workflows/build.yml`](.github/workflows/build.yml) |

### Commands

```sh
pip install -e ".[dev]"
PDF2MD_REQUIRE_OCR=1 pytest                 # Full suite (fails if Tesseract is missing)
pytest                                      # Skips OCR tests if Tesseract is absent
python tests/make_fixture.py                # Regenerate sample fixture PDFs as needed
```

### Repository invariants

- **Determinism & privacy:** No network calls, no randomness, and no model inference (only deterministic Tesseract OCR on scanned pages). Strip all PDF metadata; emit page content only.
- **MIT-compatible dependencies only:** Never introduce AGPL-licensed PDF libraries.
- **Generated fixtures only:** Generate test PDFs via `tests/make_*_fixture.py`; never commit binary fixture PDFs.
- **Honest status:** `pdf_to_md.evidence` is an incomplete DEE-1 foundation—never represent it as R1 release or customer-approved.
- **Public CI & releases:** This repository is public and explicitly exempt from the workspace GCP runner rule; `.github/workflows/build.yml` builds Windows/macOS/Linux installers on hosted runners for `v*` tags.
- **AI authorship & parity:** Preserve the `paginaut` commit authorship convention documented in [`README.md`](README.md). Keep `CLAUDE.md` symlinked to `AGENTS.md`.

---

## Using this tool from an AI agent

Install with `pip install .`. Prefer the MCP server (`pdf2md-mcp`, JSON-RPC 2.0 over stdio) when MCP is available, or the `pdf2md` CLI otherwise.

- **MCP config:** `claude mcp add pdf2md -- pdf2md-mcp` (or `{"mcpServers": {"pdf2md": {"command": "pdf2md-mcp"}}}`).
- **MCP tools:**
  - `convert_pdf(path, max_chars=200000, ocr_lang)` — returns Markdown text (truncated with an HTML comment if over limit).
  - `convert_file(path, out_path|outdir, extract_images, ocr_lang)` — writes `.md` and returns `{output, bytes}`.
  - `pdf_info(path)` — returns `{pages, pages_needing_ocr, ocr_available}`.
  - Failures return `isError: true` with an error message; they do not kill the session.
- **CLI:**
  ```sh
  pdf2md paper.pdf                              # -> paper.md next to input
  pdf2md paper.pdf --stdout                     # Markdown on stdout only
  pdf2md *.pdf -o out/ --json                   # JSON report on stdout; logs on stderr
  pdf2md paper.pdf -o out/ --extract-images     # Extract figures as PNGs into out/paper_assets/
  pdf2md inspect paper.pdf --json               # Additive DEE-1 inspection command
  ```
  `--stdout` and `--json` are mutually exclusive. Exit code is `0` on full success and `1` if any file fails. JSON report shape: `{"version": "1.2.0", "converted": N, "failed": M, "results": [{"input", "ok", "output", "error"}]}`.
- **Python API:** `from pdf_to_md import convert_pdf_to_markdown, convert_file` (both accept `progress=lambda done, total: ...`).

### Agent usage guardrails

- Call `pdf_info` first on unknown PDFs. If `pages_needing_ocr` is non-empty and `ocr_available` is `false`, tell the user instead of reporting a clean conversion (install Tesseract or set `PDF2MD_TESSERACT`).
- Prefer `convert_file` / `pdf2md -o` over pulling long documents into context; read back only needed ranges.
- Surface every OCR doubtful-number HTML comment to the user; an unflagged number is likely right, not guaranteed right.
- Set `ocr_lang` / `--ocr-lang` for non-English scans (default `eng`). Use `--ocr-dpi 400` for small print; `--no-verify-numbers` skips digit rereads for speed.
- Reconstructed `$$ ... $$` equations are inferred from glyph geometry—disclose that when the user relies on them. Never clean up or present a verbatim ```` ```equation ```` block as valid LaTeX. Inline math is not detected (`--no-math-latex` disables reconstruction).
- Indented callouts without a distinct size or font face are not detected as blockquotes.
- Output is byte-identical across runs for the same input and version; do not re-run hoping for a better result.
