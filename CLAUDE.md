# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

Brand assets, artwork, and graphics used by `@perishdev` projects. This is an **assets-only** repository — there is no source code, build system, test suite, or package manifest. Do not invent one.

## Working in this repo

- Treat changes as content edits to binary/vector assets (SVG, PNG, etc.) and the small set of text files at the root (`README.md`, `LICENSE`, `.gitignore`).
- Before adding a new asset, check whether a comparable one already exists and follow its naming/format convention.
- Prefer vector formats (SVG) as the source of truth; export raster formats from them rather than editing rasters directly.
- Keep the README focused on *what the repo is*, not how to build it.

## Conventions

- Branches: Conventional Branch (e.g. `feat/...`, `fix/...`).
- Commits: Conventional Commits v1.0.0.
- PR titles: Conventional Pull Request action format.
