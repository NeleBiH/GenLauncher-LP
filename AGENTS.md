# AGENTS.md: GenLauncher-LP

Instructions for AI coding agents working in this repository.

## Project

Native Linux mod manager for C&C Generals and Zero Hour. Python >= 3.12,
PySide6 GUI plus a CLI. The game itself runs through Steam/Proton.
Alpha software, GPL-3.0-or-later.

## Layout

- `src/genlauncher/core/`: headless logic. Never import PySide6 here.
- `src/genlauncher/ui/`: widgets; background threads live in `ui/workers.py`.
- `src/genlauncher/cli.py`: CLI on top of the same core.
- `tests/`: pytest.

Keep network, disk and archive work off the Qt UI thread.

## Setup and tests

```bash
python3 -m venv .venv
.venv/bin/pip install -e ".[gui,rar,dev]"
.venv/bin/python -m pytest
./run.sh               # start the GUI
./run.sh cli detect    # CLI: find the game install and report problems
```

`run.sh` does not install the `dev` extra, so pytest is missing if the venv
was created by `run.sh` alone.

## Code style

- `from __future__ import annotations`, type hints, `pathlib.Path`.
- Module-level `log = logging.getLogger(__name__)`.
- Locations come from `Paths` (XDG). Do not hardcode home directories.
- Every `Settings` field must survive a load/save round trip.
- Keep `Settings` writes atomic (temp file, then replace).
- Raise specific exceptions in core; catch them specifically in CLI/UI.

## Safety rules (read before touching linker or installer)

- Never test `link`, `unlink` or `cleanup` against a real game install.
  Use temporary directories and a temporary `Paths`.
- Link strategies: symlink (default), hardlink, copy.
- Journal every link in `links.json` before creating it.
- Never overwrite a real game file; park it as `.GLR` or report it.
- Never follow directory symlinks in recursive walks.
- Order: mods, patches, addons, executables. Later entries win.
- Keep crash recovery working: cleanup runs when a journal exists.
- Treat archives and catalog data as untrusted. Keep the path checks in
  `core/installer.py` and `core/path_safety.py`; no extraction or write may
  escape its target folder.
- A mod's own `.exe`/`.dll` files are not linked into the game folder.

## Catalog and versions

- `ModType.parse()` is case-insensitive.
- Compare free-text versions with `version_key()`;
  `legacy_version_key()` is for compatibility logging only.

## Tests

Core changes need tests in `tests/test_<module>.py`. Coverage is currently
minimal (only `test_disk.py`), so do not treat a green run as proof that
linking or installing still works.

## Pull requests

One change per PR. State how it was tested (distro, Proton version, game, mod).
See `CONTRIBUTING.md` and report security issues as described in `SECURITY.md`.
