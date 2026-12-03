# TODO — Strip unused frontend toolchain (Vite / Tailwind / npm)

Opened: 2026-12-03. Not blocking. Not a security issue.

## Why

The API is Sanctum JSON under `/api`. Vite/Tailwind/`npm` are leftover Laravel scaffolding. Dependabot keeps opening **major** npm PRs (#10 Vite, #4 laravel-vite-plugin, #2 Tailwind, #5 concurrently) that do not affect PBX runtime. Decision for now: leave those PRs unmerged — see [2026-12-03-dependabot-npm-majors-handoff.md](./2026-12-03-dependabot-npm-majors-handoff.md).

Stripping the toolchain would stop the noise and make “we don’t use Vite” true in the repo, not just in ops practice.

## What exists today

| Item | Role |
|------|------|
| `package.json` / `package-lock.json` | `vite`, `laravel-vite-plugin`, `tailwindcss`, `postcss`, `autoprefixer`, `concurrently` |
| `vite.config.js`, `tailwind.config.js`, `postcss.config.js` | Scaffold config |
| `resources/css/app.css`, `resources/js/*` | Scaffold assets |
| `resources/views/welcome.blade.php` | `@vite([...])` — only consumer |
| `routes/web.php` `/` | Returns `welcome` |
| `composer.json` `dev` script | Starts `npm run dev` via concurrently |
| `docs/installation.md` | Already: do **not** install Node/`npm` on PBX |

No `public/build` committed; PBX deploys do not run `npm`.

## Suggested approach (later)

1. Replace or remove `welcome` so `/` does not need Vite (JSON/static stub or redirect to docs/API note).
2. Drop npm frontend deps + lockfile + Vite/Tailwind/PostCSS configs + unused `resources/css`/`js` if unused after (1).
3. Trim `composer dev` so it no longer requires Node.
4. Close or cancel open Dependabot npm major PRs (#2, #4, #5, #10) after the tree no longer declares those packages.
5. Keep Composer Dependabot for PHP packages; confirm `composer audit` still clean.

## Out of scope for this TODO

- Merging Tailwind 4 / Vite 8 “as an upgrade” without a real UI need.
- Changing Sanctum / API routes.
