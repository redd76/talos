# CLI reference

```
talos [--version] <command> [options]
```

Every expected failure prints a one-line `Error: ...` message and exits `1`;
tracebacks only appear for genuine bugs.

**Environment name resolution.** Commands marked *inferable* accept an
environment name explicitly; when omitted, Talos walks up from the current
directory looking for a `pyproject.toml` with a `[tool.talos]` table and uses
that project's environment. If neither is available, the command errors.

---

## `talos init --maya VERSION [--env NAME]`

Declare a Talos environment in the current directory's `pyproject.toml` by
appending a `[tool.talos]` table. The file must already exist (create the
project first, e.g. `uv init --package`). The environment name defaults to the
project's `[project].name`.

```sh
cd my-anim-tools
talos init --maya 2025
```

## `talos sync`

Create (or update) the enclosing project's environment from its `[tool.talos]`
declaration and **editable-install** the project into it. Idempotent — run it
after cloning, after editing dependencies, or any time. Errors if an existing
environment with the same name targets a different Maya version.

## `talos create NAME --maya VERSION`

Create a standalone environment (not tied to any project). Scaffolds the env
directory and a uv-managed CPython matching the Maya version.

## `talos install SPEC... [--env NAME]` *(inferable)*

Install packages via `uv add`. Specs are anything uv accepts: PyPI names
(`numpy`, `requests>=2`), local paths (`./my_tool`), or git URLs
(`git+https://...`). Incompatible packages are rejected by uv's resolver with a
clear error.

## `talos remove SPEC... [--env NAME]` *(inferable)*

Remove packages via `uv remove`.

## `talos list [NAME]`

Without a name: list all environments, their Maya/Python targets, and link
status. With a name: show that environment's location and installed packages.

## `talos link [NAME] [--maya VERSION]` *(inferable)*

Write `talos_<name>.mod` into the Maya modules directory so Maya loads the
environment at startup. `--maya` overrides the environment's recorded target.

## `talos unlink [NAME] [--maya VERSION]` *(inferable)*

Delete the `.mod` file. The environment itself is untouched.

## `talos launch [NAME] [--maya VERSION] [--no-link]` *(inferable)*

Link the environment (unless `--no-link`) and start the matching Maya GUI,
detached from the terminal. Errors if the Maya executable can't be found
(set `MAYA_LOCATION` to override detection).

## `talos verify [NAME]` *(inferable)*

Import every installed top-level module under the target Maya's own `mayapy`
interpreter and report per-module pass/fail. Exits `1` if any import fails.
Requires Maya to be installed (or `MAYA_LOCATION` set).

---

## Environment variables

| Variable | Effect |
| --- | --- |
| `TALOS_HOME` | Root data directory (default `~/.talos`). Environments live in `$TALOS_HOME/envs/`. |
| `MAYA_LOCATION` | Explicit Maya install directory; overrides auto-detection for `mayapy`/`maya` lookups. |
