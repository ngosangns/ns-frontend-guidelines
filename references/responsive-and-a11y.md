# Responsive layout, accessibility, reduced motion, weak devices

Covers: responsive/reflow rules, accessibility contract and axe gates, reduced motion,
and device-performance classification.

## Responsive

**Applies to:** every page, panel, table, dialog, and new screen/story on web and
mobile-sized viewports; all apps including admin, static sites, extension popup/player.

**Rule**

- Components respond to their own container (`@container`, container query units/rem)
  using the content's minimum width; only page shells ask the viewport. Do not add
  device-named breakpoints for component layout without checking container behaviour
  first.
- Provide/use a responsive card-table component for record lists with status, amount, or
  actions: below a container threshold (small/medium/large, in rem), rows become cards
  (title/status first, other columns as name/value lines, amount/actions last). It must
  set explicit table roles because flex layouts lose semantics; support sorting and
  test ids; an empty list renders the app's empty state. Use for records, not numeric
  grids/matrices.
- App-specific table alternatives are allowed with a reason: keep a stock table in an
  `overflow-x-auto` region with `role="region"`, accessible name, `tabindex="0"`, sticky
  end action column; or switch admin tables to cards under a container threshold.
  Collapse side panels to drawers when the content minimum width no longer fits. Use
  content-driven shell breakpoints (phone/tablet/desktop by width and height where
  needed), not a coincidental design-system breakpoint such as `lg`.
- Use `min-h-dvh`, never `min-h-screen`.
- Safe areas: `<meta name="viewport" content="width=device-width, initial-scale=1.0,
  viewport-fit=cover">`; use safe-area utilities (`pb-safe-b`, bottom-dock, safe-area
  inset variables) for fixed bottom nav/footer/action bars. Shared dialogs handle dialog
  safe area with a native fallback.
- Short screens / on-screen keyboard: use shared `createShortScreen` and
  `createKeyboardOpen` helpers if present; under short heights headers/action bars/
  sticky headers stop sticking; bottom bars hide while a text field has focus and the
  on-screen keyboard is open; dialog frames let the whole dialog scroll on very short
  screens. Never let a sticky bar or dialog header hide the focused input. Inputs keep
  16px font size under mobile breakpoints so iOS does not zoom.
- Touch targets: phone/tablet controls at least 40px (44px where possible for map
  controls). Do not add small button sizes that shrink touch targets; if the design
  system's default button is 36px on desktop, raise it on touch shells.
- Long labels wrap rather than truncate/hide: tab links use `h-auto` and a wrapping span
  (`wrap-anywhere`), phone bar labels wrap; use `min-w-0` on flex/grid children. No
  horizontal page scroll at any width.
- Verify layout changes via the reflow gate (320–1920px) and add new screens to the
  app's reflow story.

**Verify**

- Playwright reflow check at widths 320/360/400/480/600/767/768/1024/1280/1920 for static
  and SPA pages; it reports sideways overflow, squeezed text, obscured buttons, and
  overlapping controls.
- Seeded local UAT stories with long data for protected screens and dialogs; add new
  screens there.
- Static-site smoke checks no sideways scroll on content pages; extension/player
  responsive sweep across widths derived from content breakpoints.
- Manual: test 320px, landscape, short viewport, on-screen keyboard and dark mode; no
  clipped or overlapping controls.

## Accessibility

**Applies to:** every user-facing surface — main apps/admin, static sites, extension
popup/annotate, hosted player, dialogs, forms, charts, protected/local routes.

**Rule (accessibility contract)**

- A skip link mounted once in the root layout before header/nav, with a locale label and
  a `targetId` when the page's main id differs. Exactly one `<main id>` per page; child
  views render `<div>` inside the layout's main, never a nested `<main>`.
- Each view has exactly one `h1` (use `sr-only` if the design hides it); heading levels
  do not skip.
- Two or more `<nav>` on a page need distinct accessible names (`aria-label`).
- Icon-only buttons/links need `aria-label` and a `title` tooltip; images need `alt`
  (empty for decorative); controls must have visible or accessible names.
- Do not use `<div>`/`<span>` with `onClick` without role/tabIndex/keyboard handling; use
  `<button>`/`<a>`. Single-select uses `radiogroup`/`radio` with arrow keys, not
  `listbox`/`option` on buttons.
