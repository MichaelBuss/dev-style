# Code organization

## Files & exports

- **kebab-case** for all file names (`my-component.tsx`, `use-auth.ts`).
- **Named exports only** — no default exports, ever.
- **One component per file**, with its spec co-located: `my-component.tsx` + `my-component.spec.ts`.
- `.tsx` extension for any file containing JSX.
- Generated files (`routeTree.gen.ts` and friends) are never edited.

## Reuse first

Before creating a new component, hook, or utility — **search the codebase first**.

- Check existing UI primitives before building a new one.
- Check the shared utils module before writing a helper (`nonNullable`, `objectEntries`, …).
- Use native elements for accessible interaction first, then the headless library — see [`web-ui.md`](./web-ui.md#components).
- Use CVA variants to extend existing component styles — don't write one-off CSS.

## Components

- Extract reusable components; avoid one-off inline JSX.
- **Composition over prop soup** — children, slots, render props. A `disableX` boolean is a design smell; see [`philosophy/api-design.md`](./philosophy/api-design.md).
- Keep components focused and single-purpose.
- CVA + `twMerge` for variants; `class` props are only for positioning/layout — never appearance.
- Framework rules apply: on Solid, never destructure signals, use `<Show>`/`<For>`/`<Switch>` rather than `&&` chains and ternaries.

## Testing

- **Vitest**, specs co-located with the file they test.
- Every test follows **Arrange / Act / Assert**, with whitespace between the three.
- `it` descriptions are plain-English behaviour statements, not implementation details:

  ```ts
  // BAD — describes implementation
  it("calls setCount with count + 1")
  // GOOD — describes behaviour
  it("increments the counter when the button is clicked")
  ```

- Tests run as part of `pnpm check`; a PR without passing checks is not done.

## Domain docs

The vocabulary and the decisions get written down, in the repo, where agents can read them:

- **`GLOSSARY.md`** at the repo root — the glossary and nothing else. Each term: a definition plus an `_Avoid:_` list of synonyms that mean something else. Terms are added the moment they're resolved, never batched.
- **`docs/adr/`** — numbered, decision-as-title (`0008-worktree-per-ticket.md`). One decision per file, including rejected alternatives.
- Multi-context repos get a `GLOSSARY-MAP.md` pointing at one glossary per context.
- Agents use the glossary's vocabulary and flag ADR conflicts rather than silently overriding — see [`agent-operations/domain-docs.md`](./agent-operations/domain-docs.md).
