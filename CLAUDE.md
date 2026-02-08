# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A TypeDoc theme plugin that styles TypeDoc-generated documentation to match GitHub's design. It extends TypeDoc's `DefaultTheme` with custom CSS and a custom footer, plus sets GitHub-flavored Shiki syntax highlighting themes.

## Build & Lint Commands

- `pnpm build:lib` — compile TypeScript (outputs to `dist/`)
- `pnpm build:docs` — generate docs using the theme (requires lib to be built first)
- `pnpm build` — both of the above
- `pnpm lint:code` — run ESLint
- `pnpm lint:format` — check Prettier formatting
- `pnpm lint` — both lint checks

There are no tests in this project.

## Architecture

The plugin uses TypeDoc's plugin system. Source files are `.tsx` using TypeDoc's built-in JSX (not React — `JSX.createElement` from `typedoc`, configured in `tsconfig.json`).

- **`src/index.tsx`** — Plugin entry point. Exports `load(app)` which registers the theme and auto-selects it unless another theme is explicitly set.
- **`src/GitHubTheme.tsx`** — Extends `DefaultTheme`. Copies CSS assets on render end, injects the stylesheet via `head.end` hook, and sets Shiki highlight themes (`github-light-default` / `github-dark-default`) if not already configured.
- **`src/GitHubThemeContext.tsx`** — Extends `DefaultThemeRenderContext`. Overrides the `footer` partial.
- **`src/partials/footer.tsx`** — Custom footer showing TypeDoc + theme attribution, with support for `customFooterHtml` options.
- **`src/assets/typedoc-github-style.css`** — The CSS that styles documentation to look like GitHub.

Assets are copied from `src/assets/` (not `dist/assets/`) at render time — `GitHubTheme.tsx` resolves the path relative to `import.meta.url` back to `../src/assets/`.

## Code Style

- Prettier: single quotes, no trailing commas, 140 char line width, semicolons
- ESLint enforces consistent type imports/exports (`@typescript-eslint/consistent-type-imports`)
- Conventional commit messages
- Package manager: pnpm
