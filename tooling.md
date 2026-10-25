# Tooling

The default toolchain for a new project. Deviations are deliberate, not accidental.

## Version stance

Bleeding edge is fine; backwards compatibility is not a goal for most projects. Take the new major the day it matters: TypeScript 7/tsgo, oxc everything, Tailwind v4, Vite, Vitest, Zod 4, React 19 — and raise the Node floor (`>= 22`, `>= 24` where packages allow). Old-version support, compat flags, and shims accrete only when a real consumer needs them — never preemptively.

## Stack

- **TanStack first.** Router (file-based), Start, Query, Form, devtools — in React or Solid. If TanStack owns the problem, use the package; don't rebuild routing state, cache invalidation, or form state by hand. Route types are auto-generated (`routeTree.gen.ts`) — never edit generated files.
- **Zod** for runtime validation — env vars (`@t3-oss/env-core` + Zod so a missing var fails loudly at startup), API responses, form schemas, anything crossing a trust boundary.
- **Tailwind CSS v4** + **CVA** for variants + `tailwind-merge`. Component `class` props are only for positioning/layout — never appearance.
- **Vite** for bundling.
- Backend: **Drizzle ORM** + Postgres, **better-auth** where auth is needed.
- UI primitives from an accessible headless library (Kobalte on Solid) — don't rebuild dialogs and popovers.

## Lint & format

**Target setup: oxlint + oxfmt.** This is not an aspiration — `tavlen` and `speechdeck` already run it. eslint + prettier is the legacy state in older repos; new projects start on the oxc stack.

```jsonc
// package.json
{
  "scripts": {
    "lint": "oxlint --type-aware",
    "fmt": "oxfmt",
    "fmt:check": "oxfmt --check"
  },
  "devDependencies": {
    "oxlint": "^1.80.0",
    "oxlint-tsgolint": "^7.0.2001",   // type-aware rules
    "oxfmt": "^0.65.0"
  }
}
```

- **Never silence a linter.** No `eslint-disable` / `oxlint-disable` comments. Fix the root cause.

## The checks

Every repo exposes the same meta-script, and work isn't done until it's green:

```jsonc
"check": "pnpm typecheck && pnpm lint && pnpm fmt:check && pnpm test"
```

## Testing

**Vitest**. Co-located specs (`my-component.spec.ts` beside `my-component.tsx`); happy-dom where DOM is needed. See [`code-organization.md`](./code-organization.md#testing) for test style.

## Packages & releases

- **pnpm**, `packageManager` pinned in `package.json`, `"type": "module"`, `engines` set (`node >= 22` floor).
- **TypeScript 7 / tsgo** where the toolchain allows.
- **Changesets** for versioning — see [`agent-operations/release.md`](./agent-operations/release.md). `@changesets/changelog-github`, `access: "public"`, `baseBranch: main`.
- Public packages publish to **npm** (trusted publishing, OIDC, `--provenance`) and **JSR** at the same version when JSR makes sense.
