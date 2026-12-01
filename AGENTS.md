# Key hints for Herdr

<!-- Change with .forgejo/workflows/ci.yml: the commands and versions under Checks are its. -->

A Herdr plugin (`herdr-plugin.toml`): the popup is `key_hints.py`, a single Python file that `run` starts, and the
macOS hold card is a Swift watcher (`watcher/`) that `watcher/setup.sh` builds and installs as a LaunchAgent.

## Checks

- Before you finish, run what CI runs on every push, from the repository root; `uv` fetches the ruff and Python that
  `ci.yml` pins:

  ```bash
  uvx ruff@0.17.5 format --diff
  uvx ruff@0.17.5 check
  uv run --no-project --python 3.11 python -m unittest discover tests
  swift format lint --strict --recursive .
  ```

- On every script with a sh or bash shebang (`run`, `watcher/setup.sh`): `bash -n`, `shfmt -d -i 4 -ci -bn` and
  `shellcheck -S warning`.
- CI has no Mac, so it never compiles the watcher: after changing `watcher/main.swift`, also run
  `swiftc -swift-version 5 -typecheck watcher/main.swift`.
- `uvx ruff@0.17.5 format` and `swift format format --in-place --recursive .` fix the formatting.

## Rules

- Python 3.11 is the floor: use nothing newer, and add no dependency beyond the standard library.
- A comment is one line, or there is none.
- The README stays one screen: what it is, installing it, the hold card and its settings.
