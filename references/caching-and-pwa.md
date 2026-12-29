# Caching, offline data, and PWA

Covers: service-worker setup and update flow, precache/runtime cache, response headers,
app-level offline data, and static/extension exemptions.

## When PWA applies

- **Web apps that need shell/offline support** use one shared PWA stack: a shared
  service-worker config helper (Workbox `prompt` mode), a shared registration helper on
  the client, and a shared update banner.
- **Usually not applied:** admin-only bundles, native/capacitor builds, and dev servers.
  A shared PWA helper should return no worker on native builds and emit a kill-switch
  worker for development builds so an old worker cannot serve stale content.
- **Deliberately exempt when documented:** static/local-content sites, extensions, and
  hosted players (see exceptions).

## Service worker

**Rule**

- Use the repo's shared PWA helper/config; do not hand-write a service worker from
  scratch. Register through the shared client helper in the app root and render the
  shared update banner once. If a virtual PWA-register module fails to resolve with your
  bundler version, use the workbox-window API directly through the shared wrapper.
- Mode is `registerType: "prompt"` with automatic inject-register disabled. Never
  `autoUpdate`: a new worker waits until the user accepts reload.
- The helper generates precache entries for the produced build (app shell/assets, except
  a version/build-id file), maps `index.html` to `/` as the precache root, sets
  `navigateFallback: "/"` with a denylist for API paths, `/.well-known/`, and file-like
  paths, cleans old caches, claims clients, and caps precache file size. Keep app options
  merged (`includeAssets`, manifest, glob patterns/ignores, runtime caching).
- Emit a version/build-id JSON file per build; never precache it and serve it
  `NetworkOnly` (`no-store`). Build-time defines expose the same build id and PWA-enabled
  flag to the client.
- Runtime caching rules must be explicit and ordered before generic rules:
  - default `/api/**` is `NetworkOnly` — do not let the SW cache normal API data; the app
    data layer owns data (below), avoiding two sources of truth;
  - immutable media/tiles/heavy assets may use `CacheFirst`/`StaleWhileRevalidate` with
    bounded `expiration` (`maxEntries`, `maxAgeSeconds`, `purgeOnQuotaError`) and
    `cacheableResponse: { statuses: [0, 200] }`;
  - put specific routes (versioned tiles, uploaded media, heavy 3D/design/model assets)
    before generic API rules.
- Keep response headers correct:
  - content-hashed assets (`/assets/*` or `/_astro/*`): `public, max-age=31536000,
    immutable`; ensure build hashes filenames under that path;
  - `/`, `index.html`, admin HTML, `sw.js`, `manifest.webmanifest` (and push worker if
    any): `no-cache` (revalidate every time);
  - version/build-id JSON: `no-store`;
  - static sites keep HTML/pagefind no-cache and hashed assets/fonts immutable.

## Update flow

**Rule**

- The shared registration helper detects a new build by worker byte-diff on a heartbeat
  (for example hourly), on tab visibility, and when the network returns. A waiting worker
  triggers the update banner; "Update" applies the update and reloads once controlled;
  "Later" holds the current visit.
- Default behaviour may auto-apply on an idle visible tab, held while the user is typing
  in a text field or after "Later", and retried after focus moves to a non-editing
  target. The update banner is positioned with the app's bottom-dock/safe-area variable
  so it clears the mobile safe area.
- Apps with unsynced local writes must disable automatic reload and block updates while
  the outbox has pending mutations; flush/sync first, then apply. Do not copy default
  idle auto-reload onto an app with unsynced writes without that guard.
- Update-check failure while offline is ignored and retried on the next heartbeat.

## Offline/app data

**Applies when:** the product needs offline reading/editing or explicitly caches heavy
immutable assets. Not every app needs a persistent data cache.

**Rule**

- Store app data in the app's data layer, not in the service worker:
  - a local database (IndexedDB/Dexie) with stale-while-revalidate cache, prefix
    invalidation, and an outbox/replay queue for writes; or
  - a local-first store with outbox and explicit sync/write locks for writes; maps may
    add an explicit offline pack in addition to cached tiles.
- Service-worker runtime cache is for shell/assets/fonts/tiles/media above, not for API
  JSON that the app cache already owns.
- First visit while offline has nothing precached — accepted. Cached storage can be
  evicted by the browser (especially iOS); treat offline as best-effort.
- Keep stale-while-revalidate only where stale data is safe; never cache the version
  beacon; keep old-data compatibility in mind.

**Verify**

- Build production and confirm the service worker, version/build-id file, and manifest
  exist; serve built output (not dev) and check the worker registers only when the PWA
  flag is present and the build is not native.
- Test offline reload after first visit (precached shell works); test update: rebuild,
  serve, wait for waiting state → update banner appears; "Update" reloads to new build;
  "Later"/editing holds. Check pending-outbox block if the app has offline writes.
- Inspect `_headers` in source and deployed headers; run the repo's deploy smoke check if
  it verifies shell, entry script, cache headers, and deep-route fallback.
- Run full local CI/build/typecheck; check no API route is cached implicitly in Cache
  Storage unless an explicit runtime rule owns it.

## Exceptions (see also `exceptions.md`)

- **Static/local-content sites:** no service worker; hashed immutable assets plus
  `_headers`, no API data; avoids stale content and unnecessary update banners. If
  offline becomes a requirement, add the shared PWA helper + update banner; never write
  a new custom worker.
- **Extensions and hosted players:** versioned/immutable releases, no PWA; optional
  vendors lazy-load separately (see `lazy-and-prefetch.md`).
- **Admin bundles:** no service worker; keep admin HTML/header no-cache; admin budgets are
  separate (see `budgets-and-release.md`).
- **Apps with network-dependent data:** may use PWA shell/asset cache only; no persistent
  API cache is accepted when project data depends on network. In-memory prefetch only is
  also acceptable; add an app-level cache if offline data becomes a requirement, not via
  SW API caching.
