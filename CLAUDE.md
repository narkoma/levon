# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Status

This repository is currently a stub. It contains only:

- `README.md` — a one-line placeholder (`really?`)
- `LICENSE` — Unlicense (public domain dedication)

There is no source code, no build system, no package manifest, no tests, and no CI configuration. Any architecture, language choice, tooling, or conventions are still undecided.

## Implications for Future Work

- Do not assume a language, framework, or layout. Ask the user (or check newly added files) before introducing tooling — picking, e.g., a `package.json` vs. `pyproject.toml` vs. `Cargo.toml` is a project-defining decision.
- There are no commands to run (no build, lint, test, or run targets). When the project gains tooling, this file should be updated with the real commands rather than guessed ones.
- The license is Unlicense — contributions are dedicated to the public domain. Avoid adding code under incompatible licenses without discussing with the user.
