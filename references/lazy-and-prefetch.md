# Lazy routes, lazy imports, and prefetch

Covers: route splitting, heavy component/library splitting, subpath imports, first-route
preload, data/asset prefetch, preconnect, and eager-vs-lazy vendor splits.

## Lazy routes and imports

**Applies to:** every SPA route (main and admin/variant apps), heavy components and
libraries, and static/extension entries that load optional vendors. Not every widget
needs to be lazy, but heavy or optional code must not sit in the entry bundle.

**Rule**

- Every route view is route-level lazy (`lazy(() => import("./view"))` or the framework
  equivalent). Admin routes are lazy too; do not bundle admin pages into the public
  entry.
- Lazy-load heavy or optional components and libraries: dialogs/panels, 3D/model
  viewers, lightboxes, maps, chart libraries, editors, markdown libs, plugin runtimes,
  non-default i18n locales, consent/auth-kit subpaths, PWA install dialogs.
- Split large vendors into their own chunks (for example a 3D engine or map engine)
  rather than growing the entry.
- Import optional shared modules by **subpath**, not through a barrel, so the optional
  component's behaviour library does not enter the entry. Subpaths must be declared in
  the shared package exports; do not add optional components to the barrel just for
  convenience (it pulls heavy dependencies into the entry and can break Node tests that
  import the barrel in a non-browser environment).
- Avoid barrel imports for large libraries; import directly from the module you need.
- Every lazy boundary has a visible fallback (see `states-and-boot.md`).

**Verify**

- Build and inspect the entry JS/CSS and chunk list; the budget gate must pass.
- Delay a lazy route chunk in Playwright and confirm the fallback appears (not blank).
- Check lazy imports in router/component files (`lazy(`, dynamic `import(`).
- For a new shared subpath: app tests (including Node tests), typecheck and build.

## Prefetch, preload, preconnect

**Applies to:** SPA first paint and known next data/route; static sites with hover
navigation; extension/player boot assets. Prefetching must not increase entry JS/CSS or
fire duplicate requests. Dev builds must not point at production API domains.

**Rule**

- Preload the first route's chunk before/alongside auth: map pathname to a dynamic view
  import in the entry, or call the router's `preload()` for the first route; preload the
  track/content for local-content apps. Fire-and-forget with error handling so a failed
  preload never blocks render. Skip auth-dependent preloads when there is no remembered
  session.
- Prefetch API data for the first screen:
  - a Vite/dev-server plugin can emit `preconnect` to the API origin and `preload`
    `as="fetch"` with `crossorigin="use-credentials"` in production builds only;
  - prefetch the first screen's data in the entry (e.g. products/categories or session
    bootstrap), scoped to routes that actually need it and skipped on login/account/blog/
    static pages;
  - consume in-memory prefetch once so the first view does not re-fetch the same data;
  - for feeds/exams, prefetch the next page on intent/scroll (e.g. large `rootMargin` or
    an explicit `prefetchBelow` helper) and keep it bounded.
- Prefetch routes/data on user intent:
  - static sites with view transitions can enable `prefetch` on hover for all internal
    links and preconnect/dns-prefetch third-party origins before their scripts load;
  - 3D/scene apps can prefetch the lazy scene import after shell boot when device quality
    allows, and preload only the critical woff2 fonts;
  - extension/player entries preload only the boot-critical font/script.
- Keep preloads narrow: first route chunk, critical data, critical font/script, API/
  third-party preconnect. Do not preload every route or every font.
- Prefetch is an optimisation, not a correctness dependency: the app must render
  correctly when prefetch is skipped, fails, or is blocked.
- Prefetch must respect credentials/origins: local dev must not hit production API
  domains, and cross-origin API preload must use the same credentials mode as the API
  client.

### Eager-vs-lazy vendor split (extensions/players)

- Keep only the hard-boot/runtime core and any web component/custom element a shell
  needs eager (`defer`/prepared before the player starts).
- Load optional vendors on demand: pan/zoom only for still images, object/JSON viewers
  and their CSS only when those features open, format-specific seek helpers only when
  needed. Resolve lazy vendor URLs relative to the already-loaded player script so
  version-prefixed hosting works.
- Do not move lazy vendors back into `<script defer>` in the HTML shell. The intro must
  not request them.
- Preload only the boot-critical icon font/script, not the optional vendor set.

**Verify**

- Production build: inspect generated HTML for `preconnect`/`preload` links and expected
  API/font URLs; dev build must not contain production API absolute domains.
- Playwright network: first route chunk and first data request occur once, and the
  prefetched result is consumed (no duplicate request).
- Budget gate passes (prefetch/preload must not grow the entry beyond budget).
- Built extension/player intro requests no lazy vendors; opening still/JSON/object
  features requests the corresponding vendor only.
- Static site build: prefetch links/behaviour present; preconnect to third-party origin.

## Exceptions (see also `exceptions.md`)

- Apps on a different framework/version keep their framework-appropriate router and
  shared components; do not force a new major just to match another app.
- If an app uses a different framework than the main shared UI package, its lazy and
  prefetch patterns may differ, but the rules above apply to its own entry and chunks.
- Static/local-content sites without a service worker can still prefetch; prefetch does
  not imply PWA.
- Extension/player apps keep only the documented eager vendors; everything else is lazy.
