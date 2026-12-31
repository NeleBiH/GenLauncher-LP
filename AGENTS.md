# Copilot Instructions for GenLauncher-LP

## Architecture

- Native Linux mod manager for Generals and Zero Hour.
- `src/genlauncher/core/` is headless, Qt-free logic; keep new core features there.
- `src/genlauncher/ui/` contains PySide6 widgets and background workers.
- `src/genlauncher/cli.py` shares core logic with the GUI.
- Core I/O must stay off the Qt UI thread. Use `ui/workers.py` patterns.

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for canonical setup, testing, and contribution guidance.

```bash
./run.sh
.venv/bin/python -m pytest
.venv/bin/python -m pytest tests/test_disk.py
```

- Add or update `tests/test_<module>.py` for core changes.
- Match surrounding code: `from __future__ import annotations`, type hints,
  dataclasses/enums where appropriate, `Path` objects, and module loggers.
- Use XDG paths through `Paths` and atomic settings writes in `Settings`.
- Core exceptions belong in the core module and should be caught specifically
  by CLI/UI code.

## Linking Safety

The linker can modify a game installation and is deliberately conservative:

- Record operations in `links.json` before making changes.
- Preserve game originals with `.GLR` and never overwrite files without a
  reversible backup.
- Symlink is the default; hardlink and copy strategies are supported.
- Apply mod types in this order: mods, patches, addons, executables.
- Preserve cleanup and crash recovery behavior; do not follow directory symlinks
  in recursive walks.

## Catalog and Versions

`ModType.parse()` accepts catalog mod, addon, patch, executable, and advertising
types case-insensitively. Use `version_key()` for free-text versions such as
"1.87 Public Build 2.0"; keep `legacy_version_key()` only for compatibility
logging.
