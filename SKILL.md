---
name: ns-frontend-guidelines
description: >
  Front-end guidelines for building and reviewing web apps: static boot and route
  fallbacks, skeletons and loading/empty/error/not-found states, lazy routes and imports,
  prefetch, images and fonts, caching/offline/PWA, shared UI and design tokens,
  responsive layout, accessibility, reduced motion, performance budgets and their gates,
  and release builds (minify, no public sourcemaps). Use when building or reviewing a
  front end, scaffolding a screen or web app, auditing UI/performance/accessibility, or
  touching entry HTML, build config, PWA, budgets, or release settings.
  Triggers: frontend guidelines, front-end review, UI review, web app scaffold, loading
  state, skeleton, route fallback, static boot, lazy route, lazy import, prefetch,
  images, fonts, PWA offline, service worker, shared UI, design tokens, responsive,
  reflow, accessibility, axe, reduced motion, performance budget, release build, minify,
  sourcemap.
  Vietnamese triggers: quy chuẩn giao diện, hướng dẫn frontend, review giao diện, kiểm
  tra kỹ thuật giao diện, kiểm tra giao diện, audit giao diện, sửa giao diện, dựng
  frontend, dựng giao diện, làm web app, trạng thái tải, màn hình chờ, khung xương,
  skeleton, fallback route, boot tĩnh, tải lười, lazy route, prefetch, ảnh và font,
  cache offline, PWA, UI dùng chung, token màu, responsive, co giãn, tràn màn hình,
  trợ năng, kiểm tra trợ năng, giảm chuyển động, ngân sách hiệu năng, bản phát hành,
  nén minify, sourcemap công khai.
---

# Front-end guidelines

A generic baseline for building and reviewing web apps, distilled from real audits and
fixes. Use it to add a screen, component, route, asset, PWA build, performance budget,
or release config, and to review an existing front end.

## Read the repository first

If the repository you are working in has its own guideline docs, agent instructions,
skills, budgets, shared-component APIs, or documented exceptions, **read those first**.
They override this baseline where they are more specific. Apply this skill as the
default checklist and verification frame; record any deliberate exception next to the
code or in the repository's own docs instead of silently inventing a new pattern.

## How to use

1. Identify the stack (SPA, static site, SSR, extension, player) and the repo's own
   guideline/shared packages. Read the matching reference file for the area you touch.
2. Prefer the repository's shared primitives and tokens over new local copies.
3. Run the repository's matching verification gates; do not report done on a red or
   skipped gate.
4. If a rule cannot apply, document why and keep the exception narrow.

## Core rules

| Area | Rule | Applies to | Verify | Detail |
| --- | --- | --- | --- | --- |
| Static boot | Every SPA HTML entry (main, admin, variant entries) renders a static root boot (`role=status`, `aria-live`/`aria-busy`, logo, spinner/progress) with an inline pre-paint theme script; the entry clears the boot before rendering. | SPA document entries. Static rendered pages skip JS boot but keep a pre-paint theme script. | Inspect built HTML; load with delayed JS/route chunk; no white flash or wrong theme. | [states-and-boot](references/states-and-boot.md) |
| Route fallbacks | Every lazy route/component boundary has a visible status fallback (shared loading state, app-init loading, or page-opening state); never a blank screen or empty fallback. | All router loads, admin shells, lazy dialogs/panels. | Delay the route chunk in Playwright; a visible status appears. | [states-and-boot](references/states-and-boot.md) |
| State screens | Known layout → skeleton; unknown layout → loading state; empty → empty state; missing route → not-found state; load failure → error banner with retry; render failure → error boundary. Use shared state components, not local reimplementations. | Every view/panel/dialog; async or data-backed pages on static sites too. | Delay/fail data; axe/UAT; grep for duplicate state components. | [states-and-boot](references/states-and-boot.md) |
| Lazy routes and imports | Route views are lazy; heavy components/libraries use dynamic import; optional shared modules import by subpath; heavy vendors never sit in the entry bundle. | All SPAs; heavy widgets, maps, 3D, charts, editors, plugins, dialogs, locales. | Entry budget passes; chunk graph; delayed-chunk check. | [lazy-and-prefetch](references/lazy-and-prefetch.md) |
| Prefetch and preload | Preload the first route chunk and critical data/fonts; prefetch on intent/scroll; preconnect API and third-party origins; consume prefetched data once. | First paint and known next data; static sites on hover; extension/player boot only. | Built HTML link tags; one request and consumption in network log; no eager lazy vendor. | [lazy-and-prefetch](references/lazy-and-prefetch.md) |
| Images | Content images: `alt`, `loading="lazy"`, `decoding="async"`, dimensions or locked aspect ratio; LCP image eager + `fetchpriority="high"`; responsive images where the pipeline exists. | App images, blog/docs images, markdown-generated images. | Inspect attributes; axe alt check; reflow/CLS; renderer/plugin tests. | [assets](references/assets.md) |
| Fonts | Use the shared font tokens (`font-display: swap`, local subset woff2); avoid remote font CDNs in shared-theme apps unless documented; preload only critical local fonts. | Any font/typography change; documented local-font exceptions. | Token generator/checker; font inventory test; grep remote fonts; font budget. | [assets](references/assets.md) |
| Caching, offline, PWA | Web apps that use a service worker use prompt-update mode + an update banner; precache shell/hashed assets, keep API data out of the SW by default, and revalidate shell/version files. Static/extension/player apps may be exempt. | Web SPAs that ship a service worker; data-offline apps. | Build production; inspect worker/version files and cache headers; test offline and update prompt; check update guard. | [caching-and-pwa](references/caching-and-pwa.md) |
| Shared UI and tokens | Shared components first; a component used in 2+ apps moves to the shared package; semantic token classes only; no hardcoded palette; custom-UI limits only ratchet down, allow entries need a reason. | Every UI change in a multi-app repo. | Custom-UI check; palette/contrast and behaviour tests; token generator check. | [shared-ui-and-tokens](references/shared-ui-and-tokens.md) |
| Responsive | Components use container queries; only page shells use viewport queries; tables become cards below a container threshold; `min-h-dvh`; `viewport-fit=cover` + safe-area insets; touch targets ≥40px; no sideways scroll 320–1920px. | Every page and new screen/story. | Reflow gate + local seeded stories; layout sweep on extension/player surfaces; manual checks. | [responsive-and-a11y](references/responsive-and-a11y.md) |
| Accessibility | Skip link and one `<main id>`; one `h1`; labelled icon buttons and images; native controls; dialogs own focus/Escape/return; no `user-scalable=no`; zero serious/critical axe issues. | Every user-facing surface, including admin, popup/player, static sites. | Playwright axe gate; structure/UAT checks; seeded local a11y stories; both themes. | [responsive-and-a11y](references/responsive-and-a11y.md) |
| Reduced motion and weak devices | Honour `prefers-reduced-motion`; classify device performance in the entry (root performance class); low-end/reduced-motion gets cheaper motion/paint/DPR; use the shared helper, do not copy it. | Animations, skeletons, smooth scroll, maps, 3D, charts, boot animations. | Shared/app performance tests; Playwright reduced-motion run; grep `prefers-reduced-motion` and performance classes. | [responsive-and-a11y](references/responsive-and-a11y.md) |
| Performance budgets | Every target app has a gzip entry budget; admin/static/asset/extension targets have separate budgets; budgets are enforced by deterministic scripts in full local CI/pre-commit. Never raise a ceiling silently. | Any dependency, import, route, asset, font, or build config change. | Repo budget scripts pass; missing build/budget fails; full local CI. | [budgets-and-release](references/budgets-and-release.md) |
| Release builds | Production/release JS and CSS are minified and no public sourcemaps (`dist` has no `.map`/`sourceMappingURL`); dev maps only. | Every public web release: SPAs, admin, static sites, player, extension. | Production build; `find dist -name '*.map'`; `rg sourceMappingURL dist`; inspect builder config. | [budgets-and-release](references/budgets-and-release.md) |

