# Contributing to agents-md-sync

Thanks for helping. New targets, lint rules, and docs are all welcome. Browse the [good first issues](https://github.com/metraflaxtech-png/agents-md-sync/labels/good%20first%20issue) for a concrete starting point.

## Quick start

```bash
git clone https://github.com/metraflaxtech-png/agents-md-sync.git
cd agents-md-sync
python3 -m pip install -e ".[dev]"
python3 -m pytest
agents-md-sync lint --strict && agents-md-sync check
```

Python 3.10+ is required. The package has **no runtime dependencies**; please keep it that way.

## Project layout

```
src/agents_md_sync/core.py   # targets, only/except filtering, render, sync/check, lint rules (pure logic)
src/agents_md_sync/cli.py    # argument parsing and printing only
.agents/instructions.md      # this repo's own source of truth (AGENTS.md, CLAUDE.md, etc. are generated)
examples/demo/               # sample project; CI checks it stays in sync
tests/
```

## Adding a target (another agent's instruction file)

1. Add a `Target(key, path, label)` to `TARGETS` in `core.py`. Add special handling to `render` only if the file needs front matter.
2. Add a test in `tests/test_cli.py` that syncing with `--targets <key>` creates the file.
3. Add the file to the target table in `README.md`, then run `agents-md-sync sync` and `agents-md-sync check --root examples/demo --targets ...` as in CI.

## Adding a lint rule

1. Add a `Finding` with the next free code (`AMS0xx`) in `lint()` in `core.py`. Rules are pure functions of the source text.
2. Add a test for a case that triggers it and one that must not.
3. Document it in the lint table in `README.md`.

Do not edit generated files by hand. Edit the source and run `agents-md-sync sync`. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).
