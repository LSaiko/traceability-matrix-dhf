# Architecture overview — traceability-matrix-dhf

Detail on link scoring, band rules, standards mapping and persistence lives in [docs/architecture.md](docs/architecture.md); contracts in [docs/traceability-matrix-schema.md](docs/traceability-matrix-schema.md). This file is the short map and does not repeat them.

## Purpose
The Archivist: hold a Design History File for a SaMD (requirements, design outputs, verification records, ingested validation evidence, ISO 14971 risk controls), build the requirements traceability matrix, score each link HIGH / AMBIGUOUS / LOW, detect gaps and hand each to a human. It never authors requirements, fabricates evidence or closes a gap.

## Data flow
```
POST /project | /items  -> DhfProject (Pydantic v2, extra="forbid")
POST /evidence (ml-samd-validator ValidationEvidence JSON)
   -> jsonschema Draft 2020-12 vs schemas/validation-evidence.schema.json
   -> ValidationEvidenceRecord (VAL-n, raw package stored verbatim)
TraceabilityStore (InMemoryStore | SqliteStore @ DHF_DB_PATH) <-> app/main.py (FastAPI)
GET /matrix, /gaps -> core.build_matrix(project) -> links + gaps + coverage + overall_band
   -> JSON | Markdown | PDF (app/report.py) | React dashboard
```
Only records are stored; links, bands and gaps are recomputed on every read.

## Module map
| Path | Role |
|---|---|
| `schemas/models.py` | Records, `TraceLink`, `Gap` (9 `GapKind`s), `TraceabilityMatrix`, `band_for`, `from_validation_evidence` |
| `schemas/validation-evidence.schema.json` | Ingestion contract; must stay byte-identical to ml-samd-validator's `docs/` copy (CI `contract` job runs `cmp`) |
| `app/core.py` | `build_matrix`: heuristic confidences documented inline, gap detection, coverage |
| `app/store.py` | `TraceabilityStore` protocol, `InMemoryStore`, `SqliteStore`, idempotent migration |
| `app/report.py` | Markdown/PDF/JSON export; escapes pipes/newlines in cells |
| `app/main.py` | `/health`, `/project`, `/project/{id}`, `/items`, `/evidence`, `/matrix`, `/gaps` |
| `dashboard/` | Vite + React/TS; seed mode (no backend) powers the GitHub Pages demo |
| `tests/` | 34 `def test` functions in 5 modules; the SQLite ones are marked `integration` |

## Key decisions (reasoning in code/history)
- **Derived, not stored, trace claims** (852edee): a stored link could outlive its evidence.
- **Store behind an interface** (852edee): unit tests use `InMemoryStore`; CI runs both suites and requires 100% combined coverage with branch coverage.
- **Gap band = Archivist's certainty** (a8055e5), distinct from link band; `blocked_verification` added because blocked-only requirements raised no gap before.
- **Contract kept byte-identical and CI-checked** (82ea394, 591d9cf): a stale copy previously made exports with `sop_gaps` fail with 400.
- **Hardening** (591d9cf): `VAL-n` numbering from highest existing id, NaN/Infinity rejected, duplicate item ids rejected (422), stable gap ordering, table-cell escaping.
- **Heuristic, documented confidences** rather than learned ones ("ponytail" discipline in `CLAUDE.md`).

## Constraints
Python >= 3.12 (CI 3.12 and 3.13), pinned dependencies, Node 22 for the dashboard, `ruff` + `mypy --strict`. Paths via `pathlib`; secrets and config via `os.getenv` (`ALLOWED_ORIGINS`, `DHF_DB_PATH`). `DHF_DB_PATH` resolves against the working directory.

## Integrations: built vs planned
- **Built**: ingestion of ml-samd-validator `ValidationEvidence` (`source` is `ml-samd-validator` or `manual`).
- **Planned, not built**: the capa-tracker `from_capa_closure` adapter. Verified by search: no `capa` or `from_capa_closure` string exists in `app/`, `schemas/`, `docs/`, `README.md` or the dashboard; `source` is a closed `Literal`.
- **Not ingested (documented gap)**: SaMD-Val-Kit's `ProtocolEvidence` export (its README says a consumer-side adapter is required; none exists here).
- **README claim not backed by code**: it says part11-audit-trail audit records "are consumable here as DHF evidence"; the code has no audit-record ingest path, only `ValidationEvidence`.

## Known limitations
No concurrent-write handling (last writer wins; two uploads can both be `VAL-n`), no revision history, no schema evolution, one SQLite file, no encryption at rest (README, Persistence). Not a configuration-managed record under 21 CFR 820.30(j) or IEC 62304 §8 by itself. Confidences are heuristic. Seeded demo data is synthetic.

## Regulatory framing (as used by the repo)
21 CFR 820.30 (c)(d)(f)(g)(j), IEC 62304 §5.1.1/§5.2/§5.7, ISO 14971 §7; each gap kind names its subsection and every report carries a disclaimer that the output is evidence for a human reviewer, not a release decision.
