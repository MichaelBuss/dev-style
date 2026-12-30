# AGENTS.md

This repo is Michael's development style, collected for reuse. Read the kinds relevant to your task; don't guess at conventions that are written down here.

## Read order

1. **Any code task** → [`typescript-style.md`](./typescript-style.md) and [`tooling.md`](./tooling.md)
2. **Designing any public surface** — a component API, a hook, a package, an endpoint → [`philosophy/api-design.md`](./philosophy/api-design.md)
3. **Creating files, components, or tests** → [`code-organization.md`](./code-organization.md)
4. **Solving a known problem** (auth, passkeys, env validation, …) → check [`reference-implementations.md`](./reference-implementations.md) before writing anything new
5. **Building or changing a web UI**, or setting up a Solid app → [`web-ui.md`](./web-ui.md)
6. **Working with issues, releases, or domain docs** → [`agent-operations/`](./agent-operations/)

## The non-negotiables

If you remember nothing else:

- **TypeScript, strict, no escapes.** No `as` assertions (`as const` excepted), no `any`, no `@ts-ignore`. Validate at the edge with Zod; infer inside.
- **Never silence a linter.** No `eslint-disable` / `oxlint-disable` comments. Fix the root cause.
- **TanStack first.** Router, Query, Start, Form — use the package rather than rebuilding what it owns.
- **Resolvers over booleans.** When a library must guess, hand the consumer facts and take a small decision back — don't grow a boolean per case.
- **Changesets.** Every behavior-changing PR ships a changeset; version fields are never edited by hand.
- **Bleeding edge is fine.** Backwards compat is not a default goal — take the new major, raise the floor, break your own APIs rather than growing compat props.
- **English inside, Danish outside.** Repo and folder names, code, docs and issues are English. Text that family or Danish users see is Danish. Web addresses may be Danish, with æ → ae, ø → oe, å → aa. A Danish product name is an exception, only without æ, ø, å (`tavlen`).
- **Finish with the checks.** `typecheck && lint && fmt:check && test` before work counts as done.
