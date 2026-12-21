# AGENTS.md

**thelab-typing** provides Python 3.14+ typing utilities: `Result` types, type guards, Pydantic-backed Django API request/response validation, OpenAPI generation, and DRF renderers.

Documentation: [https://thelabnyc.gitlab.io/thelab-typing](https://thelabnyc.gitlab.io/thelab-typing)

## Commands

```bash
uv sync --all-extras                        # Install dev deps and django/drf extras
uv run python manage.py test thelabtyping   # Run unit tests
uv run mypy thelabtyping/                   # Strict mypy type checking
uv run tox                                  # Full Python/Django test matrix (see tox.ini)
prek run --all-files                        # Lint, format, isort, and upgrade checks
make docs_serve                             # Serve docs locally
make docs_build                             # Build docs
```

## Architecture

- **`thelabtyping/result.py`** — `Result[OkT, ErrT]` (`Ok`, `Err`), `@as_result`, and `do()` generator notation for functional error handling without exceptions
- **`thelabtyping/guards.py`** — `TypeIs` and `TypeGuard` helpers
- **`thelabtyping/abc.py`** — Typed Pydantic collections `ListOf[T]` and `DictOf[K, V]` (`RootModel` wrappers with sequence/mapping protocols)
- **`thelabtyping/api/`** — Type-safe Django API layer: Pydantic request/response validation (`views.py`, `requests.py`, `responses.py`, `serializers.py`), routing, pagination, resources, and OpenAPI schema generation (`openapi/`)
- **`thelabtyping/drf/`** — Django REST Framework integration (`renderers.py`)
- **`thelabtyping/tests/`** — Test suite (`thelabtyping/tests/settings/sqlite.py`)

## Conventions

- **Python 3.14+ and PEP 695 generics:** Use `[T]` / `[**P, R]` syntax and `type` statements rather than `TypeVar` / `ParamSpec`.
- **Strict mypy:** Every function, method, and test must pass the strict mypy config in `pyproject.toml`. Prefer explicit generics over `Any`.
- **`Result` for expected errors:** Return `Ok`/`Err` (or decorate with `@as_result`) instead of raising exceptions for expected failure paths.
- **100% test coverage:** Cover all lines, branches, and error paths (`[tool.coverage.run]` in `pyproject.toml`).
- **Formatting & commits:** Ruff for linting/formatting, isort with `profile = "black"` and `from_first = true`, and conventional commits (Commitizen).
