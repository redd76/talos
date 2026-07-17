# Using Talos in your project

This guide is for tool authors: you have (or are starting) a Python package of
Maya tools and want anyone who clones it to get a working, Maya-compatible
environment with one command.

## 1. Start from a Python package

Your project needs a `pyproject.toml`. If you're starting fresh:

```sh
uv init --package my-anim-tools
cd my-anim-tools
```

Declare your runtime dependencies in `[project].dependencies` as usual — Talos
resolves them into the environment for you.

## 2. Declare the Talos environment

```sh
talos init --maya 2025
```

This appends to your `pyproject.toml`:

```toml
[tool.talos]
env = "my-anim-tools"   # defaults to your project name; --env to override
maya = "2025"
```

Commit this — it's the whole integration. Teammates need nothing else.

## 3. Sync

```sh
talos sync
```

- Creates `~/.talos/envs/my-anim-tools/` with a CPython matching Maya 2025's
  Python (3.11) if it doesn't exist.
- Editable-installs your project into it, resolving your dependencies.
- Safe to re-run any time; it's how teammates bootstrap after cloning:

```sh
git clone <your repo> && cd my-anim-tools
talos sync
talos launch
```

## 4. Develop

The install is **editable**: edit your code, restart Maya (or `talos launch`
again), and your changes are live. No re-sync needed unless your dependencies
change.

Inside the project directory, every Talos command infers the environment:

```sh
talos install numpy      # add a dependency to the env
talos verify             # import-test everything under mayapy
talos launch             # link + start Maya 2025
talos unlink             # disconnect from Maya
```

## Making your tools load in Maya

Talos makes your package **importable** inside Maya — it doesn't auto-run
anything. To add menus/shelves at startup, ship a `userSetup.py` in your own
package's script path, or have users run your entry point from the Script
Editor:

```python
import my_anim_tools
my_anim_tools.install_menu()
```

(A startup-hook convention is on the roadmap; see the README.)

## Compatibility notes

- Your package (and its dependencies) must support Python 3.11 for Maya
  2025/2026. If a dependency doesn't, `talos sync`/`install` fails at
  resolution time with uv's explanation — nothing half-installed.
- Compiled dependencies (numpy, etc.) work: the environment's interpreter
  matches Maya's Python minor version, so wheel ABIs are compatible.
- `talos verify` is the strongest check short of opening Maya: it imports every
  installed module under the real `mayapy`. Run it in code review / before
  releases. It requires a local Maya install, so it's a developer-machine step,
  not a CI default.

## Multiple projects, one machine

Each project gets its own isolated environment; linking several into the same
Maya version is fine — each contributes one `.mod` file. If two projects need
conflicting versions of a dependency, keep only one linked at a time
(`talos unlink` the other) since Maya loads a single Python process.
