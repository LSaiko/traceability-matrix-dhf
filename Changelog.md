# Changelog — traceability-matrix-dhf

Dates are commit dates from git history. Format follows [Keep a Changelog](https://keepachangelog.com/). `pyproject.toml` declares 0.1.0; no tags exist.

## [Unreleased]
- Docs: add `Changelog.md` and `overview_architecture.md` (branch `docs/standard-docs`).

## 2026-11-05 — maintenance/2026-11 (PR #2)
### Added
- `blocked_verification` gap kind (high, 820.30(f)); gap band now expresses the Archivist's certainty that the gap is real (HIGH deterministic, AMBIGUOUS for `unreviewed_validation`, LOW unused). Output schema regenerated; dashboard seed rebuilt via `build_matrix` (a8055e5).
- CI `contract` job: `cmp` against ml-samd-validator's `docs/validation-evidence.schema.json` (82ea394).
### Changed
- Ingestion contract re-synced to ml-samd-validator `6bc1e46` (`PccpDecision.sop_gaps`) (591d9cf).
- Python pins bumped (640cdd3); dev dependency `httpx` replaced by `httpx2` for the Starlette TestClient (0142ccd); CI actions bumped to Node 24 majors (82ea394); dashboard patched for vite and source-map-js advisories (f5bf176).
### Fixed
- `VAL-n` numbering collided when ids were not contiguous (SQLite 500 / silent in-memory duplicate); NaN/Infinity evidence now 400; duplicate item ids in a list now 422; gaps stable-sorted high to low; pipes and newlines escaped in Markdown/PDF table cells (591d9cf).

## 2026-09-22 — sqlite-store (PR #1)
### Added
- `TraceabilityStore` protocol with `InMemoryStore` and `SqliteStore` (`DHF_DB_PATH`), idempotent migration, `pytest -m integration` suite; CI enforces 100% combined coverage (852edee).

## 2026-09-20
### Added
- Phases 1-7: scaffold, FastAPI backend, Vite dashboard, CI (7f39f06); Pydantic v2 schemas and `ValidationEvidence` ingestion (d6bfdc6); `build_matrix` with three-band link scoring and gap detection (3c64492); Markdown/PDF/JSON reports, output schema, architecture docs (23caee4); project/items/evidence/matrix/gaps API and seeded React dashboard (df14d4d); README rewrite and branch renamed to `main` (e61991d); Archivist role named in README (c860b90).
- README badges (Pages, Python, Pydantic, coverage, regulatory), dashboard screenshot, link to part11-audit-trail (bafbab2, 1375e02, 1f9b18f, f2b8792).
