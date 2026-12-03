# Session handoff — 2026-12-03 (Laravel JSON DoS bump)

Cleared Dependabot alert **#1** (high): Laravel DoS via crafted JSON body. Patched in **12.74.0**; locked to **12.75.0**.

Prior same day: [2026-12-03-dependabot-npm-majors-handoff.md](./2026-12-03-dependabot-npm-majors-handoff.md).

## Done

1. `composer update laravel/framework --with-dependencies` → **v12.75.0** (+ related Symfony/Carbon/etc. within ranges).
2. Floored `composer.json` `laravel/framework` to **`^12.74.0`** (was `^12.71.0`).
3. `composer audit` — **clean**.

## Verify after deploy

On any host running this tree: `composer install` (or sync vendor) so runtime is ≥ **12.74.0**. Alert UI: https://github.com/aelintra/sark65api_L12/security/dependabot/1

## Open TODOs

Unchanged — frontend strip TODO still open.
