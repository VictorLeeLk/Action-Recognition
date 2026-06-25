# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **documentation-only "awesome list"** (`README.md` plus the
small data file `UCF101_Spatial_Annotation_Corrupted_file_list`). There is **no
application, build system, dependency manifest, automated test suite, or runnable
service** — `git ls-files` returns only those two files.

Implications for future agents:

- There is nothing to install, build, lint, or test in the conventional sense.
  The startup update script is intentionally a no-op.
- "Development" here means editing Markdown. To preview the rendered result the
  way GitHub shows it, render `README.md` to HTML (e.g. `pip install markdown`
  then convert) and serve it with `python3 -m http.server`. This tooling is for
  local preview only — do **not** commit it or add it as a project dependency.
- When making content edits, keep the existing list format and verify links are
  well-formed Markdown.
