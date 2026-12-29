# Performance budgets, gates, and release builds

Covers: gzip entry budgets, admin/static/asset/extension budgets, the scripts and CI
gates that enforce them, budget policy, and release-build requirements (minify + no
public sourcemaps).

## Budget configs

**Applies to:** every app and static site when adding/removing a dependency, import,
route, component, asset, font, i18n locale, or build config. Read the repository's budget
config files and scripts as the live source of truth; they own the actual limits.

**Rule**

- Each target app has its own budget config; keep the units explicit (gzip KB for entry
  JS/CSS/HTML, asset sizes for fonts/models, per-feature chunk totals for heavy scenes,
  extension/player runtime budgets).
- Keep separate budgets where the output differs:
  - main SPA entry budget;
  - admin/variant HTML entry budget when the project produces a separate admin/variant
    build;
  - static-site budget including HTML gzip plus JS/CSS (and generated `/assets`/hashed
    output);
  - heavy-scene/asset budgets: sum **all** related chunks and assets for one feature
    (for example the scene chunk plus its engine/vendor chunk), plus font/model asset
    limits; never measure only one chunk and leave an eager vendor unbudgeted;
  - extension/player budgets: player runtime JS (scripts referenced by the player HTML
    plus the runtime script), player CSS, and total extension JS; measure from a fresh
    production build, not a stale output directory.
- New apps, static sites, and admin entries must get a budget config and a gate entry;
  otherwise they are unbudgeted.

## How measurement works

- A budget script reads built entry HTML, collects entry JS (module scripts /
  modulepreload) and CSS (stylesheets), gzips at level 9, and compares against the
  target's config. Static mode adds HTML gzip when configured. Missing budget config,
  missing built HTML, zero entry scripts, or over-limit values are failures (not skips).
- Asset budgets walk the built asset folders for the named chunk prefixes/font/model
  extensions and sum sizes.
- Extension/player budget scripts should build production output into a temp directory
  and measure that result so stale `dist` cannot mask a regression.
- A Lighthouse/performance script may run slower metric gates (FCP/LCP/SI/TBT/CLS/score)
  separately; the fast deterministic asset check belongs in local CI.

## Gates and wiring

- **Full local CI** (and staged pre-commit mode) should:
  - run shared-library build/tests, then for affected apps: typecheck, tests, main build,
    main budget check;
  - if an app has a separate admin/variant budget config: build admin/variant and run its
    budget check;
  - build and budget static sites, asset/extension/player targets;
  - run the custom-UI check for changed paths (all apps in full mode);
  - run the repository's agent-surface checks and test gate where relevant.
- A unit/integration/contract test gate can keep suites declared in one place, coverage
  floors as ratchets, and fail when a test file belongs to no suite.
- Targeted commands should exist for the budget scripts (main, admin/variant, static,
  heavy assets, extension/player) and for the custom-UI check.
- Do not bypass local CI/hooks without recording why; prefer fixing the gate failure.

## Budget policy

- Every target has a budget; storefront + admin apps have separate admin budgets; static
  and extension/player outputs have their own gates.
- Never raise a ceiling to make a change pass. First reduce/split code (lazy route or
  component, shared subpath import, drop dependency, move vendor out of entry). If a raise
  is explicitly decided, record the reason and the new headroom in the change/decision
  log; do not re-raise later without new evidence.
- Budgets measure what the user downloads first: gzip entry JS/CSS from built HTML, not
  raw disk size. Keep assets/fonts/models within asset budgets and do not move weight from
  entry into an unbudgeted eager chunk.
- Admin entries are not covered by storefront budgets; they have their own limits.
- Lazy vendors must stay lazy; any deliberately eager vendor is counted in the runtime
  budget and documented.

## Release builds: minify, no public sourcemaps

**Applies to:** every public web release — SPA main/admin, static sites, hosted player,
browser extension. Dev/test builds may keep sourcemaps.

**Rule**

- **Minified production bundles.** Vite client builds minify by default (built-in
  minifier) — do not set `build.minify: false`; keep release builds as production
  `vite build`/package build. Non-Vite builders set it explicitly, for example esbuild
  `minify: isProductionBuild` (production true, dev false).
- **No public sourcemaps.** Vite `build.sourcemap` defaults to `false` — do not set
  `sourcemap: true`, `"inline"`, or `"hidden"` in a public web build. For esbuild use
  `sourcemap: !isProductionBuild` (dev maps only) and disable maps in custom builders'
  production path. Remove any leftover `sourcemap: true` legacy config when touching that
  app.
- If error tracking genuinely needs maps, upload them to a private service from CI and
  keep them out of the public output/assets; never ship `.map` files or
  `sourceMappingURL` comments publicly.
- Release builds also go through typecheck/tests/budgets; deploy only the production
  build output, not dev output or watch output.
- Versioned/immutable extension/player releases should bump their product version and
  build production assets for the release; do not deploy a development bundle.

**Verify**

- After a production build, inspect every output directory (`dist`, admin output, static
  build, player, extension):
  ```bash
  find dist -name '*.map'
  rg -n "sourceMappingURL" dist
  ```
  Both should return nothing; check builder config for `minify`/`sourcemap` flags:
  `rg -n "minify|sourcemap" --glob '*vite.config.*' --glob '*esbuild*'`.
- Confirm entry JS/CSS is minified (no readable source formatting; gzip sizes match
  budget measurement) and run full local CI.
- Extension/player: build production, run the budget script and the extension/player
  smoke/a11y checks; verify the player intro requests no lazy vendors.

## Exceptions

- **Dev/test builds** may include sourcemaps for debugging; only public release artifacts
  must omit them. Do not copy dev flags into release config.
- **Legacy/reference frontends** excluded from the gates may still have old gaps such as
  `sourcemap: true`; treat them as gaps if that frontend is touched, not as a pattern.
  Apply this skill before shipping it.
- **Budget raises** are not exceptions by default; they require an explicit recorded
  decision with reason and headroom (see policy).
- Static-site PWA and per-app UI/asset exceptions are listed in `exceptions.md`; keep
  repo-specific exceptions in the repository's own docs.
