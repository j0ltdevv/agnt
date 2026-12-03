# AGNT

Autonomous security agent: takes a natural-language mission and target, maps them to capabilities, picks tools from a qualified open-source pool, runs them inside a `bwrap` sandbox with fail-closed OPA policies, correlates findings across tools, and generates a report.

Architecture: `Source -> Tool -> Provider -> Execution`. The runtime only reads `capabilities.yaml`; the pool is a derived view.

## Running the Console

```bash
./lancer.sh        # venv + engine API + console at http://127.0.0.1:8141
```

The UI lives in `PHASE3/interface/` and is served directly by the API (same origin, no build step, no Node required). Mission briefs render as printed sheets and outputs render on a monochrome CRT view (amber, green, white phosphor). Visual specs are defined in [`DESIGN.md`](DESIGN.md).

- If required tools are not installed, a run returns a **named refusal** (expected behavior, not a bug). To install the full toolset: `bash PHASE3/bootstrap.sh` (~3.7 GB).
- Without a running API, the page still loads in **MOCKUP** mode by replaying `donnees_exemple.json` (labeled clearly as mockup data, never as live results).

## Structure

- `PHASE3/slice/`: core engine (pipeline, registry, `bwrap` sandbox, OPA policies, extraction, clustering, reporting)
- `PHASE3/interface/`: web console (`api.py` for canonical routes and HTML, `app.js` for tested wiring, `console.js` for UI styling)
- `PHASE3/`: test suites (`test_*.py`), fixtures (`testrepo*`), harnesses, dogfooding
- `PHASE1/`: tool pool (catalog, triage, provider sheets, backlog)
- `docs/coordination/PROJECT_STATE.md`: current state and coordination source of truth
- `docs/archive/`: dated strategy notes and session prompts
- `archive/`: retired frontends and third-party prototypes kept for reference

## Prerequisites

```bash
python3-venv                           # Node/npm are optional
bash PHASE3/bootstrap.sh               # bwrap + OPA + pinned tools with verified checksums (~3.7 GB)
bash PHASE3/reconstruire_fixtures.sh   # rebuilds git history for gitleaks fixtures
```

Reference baseline: 2 GB RAM is sufficient.

## Notes

- `testrepo*` fixtures contain **intentional fake secrets** for testing. Do not "fix" or reuse them.
- Private/internal project; no license granted at this stage.