## Verification gates

Use the repository's own scripts; where it lacks one, add a deterministic check and wire
it into the same pipeline.

| Gate | Checks |
| --- | --- |
| Full local CI (and staged pre-commit mode) | Typecheck/tests/builds, storefront + admin + static + asset/player/extension budgets, custom-UI budget, agent-surface checks, test gate where relevant. |
| Unit/integration/contract test gate | Suites and coverage floors declared in one place; a test file outside every suite fails. |
| Budget scripts | Gzip-level-9 entry JS/CSS from built HTML; separate admin/static/asset/extension budgets; fail if the build or budget config is missing. |
| Custom-UI budget check | CSS lines, hard-coded colours, palette classes, arbitrary values, inline styles/SVG, bare controls, one-off boxes, overrides, local component copies. |
| Playwright axe + read-only UAT | Serious/critical axe = 0; structure/a11y checks (lang, one h1, img alt, named controls, no duplicate ids, no page errors); reflow 320–1920px. |
| Local seeded stories (Playwright) | Data-writing stories for protected routes, dialogs, reflow and a11y on a local stack; do not start dev servers from an agent unless the repo allows it. |
| Extension/player checks | Popup/annotate/player axe and a width sweep around content breakpoints. |
| Manual/small Playwright checks | Delay route chunk/API to see boot/fallback/state; check built release for `.map` and `sourceMappingURL`; inspect cache headers. |

## Non-negotiables

- No blank screen during boot, route-chunk load, or render error.
- No local copy of shared state components (loading/empty/error/boundary/skeleton);
  fix the shared package once instead.
- No hardcoded palette classes or hex colours in app UI; use design tokens. Allow entries
  need a reason and limits never widen.
- No budget increase without a recorded reason and headroom decision.
- No public sourcemap or unminified production bundle.
- No silent exception: record app-specific deviations in the repository's own docs and
  read them before applying this baseline.

## References

- [`references/states-and-boot.md`](references/states-and-boot.md) — static boot, route fallback, skeleton/loading/empty/error/not-found/boundary.
- [`references/lazy-and-prefetch.md`](references/lazy-and-prefetch.md) — lazy routes/imports, vendor splitting, prefetch/preload/preconnect.
- [`references/assets.md`](references/assets.md) — images and fonts.
- [`references/caching-and-pwa.md`](references/caching-and-pwa.md) — service worker, headers, offline data, update flow.
- [`references/shared-ui-and-tokens.md`](references/shared-ui-and-tokens.md) — shared components, token system, custom-UI budget.
- [`references/responsive-and-a11y.md`](references/responsive-and-a11y.md) — responsive, accessibility, reduced motion, device performance.
- [`references/budgets-and-release.md`](references/budgets-and-release.md) — performance budgets, gates, release builds.
- [`references/exceptions.md`](references/exceptions.md) — decided exception patterns to apply only when documented.
