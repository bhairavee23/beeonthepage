# Repository Guidelines

## Project Structure & Module Organization
This repository starts minimal; treat the layout below as canonical. Keep feature code inside `src/` (e.g., `src/pages/`, `src/components/`), shared helpers in `src/lib/`, and content data in `src/content/`. Automated tests live in `tests/` mirroring the `src/` tree (`tests/components/Button.spec.ts`). Drop static assets such as images, fonts, or downloadable PDFs inside `public/assets/`. Any developer notes, ADRs, or runbooks belong in `docs/`.

## Build, Test, and Development Commands
Run `npm install` once per clone to sync dependencies. Use `npm run dev` for the hot-reloading development server; it should watch `src/` and rebuild on save. `npm run build` must emit the production bundle into `dist/` and fail on lint/test errors. Execute `npm test` for the unit suite and `npm run lint` before pushing; wire these scripts in `package.json` so they can be reused in CI.

## Coding Style & Naming Conventions
Target Node 20 + TypeScript. Enforce 2-space indentation, single quotes, and trailing commas where valid. Prettier handles formatting (`npm run format`) and ESLint enforces rules. Name React/Vue/Svelte components with PascalCase (`HeroBanner`), internal helpers with camelCase, and filesystem entries with kebab-case (`blog-feed/author-card.ts`). Prefix feature folders with their domain (`writing/`, `gallery/`) to keep the site navigable.

## Testing Guidelines
Use Vitest together with Testing Library for DOM-heavy components. Create spec files next to their subject in `tests/featureName/*.spec.ts` and keep fixtures under `tests/fixtures/`. Every module requires at least one happy-path and one failure test, and critical formatting utilities must reach 90% line coverage (`npm run test -- --coverage`). Favor descriptive test names (`rendersDraftBadge` over `test1`) and mock network or CMS calls via MSW handlers.

## Commit & Pull Request Guidelines
The git history is clean slate; adopt Conventional Commits now (e.g., `feat: scaffold hero section`). Keep commits scoped to one concern and include screenshots or terminal output when UI or CLI behavior changes. Pull requests must describe what changed, why, how reviewers can verify (`npm run dev`, navigate to `/essays`), and reference related issues. Request at least one review, ensure CI is green, and update the changelog if the change is user-facing.

## Security & Configuration Tips
Store secrets in `.env.local`; track a redacted `.env.example` so newcomers know what to supply. Never commit API keys or CMS tokens—CI should inject them via repository secrets. When adding third-party scripts, document their purpose in `docs/security.md` and gate them behind feature flags to keep the site stable.
