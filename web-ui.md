# Web UI

For every web UI. Worked example: `apps/web` in [`MichaelBuss/tavlen`](https://github.com/MichaelBuss/tavlen).

## Browsers

Support the newest version of each browser engine only. Do not add polyfills.

Safari and Chromium first. A feature that both ship is fine to use, even when Firefox does not have it yet, if Firefox still works with the plain fallback and no extra code (for example `appearance: base-select` falls back to a native `<select>`). Do not write or keep a second version for Firefox (human, 2026-12-31: mostly personal projects, used in Safari).

## Components

- **Native element first**, where Safari and Chromium support it: `<dialog>` + `showModal()`, `popover` + `commandfor`, `<details name>`, native radios, checkbox switches, `datetime-local`.
- **Kobalte 2 is the fallback** (on Solid), for what native elements cannot do. Import it per component.
- **Compose; do not branch.** When a control needs another form at another size (a segmented toggle on wide screens, a button with a popover on narrow ones), make two components and swap them. Do not build one component with two modes inside it.
- **Builder functions over compound components.** A builder such as `createSheet()` returns typed prop sets for real native elements, and wires ids, `commandfor` and ARIA. Add compound components only as sugar over builders, never as the only API.

## Accessibility

- WCAG 2.2 AA.
- Touch targets of at least 44 px.
- Respect reduced motion.

## Solid 2

Solid 2 differs from Solid 1 and from React.

- Before Solid work, load the `solid-js#solid-2.0` Intent skill. Docs index: [`llms.txt`](https://docs.solidjs.com/llms.txt).
- Vite uses `@solidjs/vite-plugin` (it replaces `vite-plugin-solid`). TypeScript uses `"jsx": "preserve"` and `"jsxImportSource": "@solidjs/web"`.
- Lint with `eslint-plugin-solid` as an oxlint JS plugin: spread the rules from `eslint-plugin-solid/configs/v2` and set `settings.solid.version` to `2`.
- TanStack packages: take the Solid 2 line. An npm `latest` tag can still be the Solid 1 line.
- Pin release candidates to exact versions. Record them in `docs/upgrade-notes.md`; read it before a bump and update it after.

## TanStack Intent

Intent gives agents the skills that ship inside the installed packages.

1. Add `@tanstack/intent` as an exact-pinned dev dependency, and the script `"skills": "intent list"`.
2. Set the allowlist in the root `package.json`. `workspace:@<scope>/*` is for your own packages.

   ```json
   "intent": { "skills": ["@tanstack/*", "solid-js", "@solidjs/*", "workspace:@<scope>/*"] }
   ```

3. Keep the `intent-skills` block in `AGENTS.md`: `pnpm exec intent list` before a substantial task, then `pnpm exec intent load <package>#<skill>`. Copy the block from [tavlen's `AGENTS.md`](https://github.com/MichaelBuss/tavlen/blob/main/AGENTS.md).
4. Under the block, add the pointer to Solid's `llms.txt`.
