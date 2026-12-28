# MNCS Memory

<!-- MNCS:generated:begin -->
## Project entry

Bounded research implementation of an intelligent memory subsystem for a general reasoner: semantic questions answered with compact provenance-bearing capsules over immutable observations, canonical entities, and typed specialists.

```bash
bin/mncs-memory check
```

Declared capabilities (declarations do not establish execution health):

- `semantic-memory/0.1` — mncs-library (experimental)

Semantic sources and ownership: `.mncs/projections.json`.
<!-- MNCS:generated:end -->

[![Native Memory](https://github.com/epi13/mncs-memory/actions/workflows/ci.yml/badge.svg)](https://github.com/epi13/mncs-memory/actions/workflows/ci.yml)

## Run the frozen example

Use Gen-10 with MNCS Test, Stdlib and Actions alongside this checkout. For other layouts set `MNCS_TEST_ROOT`, `MNCS_STDLIB_ROOT` and `MNCS_ACTIONS_ROOT` to the repository roots. Run from Memory's root with a fresh state directory.

```bash
export MNCS_BIN="$(realpath "$(command -v mncs-gen10)")"
export MNCS_COMPILER_GRANT="compiler=$MNCS_BIN"
export MNCS_LIBRARY_PATH="${MNCS_STDLIB_ROOT:-../mncs-stdlib}/library"
bin/mncs-memory check --output .mncs/project-check.json --revision "$(git rev-parse HEAD)"
bin/mncs-memory benchmark --corpus corpus/adversarial.json
bin/mncs-memory --entities tests/entities.json ingest --file tests/observations.json
bin/mncs-memory verify
bin/mncs-memory query --file tests/query.json
bin/mncs-memory belief --subject entity:alice --topic ui.theme
```

The query returns `ui.theme=light mode` with confidence 95. Each invocation reopens the append-only journals in `state/`. Use `--state-dir NAME` before the command to select a separate directory. Create parent directories first. For a disposable replay experiment run

```bash
bin/mncs-memory --entities tests/entities.json replay --file tests/observations.json \
  --processor-version faulty-entity-v1 --faulty-alias operator --faulty-target entity:bob
```

This deliberately changes alias resolution. It invalidates 18 claims and recomputes 18 while preserving prior versions.

## Execution and limits

The declarative launcher dispatches to MNCS modules under `native/mncs/memory/`. The check runs four native suites and the frozen benchmark. Linux CI also compares the original journal hashes, exercises reload and replay, and checks rejection of an incomplete record. Windows CI runs the four suites and benchmark through Gen-10's run-launcher command.

Use one writer per directory. Writes sync individual journals. A crash can interrupt a batch across journals. Verify checks structure and counts, with no automatic repair or authentication. Back up journals before replay. The bounded window holds 64 observations, 64 claim identities, 256 claim versions and 1,024 specialist calls. Entity input is a JSON array up to 4,096 bytes. Keep input names within 64 bytes. Ingest accepts one observation or an array. See [migration notes](docs/RUST_RETIREMENT.md) for format changes.

The [corpus](corpus/adversarial.json) and archived runs under `artifacts/` remain frozen. The [memory model](docs/MEMORY_MODEL.md), [query model](docs/QUERY_MODEL.md) and [research roadmap](docs/ROADMAP.md) describe the broader design.
