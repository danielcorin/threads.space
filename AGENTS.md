# Threads: agent notes

- **SvelteKit 3:** `#lib` imports, config in `client/vite.config.ts`, no `svelte.config.js`.
- CI runs `npm audit --audit-level=moderate` because deepmerge (GHSA-gcqx-w48m-w2h4, low, via `@sveltejs/vite-plugin-svelte`) has no patched release; revisit when the plugin drops it.
- Deploys go through the private operator repo (`~/dev/wvlen/threads`): staging, then Dan's tenant, then everyone.
- **Playwright e2e** (`client/e2e`) isn't run in CI and its global setup is broken: wrangler in `api/` picks up the root `wrangler.jsonc` unless passed `-c wrangler.toml`, and the seeded `general` channel is never created (tests should create their own). Run with `E2E_CLIENT_PORT=<free port>`; 5173 and 5199 are often taken.
- **iOS keyboard and viewport:** overlays use the `keyboard-overlay` class plus `--keyboard-viewport-height` so they end above the keyboard; `?debug=vv` shows the viewport overlay. The Simulator shows the software keyboard only for real touches; driving Mobile Safari needs a throwaway XCUITest runner, which Dan's global no-UI-tests rule forbids without asking him first. Local http dev needs a proxy that strips `Secure`/`__Host-` from the session cookie.
