# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — start the Vite dev server with HMR.
- `npm run build` — type-check via project references (`tsc -b`) then produce a production build with Vite.
- `npm run lint` — run ESLint over the repo (flat config, `eslint.config.js`).
- `npm run preview` — serve the production build locally.

There is no test runner configured in this project yet. If tests are added, prefer Vitest + React Testing Library (the standard pairing for a Vite + React app) and wire a `test` script into `package.json` rather than assuming one exists.

## Architecture

This is a minimal Vite + React 19 + TypeScript single-page app, still close to the default `create-vite` scaffold:

- `index.html` loads `src/main.tsx` as the module entry point.
- `src/main.tsx` mounts `App` into `#root` inside `StrictMode` and globally imports Bootstrap's CSS (`bootstrap/dist/css/bootstrap.min.css`) — Bootstrap classes (e.g. `list-group`, `list-group-item`) are used directly in JSX for styling instead of CSS modules or styled-components.
- `src/App.tsx` is the root component and currently only renders `ListGroup`.
- `src/components/` holds feature components (currently `ListGroup.tsx`).
- `src/Message.tsx` is a standalone demo component not currently imported anywhere — check whether it's still needed before building on top of it.
- No router, state management library, or data-fetching layer is set up yet; introduce one only when the app actually needs it rather than pre-emptively.

### TypeScript configuration

The project uses TS project references split into two configs:
- `tsconfig.app.json` — application code under `src/`, target `ES2023`, `jsx: react-jsx`, bundler module resolution.
- `tsconfig.node.json` — config-only code (`vite.config.ts`).

Both enable `verbatimModuleSyntax` (type-only imports/exports must use `import type` / `export type`) and `erasableSyntaxOnly` (restricts TS features that require non-trivial transpilation, e.g. enums and parameter properties — stick to plain interfaces/types and union literals instead). `noUnusedLocals` and `noUnusedParameters` are enabled, so unused variables/params will fail the build, not just lint.

### Linting

`eslint.config.js` uses the flat config format with `js.configs.recommended`, `tseslint.configs.recommended`, `eslint-plugin-react-hooks` (recommended rules — enforces Rules of Hooks and exhaustive-deps), and `eslint-plugin-react-refresh` (Vite-tuned, flags exports from component files that break Fast Refresh). Type-aware lint rules (`recommendedTypeChecked`/`strictTypeChecked`) are not enabled — keep that in mind since some type-unsafe patterns won't be caught by `npm run lint` alone.

## React + TypeScript conventions

Since this codebase is still small, follow these conventions as it grows:

- Write components as plain functions with an explicit `Props` interface/type for their parameters; don't use `React.FC`.
- Use `import type { ... }` for type-only imports (required by `verbatimModuleSyntax`).
- Co-locate a component's own concerns (props, small local helpers) in its file; only extract shared types/utilities once they're actually reused.
- Respect the Rules of Hooks as enforced by `eslint-plugin-react-hooks` — don't suppress `exhaustive-deps` without a specific, commented reason.
- Prefer typed props and state over `any`; there's no `strictTypeChecked` ESLint safety net here, so type correctness relies on the `tsc -b` build step and reviewer discipline.
