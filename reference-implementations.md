# Reference implementations

Real code worth reading before solving the same problem again. Each entry points at a specific implementation in a specific repo — the point is to copy the *approach*, and the file list tells you exactly which files embody it.

## Passkeys (better-auth + WebAuthn) — `wro`

Full passkey authentication on TanStack Start (Solid): enrollment, sign-in with autofill, break-glass recovery via single-use organizer-issued tokens, all validated with Zod at the ceremony boundary.

- `src/server/auth.ts` — better-auth instance with `@better-auth/passkey`, Drizzle adapter, TanStack Start cookies; signup and recovery contexts travel in the passkey ceremony's `context` field, discriminated by Zod schemas; recovery tokens are consumed atomically with the passkey being added
- `src/lib/auth-client.ts` / `src/lib/use-passkey-autofill.ts` — client side, including the WebAuthn conditional-UI autofill hook
- `src/server/db/accounts.ts` + `accounts.spec.ts` — account/recovery-token data layer on Drizzle, with co-located tests
- `src/routes/recover.tsx` — the recovery route
- `src/env.ts` — `@t3-oss/env-core` + Zod env validation, the reference for every other env setup

Repo: `~/Developer/personal/wro` · github.com/MichaelBuss/wro

## Contributing an entry

An entry earns its place when the implementation is done, still true, and something you'd otherwise re-derive from scratch. Link files, not the whole repo; one line on what makes the approach worth copying.

## When a reference graduates

If the same piece gets copied into a third project, it stops being a reference and becomes a package: move the implementation here, publish via Changesets (npm + JSR), and depend on it everywhere. See the README's *Shared code* section. Until that third copy exists, links win.
