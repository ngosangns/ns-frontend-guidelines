# Static boot, route fallbacks, and state screens

Covers: first paint before JS, lazy-route fallback, skeleton, loading, empty, load error,
render error, not-found.

## Static boot

**Applies to:** every SPA document entry — main entry, admin or variant HTML entries,
and any standalone SPA document. Static HTML-only pages and extension/player pages that
show a loading state do the equivalent directly in HTML.

**Rule**

- Put static markup inside the root element so something paints before the entry JS
  loads: logo (`width`/`height`), spinner or progress bar, optional app name/kicker.
- Mark the region for assistive technology: `role="status"`, `aria-live="polite"`,
  `aria-busy="true"`, and an accessible name (visible text or `aria-label`).
- Run the theme bootstrap inline in `<head>` before paint: read the app's storage key
  and system preference, set the dark class and `data-theme` on `<html>`, and catch
  storage errors. Never render dark markup by default and flip to light after hydration.
- Stop boot animation under `prefers-reduced-motion: reduce`.
- The entry clears the boot before rendering: `replaceChildren()`, `textContent = ""`,
  or a CSS rule that hides the boot once app content exists. Never leave visible boot
  markup alongside the app.
- Do the pre-render setup in a deliberate order where applicable: apply the
  performance-class helper, register PWA install listeners, run native shell hooks, then
  clear the root and render.
- Admin and secondary HTML entries get the same static boot and theme script as the main
  entry; a lazy admin route must not paint blank either.
- Static-rendered pages (for example Astro output) do not need a JS boot skeleton because
  the HTML already contains content; they still run the pre-paint theme script and set
  `theme-color` before paint.
- Extension/player/static HTML entries keep static loading and error states
  (`role="alert"` where appropriate) in HTML so the user sees state before JS boots.

**Verify**

- Build every HTML entry (main, admin/variant) and inspect built HTML for boot markup +
  theme script.
- Load the built page with the entry script or route chunk delayed (Playwright route
  interception); the boot/status is visible, not a blank page, and disappears on render.
- Do a delayed-chunk check whenever you change entry HTML or router fallback; unit/build
  tests alone do not catch a white-screen timing bug.

## Route fallbacks

**Applies to:** every router loading/Suspense boundary around lazy route content,
including main and admin shells and lazy dialogs/panels.

**Rule**

- Every lazy route boundary has a visible status fallback: a shared loading state for a
  page/section, an app-init loading screen while session/init is unresolved, or a
  page-opening state. Use a shared state component, not a bare unlabeled spinner.
- Never render a loading boundary without a fallback, and never render a layout shell
  whose main area is empty while the route chunk is pending.
- Fallback components are shared; do not introduce a local loading component.

**Verify**

- Use Playwright to delay the lazy chunk request for the first route and a later route;
  confirm a visible `role="status"` (or equivalent) loading message appears.
- Grep router files for lazy-route `Loading`/Suspense boundaries without a fallback and
  for lazy routes outside a loading boundary.
- Typecheck/build; smoke-test static builds that have no router.

## State screens

**Applies to:** every async or data-backed screen, panel, or dialog; route-level states
on SPAs; error/empty paths on static and local-content sites where data can fail or be
empty. Local-content sites do not need data skeletons but still need route fallback and
empty/error states where async work exists.

### Choose the right state

| Situation | Component / behaviour | Notes |
| --- | --- | --- |
| Layout is known (list, card grid, dashboard, detail) and data is loading | Shared skeleton components (`skeleton`, list skeleton, card skeleton, base skeleton) | Prefer skeleton over spinner when the final layout is known. Keep explicit height classes on skeleton shapes because skeleton has no content and collapses to 0. |
| Layout is unknown or secondary wait | Shared loading state or app-init loading screen | One shared loading-state implementation belongs in the shared UI package; never copy a local version into an app. |
| Loaded successfully but there is no data | Shared empty-state component | Title/description/icon/action; do not leave a bare `<p>` or one-off alert div on a main screen. |
| Route/resource does not exist | Shared not-found state or empty state | A 404 view must still expose one `h1` (use `sr-only` if the design hides it). |
| Data load failed (network/API) | Shared error banner with message and retry | `role="alert"`; explain the failure and offer retry. Do not use empty state for a failed load. |
| Render error in a UI subtree | Shared error boundary | Place at the root and per risky feature (e.g. a 3D/scene widget). Pass app error text via an error-description prop/callback; do not create per-app wrapper files. The default reset may reload the page deliberately; only pass `reloadOnReset={false}` when local reset is safe. |
| Button/submit pending | Disabled/busy + `aria-busy`/status text | Use existing shared button primitives; do not leave the user without feedback. |

### Accessibility of loading states

- Loading container: `role="status"`, `aria-busy="true"`, and an `aria-label` or visible
  message (list/card skeleton components already do this).
- Purely decorative skeleton shapes inside a labelled container must be hidden
  (`aria-hidden="true"` / presentation role on the inner shape). Do not mark the whole
  meaningful loading region hidden — a screen reader then receives nothing.
- Skeleton motion respects `prefers-reduced-motion` via the shared skeleton helper; do
  not add a local shimmer animation.
- Shared loading states and app-init loading screens are status/live regions; keep the
  message user-readable.
- Shared error banners are alerts (`role="alert"`); the shared error boundary fallback
  uses the same alert pattern.

**Verify**

- Delay or fail the data request in Playwright: skeleton → data, empty → empty state,
  error → error banner with retry; button busy state is perceivable.
- Run the repo's axe gate (`serious`/`critical` = 0) and structure/UAT checks.
- Run seeded local UAT stories for protected screens/data where available.
- Grep for duplicate local state components before review: local error boundary,
  loading-state, empty-state, error-banner files.
- Check dark mode and reduced motion for skeleton and boot (no animation).

## Exceptions (see also `exceptions.md`)

- **Extension/hosted player/file loaders:** static HTML loading/error states with
  spinner + progress bar are the intended pattern while loading a file or replay; skeleton
  panels are deliberately not used there.
- **Static/local content sites:** no data skeleton for local content; still use shared
  loading/empty/error states where async work exists (route fallback, search, error
  boundaries).
- **Apps with custom shell components (e.g. map/gesture shells):** the shell can stay
  app-local, but route fallback, empty/error states, skeletons and error boundaries use
  shared components.
- **Custom visual-skin/scene apps:** a custom loading screen and fallback scene are
  acceptable equivalents of loading/fallback when the skin requires it; still wrap the
  app root in an error boundary outside the scene.
- **Cross-framework shared boundary:** if an app uses a different UI framework than the
  shared error boundary, a small local boundary in that framework is acceptable; keep it
  minimal and documented.
