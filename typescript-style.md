# TypeScript style

Write TypeScript **as if Matt Pocock is reviewing**.

## Escapes — none

- **No type assertions** (`as`, `!`) — ever. `as const` is the only exception.
- **No `any`** — use the proper type, or `unknown` validated with Zod.
- **No `@ts-ignore`, `@ts-expect-error`, `@ts-nocheck`.**
- **Exception, narrow:** inside a generic function body, TypeScript often can't match runtime logic to a conditional return type. `as any` on the return value there is acceptable when there is no concise alternative — the assertion stays inside the function; the signature stays honest.
- Validate at the edge with Zod; infer types from usage inside.

## Modeling

- **Prefer discriminated unions over optional props.** If a type has a `kind`-ish field that changes which other fields exist, it's a union, not a pile of optionals.
- **Prefer `type` over `interface`** by default. Exception: use `interface extends` for inheritance/composition — `A & B` has poor type-checking performance.
- **No new enums.** Use `as const` objects + derived types:

  ```ts
  const size = { xs: "EXTRA_SMALL", sm: "SMALL", md: "MEDIUM" } as const
  type Size = (typeof size)[keyof typeof size]
  ```

- **Generics meaningfully, not excessively.** Prefix parameters with `T` (`TItem`, `TValue`); keys with `Key` (`KeyItem`).
- **Object parameters** for functions with multiple arguments.
- **`Array<T>` notation**, not `T[]`.

## Style

- **Arrow functions** by default; named exports only, no default exports.
- **Early returns.**
- **Descriptive names — verbosity is okay.**
- **Immutable array methods**: `toSorted`, `toSpliced`, `toReversed` instead of in-place variants.
- kebab-case files, camelCase variables/functions, PascalCase types, ALL_CAPS constants.

## Compiler flags

The floor for every project (strict is table stakes, the rest is what actually buys safety):

```jsonc
{
  "strict": true,
  "noUncheckedIndexedAccess": true,
  "noUnusedLocals": true,
  "noUnusedParameters": true,
  "noFallthroughCasesInSwitch": true,
  "verbatimModuleSyntax": true,
  "isolatedModules": true,
  "allowImportingTsExtensions": true,
  "noEmit": true
}
```

- **Libraries add** `"isolatedDeclarations": true` and `"exactOptionalPropertyTypes": true`.
- **NoUncheckedIndexedAccess** is the big one: `arr[0]` is `T | undefined`; handle it rather than asserting it away.
- Typecheck with `tsgo` (TypeScript native preview) where the toolchain allows it; plain `tsc --noEmit` otherwise.
- `moduleResolution`: `"bundler"` for app/bundled code, `"nodenext"` for published Node packages.
