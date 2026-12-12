# AGENTS.md – Python (global)

## Toolchain
- Use **uv** for everything: `uv add/remove`, `uv sync`, `uv run <cmd>`, `uv lock`. Never use pip, pip-tools, poetry or manual venvs.
- Dependencies live in `pyproject.toml` only; commit `uv.lock`. Dev tools go in `[dependency-groups] dev`.
- Python `>=3.14` (`requires-python = ">=3.14"`, pin via `.python-version`).
- Lint/format with **ruff** (`uv run ruff check --fix`, `uv run ruff format`); type-check with **ty** or **mypy --strict**; test with **pytest**.

## Layout
- `src/<package>/` layout, build backend `uv_build`. Tests in `tests/` mirroring the package structure.
- Package code never lives in the repo root. No `sys.path` hacks; run via `uv run`.
- Entry points via `[project.scripts]`, not `if __name__` scripts scattered around.

## Typing
- Always annotate: all function params, return values, and class attributes. No untyped defs.
- Modern syntax: `list[int]`, `X | None`, `type` aliases, PEP 695 generics. No `typing.List/Optional/Union`.
- Avoid `Any`; if unavoidable, narrow it at the boundary. Use `Protocol`, `TypedDict`, `Literal`, `Final` where fitting.
- No bare `# type: ignore`; use a specific error code with a short reason.
- Deferred annotation evaluation is default in 3.14: no `from __future__ import annotations`, no string annotations.

## Code style
- Small, pure functions; prefer `dataclass(frozen=True, slots=True)` / `NamedTuple` over dicts for structured data.
- `pathlib.Path` instead of `os.path`; f-strings; `enum` instead of magic strings.
- Specific exceptions only; never bare `except:`. Raise with context (`raise X from err`).
- Use `logging` (module-level `logger = logging.getLogger(__name__)`), not `print`, in library code.
- Each function needs to have a doc string

## Workflow
- Before finishing: `ruff check`, `ruff format`, type checker, `pytest` must all pass.
- Add/adjust tests for every behavior change. Prefer small, deterministic unit tests; no network in tests.
- Don't add dependencies without need; prefer the stdlib.
- Never commit secrets; configuration via environment variables.
