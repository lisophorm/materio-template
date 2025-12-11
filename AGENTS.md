# Repository Guidelines

## Project Structure & Module Organization
- `src/` hosts the App Router, shared components, services, utilities, and both Socket.IO servers under `src/server/`.
- `tests/unit/`, `tests/integration/`, and `tests/e2e/` stay near the features they exercise (export/import, user ops, adapters).
- Keep onboarding, architecture, monitoring, and workflow guides in `docs/` (start at `docs/README.md`); compose helpers live in `monitoring/`, `queues/`, and `redis/`.

## Build, Test, and Development Commands
- `pnpm install` (or `npm install`) and `pnpm run postinstall` generate Prisma clients and icon CSS.
- `pnpm run dev:with-socket` launches Next.js plus the new WebSocket server; use `dev:full`, `socket`, or `dev:with-socket:monitoring[:with-redis[:with-bull]]` for legacy sockets or supporting services.
- `pnpm run build`/`next build`, `pnpm start`, `pnpm run lint[:fix]`, and `pnpm run format` handle production bundles and style checks.
- Testing entry points: `pnpm test`, `pnpm run test:unit`, `pnpm run test:integration`, `pnpm run test:coverage`, and `pnpm run test:e2e` (Playwright).

## Coding Style & Naming Conventions
- Formatting follows `.prettierrc.json`: 2 spaces, single quotes, no semicolons, 100-char print width; ESLint extends `next/core-web-vitals`, `@typescript-eslint/recommended`, and `prettier` with unused vars as errors.
- Aliases in `tsconfig.json` let you import via `@/services/`. Place React components in `src/components/`, API helpers in `src/app/api/` or `src/server/`, and name services camelCase with PascalCase components.
- Branches use `feature/`, `fix/`, `hotfix/`, or `release/`, and filenames stay descriptive (e.g., `dataSanitizationService.ts`).

## Testing Guidelines
- Vitest (`vitest.config.js`) runs unit and integration suites with `jsdom`, globals, and alias support; keep async fixtures lean and prefer `await expect` patterns when needed.
- Playwright uses `tests/e2e/` and `playwright.config.ts` projects (Chromium, Firefox, WebKit); isolate browsers via `pnpm run test:e2e --project=chromium` when debugging.
- Aim for >80% statements/lines, >75% branches, and >85% functions coverage; use `pnpm run test:coverage` and check `coverage/lcov-report/index.html` before merging.

## Commit & Pull Request Guidelines
- Follow Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, etc.) and add scopes when helpful (e.g., `fix(auth): guard session`).
- The PR template in `docs/development/development.md` expects a description, change type, testing checklist, linked issues, and screenshots or monitoring proof for UI/observability changes.
- Ensure linting, formatting, and relevant tests pass, update docs, and note security impacts on the checklist before merging.

## Security & Configuration Tips
- Copy `.env.example` to `.env` locally; never commit secrets and keep `.env` out of source control unless a sanitized key is required for handoffs.
- Restart the Docker stacks in `monitoring/`, `queues/`, or `redis/` after touching those configs so Prometheus, Grafana, or Bull match the code.
