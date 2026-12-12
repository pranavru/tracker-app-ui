# tracker-app-ui

React, TypeScript, and Vite project scaffold (2024) for a tracker interface. In its current state the application code is the Vite starter application: the tracker product functionality has not been built in this repository, and there is no live deployment.

## Current state

- `src/App.tsx` renders the default Vite + React starter page with a `useState` counter and links to the Vite and React documentation.
- `src/main.tsx` is the entry point; `src/App.css` and `src/index.css` hold the starter styles; `src/assets/` contains the React logo.
- `src/test/` contains test setup, and the repository is configured with ESLint (`.eslintrc.cjs`), Prettier, TypeScript project references (`tsconfig.json`, `tsconfig.node.json`), and `vite.config.ts`.

No tracker-specific screens, data model, routing, or API integration are present in `src/` at this time, so this README does not describe any.

## Stack

- React and TypeScript
- Vite (dev server and build)
- ESLint and Prettier
- Husky pre-commit hook (`.husky/pre-commit`) with lint-staged configuration
- GitHub Actions CI (`.github/workflows/ci.yml`)

## Tooling and CI

The CI workflow (`CI & Release`) runs on pushes and pull requests to `main` on Node.js 19.x: it installs dependencies with `npm ci`, then runs the test, lint, and build scripts when present, followed by a semantic-release step. A Husky `pre-commit` hook is configured locally.

## Running locally

```bash
npm install
npm run dev
```

Other scripts defined in `package.json` (such as build, lint, preview, and test) follow the standard Vite template; check `package.json` for the exact list before relying on them.

## Maintenance status

Scaffold-stage project from 2024; not a finished or deployed product. A previous homepage link was removed because it no longer resolved to a working deployment.
