# agents-md-sync

Zero-dependency Python CLI that generates AGENTS.md, CLAUDE.md, Cursor rules, and Copilot instructions from one source file.

## Commands
```bash
python3 -m pip install -e ".[dev]"   # install
python3 -m pytest                    # run tests
agents-md-sync lint --strict         # lint this file
agents-md-sync sync                  # regenerate AGENTS.md, CLAUDE.md, .cursor/rules, .github/copilot-instructions.md
agents-md-sync check                 # must pass before committing
```

## Conventions
- Python 3.10+, standard library only. Do not add runtime dependencies.
- Pure logic lives in `src/agents_md_sync/core.py`; `cli.py` only parses arguments and prints.
- Every behavior change needs a test in `tests/`.
- Never edit the generated files by hand. Edit `.agents/instructions.md` and run `agents-md-sync sync`.

<!-- only: claude -->
## Claude Code notes
- Run `agents-md-sync check` after editing the source, before reporting the task done.
<!-- end -->
