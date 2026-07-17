# Contributing to Talos

Thanks for your interest! Talos is young and small on purpose — issues and PRs
are welcome.

## Development setup

Requirements: [uv](https://docs.astral.sh/uv/getting-started/installation/).

```sh
git clone <this repo>
cd talos
uv sync            # creates .venv with dev dependencies (pytest, ruff)
uv run pytest      # run the test suite
uv run ruff check  # lint
```

To try your working copy as a real CLI:

```sh
uv tool install --force .
talos --version
```

## Ground rules

- **Zero runtime dependencies.** Talos itself must stay stdlib-only; all
  package management is delegated to the `uv` executable. The code injected
  into Maya (`userSetup.py`) must also stay pure stdlib and tiny.
- **Tests don't need Maya or the network.** uv calls are mocked via the
  `fake_uv` fixture in [tests/conftest.py](tests/conftest.py); Maya lookups are
  monkeypatched or pointed at temp dirs. Every test must pass on a machine with
  neither Maya nor internet access.
- **Expected failures are `TalosError`s** with a message written for a human at
  a terminal — no tracebacks for user mistakes.
- **User-facing changes get a CHANGELOG entry** under `[Unreleased]`
  (Keep a Changelog format).

## Adding support for a new Maya version

Add one line to `MAYA_PYTHON` in [src/talos/envs.py](src/talos/envs.py) mapping
the Maya year to its bundled Python minor version, plus a test in
`tests/test_envs.py`.

## Roadmap direction

Talos is an environment bootstrapper first. Larger ideas (startup-hook/tool
registration conventions, other DCC hosts like Blender/Houdini, an in-Maya UI)
should start as an issue for discussion before code.

## Releasing (maintainers)

1. Move `[Unreleased]` entries under a new version heading in `CHANGELOG.md`.
2. Bump `version` in `pyproject.toml` and `__version__` in `src/talos/__init__.py`.
3. Tag `vX.Y.Z` and push; users install via `uv tool install git+<repo-url>`.
