# dev-style

How I build software, collected in one place so a new project (human- or agent-driven) can start from it instead of rediscovering it.

Segmented by kind. Each file stands alone; `AGENTS.md` is the entry point AIs should read first.

| Kind | File | What's in it |
| --- | --- | --- |
| Philosophy | [`philosophy/api-design.md`](./philosophy/api-design.md) | API design principles — from the JS Copenhagen talk *"APIs without implementation anxiety"* |
| Language | [`typescript-style.md`](./typescript-style.md) | Strict TypeScript, written as if Matt Pocock is reviewing |
| Tooling | [`tooling.md`](./tooling.md) | TanStack, oxlint + oxfmt, Changesets, pnpm, Vitest, Zod |
| Web UI | [`web-ui.md`](./web-ui.md) | Browser policy, native elements first, accessibility, Solid 2, TanStack Intent |
| Structure | [`code-organization.md`](./code-organization.md) | Files, naming, components, testing, domain docs |
| Agent ops | [`agent-operations/`](./agent-operations/) | Issue tracker, triage labels, releases, domain docs — how agents work in my repos |
| Reference | [`reference-implementations.md`](./reference-implementations.md) | Links to real, done implementations worth reading before re-solving (passkeys → `wro`, …) |

## Using it in a new project

Copy `AGENTS.md` into the new repo's root (trimmed to what applies), or point the agent at this repo and tell it which kinds matter for the task. The `agent-operations/` docs are written to be dropped into a new repo's `docs/agents/` nearly verbatim.

## Shared code — deliberately not yet

Some functionality shows up in more than one package. Today those live where they were built and get linked from [`reference-implementations.md`](./reference-implementations.md). If a piece gets copied a third time, that's the signal: move the real implementation here, publish it (Changesets, npm only — same as every other package), and have the consumers depend on it. Until then, links beat a half-extracted shared package; don't pre-extract.
