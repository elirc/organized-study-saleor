# Tooling And Build System

## Source Of Truth

- Python deps: [pyproject.toml](../../pyproject.toml#L1-L98)
- Task runner: [pyproject.toml](../../pyproject.toml#L113-L161)
- CI unit tests and linters: [.github/workflows/tests-and-linters.yml](../../.github/workflows/tests-and-linters.yml#L1-L109)
- CI E2E: [.github/workflows/e2e.yml](../../.github/workflows/e2e.yml#L1-L72)

## Practical Model

- `uv` manages environments and locked dependencies.
- `poe` provides named commands.
- `pytest` is the test runner.
- `pre-commit` and Ruff enforce code quality before review.

## Beginner-Friendly Note

In many Python repos, `pyproject.toml` is the new home for several concerns that older repos used to split across `requirements.txt`, `setup.py`, `tox.ini`, and separate tool configs.

