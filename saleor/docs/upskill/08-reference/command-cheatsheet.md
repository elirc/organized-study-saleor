# Command Cheatsheet

| Command | Status | Evidence |
| --- | --- | --- |
| `uv sync` | Inferred | [CONTRIBUTING.md](../../CONTRIBUTING.md#L34-L43) |
| `uv run poe start` | Inferred | [CONTRIBUTING.md](../../CONTRIBUTING.md#L51-L57), [pyproject.toml](../../pyproject.toml#L123-L125) |
| `uv run poe worker` | Inferred | [CONTRIBUTING.md](../../CONTRIBUTING.md#L58-L61), [pyproject.toml](../../pyproject.toml#L126-L128) |
| `uv run poe scheduler` | Inferred | [CONTRIBUTING.md](../../CONTRIBUTING.md#L62-L68), [pyproject.toml](../../pyproject.toml#L129-L131) |
| `uv run poe migrate` | Inferred | [CONTRIBUTING.md](../../CONTRIBUTING.md#L69-L72), [pyproject.toml](../../pyproject.toml#L137-L139) |
| `uv run poe populatedb` | Inferred | [CONTRIBUTING.md](../../CONTRIBUTING.md#L73-L76), [pyproject.toml](../../pyproject.toml#L146-L154) |
| `uv run pytest --reuse-db ...` | Inferred | [pyproject.toml](../../pyproject.toml#L156-L161), [CONTRIBUTING.md](../../CONTRIBUTING.md#L175-L214) |
| `git status --short` | Verified | executed during repo inspection |
| `git describe --tags --abbrev=0` | Verified | executed during repo inspection |
| `rg --files .` | Verified | executed during repo inspection |

## Note

`uv` was not installed in this shell session, so `uv`-based commands were not executed here even though the repo clearly expects them.

