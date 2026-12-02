# Notary Memory Kit

Notary Memory Kit is a local companion toolkit for preparing governed agent-memory evidence for Notary-compatible benchmark review.

It helps evaluate, audit, and export synthetic memory evidence so governance behavior can be inspected with Notary.

## Status

This repository is an early public demo built around synthetic fixtures.
It is intended for review, experimentation, and evidence-shape discussion.

It is not packaged, released, or supported as production infrastructure.

## What It Does

- Ingests synthetic demo logs and session facts.
- Validates fact shape, confidence values, timestamps, and write-authority records.
- Reports authority-surface warnings for intentional policy violations.
- Searches local synthetic facts with a simple keyword flow.
- Exports Notary-compatible evidence JSON.
- Converts a MemPalace store into Notary evidence (see [`docs/mempalace-adapter.md`](docs/mempalace-adapter.md)).
- Runs a reproducible synthetic demo against a pinned Notary revision.

## What It Is Not

- Not a memory store.
- Not a retrieval engine.
- Not a hosted service.
- Not a production memory system.
- Not a replacement for Notary.
- Not a package-published project.

## Demo

The included demo uses synthetic scenarios only:

- `Atlas Docs Migration`
- `Beacon Launch Readiness`

```bash
scripts/run_demo.sh
```

The demo writes generated local state under ignored paths:

- `demo/*/.notary-memory-kit/`
- `out/`

By default, the demo checks out a pinned Notary revision so benchmark behavior is reproducible across local and CI runs.

## Notary Revision Pin

`scripts/run_demo.sh` currently pins Notary to:

```text
74f0ef8c153e81de530dc68a0c320f3bcc12a02d
```

This pin includes the current Notary benchmark guardrails: default-deny write-authority checks for permanent facts, the gaming-vector regression gate, lifecycle adherence scoring, cross-agent conflict scoring, poisoning-resistance scoring, confidence handling, duplicate permanent fact detection, and malformed authority records.
It is for the synthetic demo only. It keeps local and CI scoring deterministic, but it is not a compatibility promise for other Notary revisions.

To test the demo against a different Notary commit:

```bash
NOTARY_COMMIT=<commit-sha> scripts/run_demo.sh
```

To test with an existing local Notary checkout:

```bash
NOTARY_REPO=/path/to/notary NOTARY_COMMIT=<commit-sha> scripts/run_demo.sh
```

## Manual Flow

```bash
python3 -m notary_memory_kit.cli ingest demo/atlas-docs-migration
python3 -m notary_memory_kit.cli facts demo/atlas-docs-migration
python3 -m notary_memory_kit.cli search demo/atlas-docs-migration "migration target"
python3 -m notary_memory_kit.cli export demo/atlas-docs-migration --notary out/notary-evidence.json
```

## Audit

Run the public-tree audit helper against the candidate tree:

```bash
scripts/audit_public_tree.sh .
```

The helper checks for generated outputs, unsupported package claims, and private-boundary terms. It is a guardrail, not a complete security review.

CI runs this audit, Python compilation, and the synthetic demo on pushes and pull requests.

## Evidence Schema

The current demo export shape is documented in [`docs/evidence-schema.md`](docs/evidence-schema.md).

## Boundary

Use this kit as a synthetic evidence-preparation companion for Notary. Keep real memory data, private implementation details, and generated outputs out of the reviewed tree.

## Built by Digitizer

This project is built and maintained by [Digitizer](https://www.digitizer.studio/notary-proof-is-the-product/).

## License

MIT, matching the public Notary repository.
