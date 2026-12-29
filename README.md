# ns-frontend-guidelines

Generic front-end guideline skill for building and reviewing web apps: boot and route
fallbacks, state screens, lazy loading and prefetch, images and fonts, caching/offline/PWA,
shared UI and tokens, responsive layout, accessibility, reduced motion, performance
budgets, release builds, and documented exception patterns.

Start at [`SKILL.md`](SKILL.md). Detailed rules and verification steps live in
[`references/`](references/).

If a repository has its own guideline docs, agent instructions, budgets, shared-component
APIs, or documented exceptions, read those first; they override this baseline where more
specific.

## Install (synca)

```bash
synca skills install https://github.com/ngosangns/ns-frontend-guidelines
```

## Contents

- `references/states-and-boot.md` — static boot, route fallbacks, skeleton/loading/empty/error/not-found states.
- `references/lazy-and-prefetch.md` — lazy routes/imports, vendor splitting, prefetch/preload/preconnect.
- `references/assets.md` — images and fonts.
- `references/caching-and-pwa.md` — service worker, headers, offline data, update flow.
- `references/shared-ui-and-tokens.md` — shared components, token system, custom-UI budget.
- `references/responsive-and-a11y.md` — responsive, accessibility, reduced motion, device performance.
- `references/budgets-and-release.md` — performance budgets, gates, release builds (minify, no public sourcemaps).
- `references/exceptions.md` — decided exception patterns.

## License

MIT — see [`LICENSE`](LICENSE).
