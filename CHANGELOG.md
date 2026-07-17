# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial CLI: `create`, `install`, `remove`, `list`, `link`, `unlink`, `launch`, `verify`.
- `launch` starts the environment's target Maya version, linking it first by default.
- Project workflow: `talos init` declares an environment in a project's
  `pyproject.toml` (`[tool.talos]` table); `talos sync` reproduces the
  environment from it, editable-installing the project.
- Environment names are inferred from the enclosing Talos project when omitted.

### Changed
- `install`/`remove` now take specs positionally with the environment via
  `--env` (previously the environment name was the first positional argument).

### Known limitations
- The distribution name `talos` is taken on PyPI; a PyPI release will need a
  rename (e.g. `talos-dcc`). Install from GitHub in the meantime.
- uv-backed Talos environments pinned to the Python version of a target Maya release.
- Maya bootstrap via a generated `.mod` module file and `userSetup.py`.
- `verify` command runs an import smoke test of installed packages under `mayapy`.

[Unreleased]: https://github.com/talos-dcc/talos/commits/main