- Dialogs use the shared dialog (focus trap, labelledby/title or required `ariaLabel`,
  Escape, backdrop, focus return). Do not add extra Escape/focus handlers or build a
  second dialog; popups portal into the open dialog. Menus stay modal for Escape focus
  return.
- Inputs: shared inputs wire `<label for>`, error `role="alert"`, `aria-describedby`, and
  `aria-invalid`; raw inputs replicate all links. Native date/local-datetime inputs are
  the shared date control. A shared file picker replaces visible raw file inputs.
- No `user-scalable=no` / `maximum-scale=1` in viewport meta. Keep 16px mobile input font
  size; avoid iOS zoom.
- Loading/status regions use `role="status"`/`aria-busy`/`aria-live`; errors use
  `role="alert"`; decorative skeleton shapes hidden from AT; live regions do not steal
  focus.
- Contrast follows the palette test (4.5:1 text, 3:1 UI/focus/chart) in light and dark;
  charts redraw on theme change. Both themes must pass axe.
- Protected-route test auth uses dev-login on loopback/local hosts only, never production
  credentials; do not seed production sessions.

**Verify**

- Playwright + axe serious/critical must be 0 on public routes; override base URLs for
  local runs. If a local dev server returns blank + `504 Outdated Optimize Dep`, restart
  the dev service rather than editing around it.
- Structure checks: `html[lang]` non-empty, one `h1`, no missing `img alt`, no unnamed
  visible controls, no duplicate ids, no page/console errors/HTTP failures on landing and
  admin/static pages.
- Seeded local UAT a11y stories for protected routes and dialogs; add new routes/surfaces
  to an axe/UAT/a11y story.
- Smoke-check every static content page has one `main h1`, no console errors, no sideways
  scroll.
- Extension/player: build then run axe on popup, annotate, and player surfaces.
- Zero serious/critical violations; fix, do not waive.

## Reduced motion and weak devices

**Applies to:** boot/loading animations, skeletons, route/view transitions, smooth
scroll, maps, 3D/canvas scenes, charts, popup/overlay animation, and any app on low-end
devices. Both reduced motion and weak-device classification are mandatory where the UI
animates or paints expensively.

**Rule**

- Honour `prefers-reduced-motion: reduce` in CSS (`@media` / Tailwind `motion-safe:` /
  `motion-reduce:`) and JS:
  - skeleton animation stops via the shared skeleton helper;
  - boot spinner/bar animation stops;
  - smooth scroll/view transitions only under `motion-safe:` and disabled by a global
    reduced-motion rule;
  - map/canvas camera easing uses duration 0 when reduced;
  - 3D/scene apps downgrade quality for reduced motion and use demand rendering instead
    of continuous animation; touch → low quality; `save-data` → scene off with a static
    fallback; timeout/error → static fallback;
  - popup/player pulses/animations use reduced-motion utilities and a player CSS branch.
- Shared device-performance helper in the app entry: classify low/average/high, set a
  root class/data attribute (`perf-low`/`perf-average`/`perf-high` or repo equivalent):
  - `low` when `prefers-reduced-motion`, ≤2 logical cores, or ≤2 GB device memory;
  - `average` when ≤5 cores or ≤4 GB;
  - `high` otherwise;
  - expose helpers for "reduce expensive motion", "use light chart paint", cached class
    and cache reset. Keep one shared implementation in the UI/core package; apps either
    call it or re-export it, never copy it.
- Use the low-performance class for expensive work: disable 3D auto-rotate, lower canvas
  DPR to 1, reduce worker/orbit motion and map easing, use light chart paint, avoid heavy
  paints/animations.
- Do not create a new local performance utility or copy device-performance code.

**Verify**

- Shared and app device-performance tests pass; shared UI package tests pass.
- Browser/Playwright with reduced motion (`reducedMotion: "reduce"` or devtools
  emulation): root low-performance state is set; skeleton/boot/scroll/map/3D animations
  are still/instant; layout and axe still pass.
- Simulate low hardware (`navigator.hardwareConcurrency`, `navigator.deviceMemory`) via
  init script where available; check root performance class and chart/DPR/orbit
  behaviour.
- Grep changed app code for `prefers-reduced-motion` and the performance class; re-run
  reflow/UAT/axe after motion changes.
- Check asset budgets for any heavy scene/chunk changes (see `budgets-and-release.md`).
