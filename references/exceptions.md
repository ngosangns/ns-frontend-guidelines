# Decided exception patterns

These are deliberate exception patterns from real front-end audits. They are acceptable
**only when documented in the repository's own guideline docs or code comments** and,
where relevant, covered by an allow entry in the custom-UI budget (a reason is required;
limits never rise). Do not copy an exception from one app to another without a reason.
Repository-specific exceptions (app names, per-app budgets, concrete allow lists) belong
in that repository's own docs/skills, not in this generic skill.

## Custom shell / map / gesture app

- An app whose shell is tied to a map, gesture engine, visual viewport, back stack, or
  compact menu may keep its own shell/page-header/modal/menu components as a documented
  exception.
- Still required from shared primitives: skip link and `<main id>`, empty/error states,
  error boundary, route fallback loading state, list/workspace skeletons, lazy dialogs,
  image lazy/decoding hints, reduced-motion easing, and device-performance entry helper.
- Skeleton shapes need explicit height classes because they have no content and collapse
  to 0 without them. Touch targets on phone/tablet are at least 40px; do not add small
  button sizes that shrink them. Bottom-anchored UI uses the bottom-dock/safe-area
  variable and subtracts dock height when clamping scrollable regions.
- PWA auto-reload stays off if the app has an offline outbox; block update while pending
  mutations exist and flush/sync first.
- Do not raise custom-UI limits; existing high counts are accepted debt, not a template.

## Legacy framework/version app

- An app on an older framework major or different UI stack keeps that stack; do not force
  a major upgrade just to align with the guideline. Use framework-appropriate shared
  states or document local equivalents; keep the editorial/design rules and gates.
- If the app uses a component system that conflicts with the main design system, never mix
  both systems in one app; apply the palette/token and accessibility rules directly.

## Static Astro / markdown site

- Static rendered HTML does not need a JS boot skeleton; the HTML paints directly. Keep
  the inline pre-paint theme script + `theme-color`, view transitions, and prefetch on
  hover.
- No service worker/PWA by default: hashed immutable assets with immutable headers and
  no-cache HTML avoids stale content and unnecessary update banners.
- Local Astro components (header/card/footer/tag/breadcrumb) may be kept instead of
  framework islands within the custom-UI budget; shared design-system CSS, tokens and
  fonts are still used. A third-party widget may get one allowed CSS bridge file mapping
  its custom properties to site tokens.
- Remote markdown images get `loading="lazy"`/`decoding="async"` via a small rehype
  plugin; remote URLs lack dimensions, so no width/height is invented. Local images use
  the framework image pipeline (responsive styles/constrained layout -> width/height/
  srcset/WebP).
- Preconnect/dns-prefetch third-party origins; disable smooth scroll/view transitions under
  reduced motion; use safe-area padding on fixed bottom nav/footer.

## Custom visual-skin / pixel / 3D scene app

- A pixel/custom visual skin is an approved visual exception for its skin styles, local
  icon set, and background scene; palette tokens still come from the shared design system
  when present. Allow the skin/scene/icon paths with reasons.
- Local woff2 fonts (including display fonts) are allowed with preloads; keep the source
  TTF only if a coverage test needs it. Font and model assets get explicit block budgets.
- Static boot uses the app's boot style; a custom loading screen shows progress; the 3D
  scene is lazy with a static fallback; `save-data` turns the scene off, touch uses low
  quality, reduced motion downgrades high to low/demand rendering, timeout/error falls
  back to the static scene.
- Wrap the app root in an error boundary outside the scene plus the scene's own error
  boundary/fallback.
- A single static landing page may skip PWA/service worker; hashed assets/fonts are
  immutable via headers.
- Heavy-scene budget measures the scene chunk **plus** its engine/vendor chunk together;
  do not exclude the engine chunk.

## Static / local-content SPA

- Local-content SPA may skip PWA/service worker, persistent data cache, and data
  skeletons for local content. Still required: static boot, route/track preload in the
  entry, shared route-fallback loading state, shared empty/error states where async work
  exists (search), error boundary, performance-class helper, and a gated budget.
- If offline reading is wanted later, add the shared PWA helper + update banner, never a
  custom worker.

## Offline / local-first data app

- Data cache belongs to the app layer (IndexedDB/Dexie with stale-while-revalidate or
  local-first store, prefix invalidation, outbox/replay); service worker caches shell/
  assets/fonts/tiles/media only and keeps `/api/**` NetworkOnly unless an explicit
  bounded runtime rule owns an immutable asset route.
- Map tiles may use bounded CacheFirst/StaleWhileRevalidate rules plus an explicit offline
  pack; keep specific rules before generic ones.
- First offline visit has nothing precached — accepted. iOS storage eviction makes offline
  best-effort.
- Update flow is prompt mode: byte-diff worker check on heartbeat/visibility/online,
  update banner, idle visible auto-apply held while editing/typing or on "Later"; block
  auto-apply while local outbox has pending writes.

## Extension / hosted player

- No PWA/service worker: extension and hosted player are immutable versioned releases.
  Versioned hosting may prefix asset paths; lazy vendor URLs must resolve relative to the
  loaded player script.
- Static loading/error/password states live in HTML; use spinner + progress bar while
  loading a replay/file. Skeleton panels are deliberately not used there.
- Keep only the hard-boot/core runtime and custom-element/panel dependencies eager; load
  optional viewers (pan/zoom for stills, object/JSON editors, format-specific seek fixes)
  and their CSS on demand. Never put lazy vendors back into `<script defer>`; a player
  intro smoke check must show zero lazy vendor requests.
- Production esbuild builds are minified and non-production sourcemaps only; extension
  and player have separate budgets built from production output.
- Popup/annotate/player are covered by axe and width-sweep tests; popup pulse uses
  reduced-motion utilities and player CSS has a reduced-motion branch.
- Vendored UI CSS, icon stylesheet, and host-wrapper styles are allow-listed with reasons.

## Image dimensions missing from contracts

- When the data contract does not carry image dimensions and CSS does not lock an aspect
  ratio, add `loading="lazy"` + `decoding="async"` only; do not invent ratios. Extend the
  contract before adding width/height to those images.

## Cross-framework / reference apps

- If an app uses a different UI framework than the shared error boundary/component
  package, a small local error boundary in that framework is acceptable for the root;
  keep it minimal and documented. Do not generalize it into copied state components.
- A legacy or reference frontend excluded from the gates may still have old gaps (for
  example forced dark theme class, no boot, empty route fallback, no state system, no
  prefetch/data cache, `build.sourcemap: true`, no axe/reflow gate). Do not copy those
  patterns; if that frontend is kept or touched, apply this skill and record remaining
  gaps.

## Cross-cutting exceptions

- **Files that cannot read web tokens** keep copies and must be changed together with the
  palette: `theme-color` meta/manifests, pre-hydration boot HTML/brand pages, email
  templates, maintenance/offline pages, embedded SDK widgets, generated splash/logo
  assets.
- **Static sites without PWA:** static/local-content sites, single landing pages,
  extensions/players — see their sections; if offline becomes a requirement, use the
  shared PWA helper + update banner.
- **Chart/canvas/3D/map colours:** map layers/routes/pins, 3D scenes, illustrations and
  drawings, annotations and company logos are allowed visual colour exceptions; UI chrome
  and text still use tokens.
- **Dev-only sourcemaps** are allowed; public release artifacts must not contain maps.
- **Test/dev tooling:** local UAT/auth uses dev-login on loopback/local hosts only; agents
  do not start dev servers on their own unless the repository allows it — use the
  repository's local-dev workflow.
