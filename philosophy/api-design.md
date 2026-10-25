# API design philosophy

> When implementation is cheap, the bottleneck is the contract other people have to live with. **Design the API as the product.**

Source: *"APIs without implementation anxiety"*, CopenhagenJS, September 2026 — proven over three months rebuilding the highest-profile UI component in a product (`@trackunit/react-map`, public on npm) without anyone noticing what they looked at.

## Implementation anxiety

Letting *"how hard is this to build?"* decide what the contract looks like. It's how you end up with boolean soup — adding a prop is cheaper than making a decision. An agent will happily add the ninth boolean; it will never tell you the API is wrong.

## Shape, not surface

Cheap implementation buys you a **better shape, not more surface**. Anxiety made you pick the wrong shape — a boolean instead of a resolver — because the right one felt expensive to build. That excuse is gone. But every concept still costs the *reader*, and readers didn't get cheaper. **Spend freely on getting the shape right; stay ruthless about how many concepts exist at all.**

Taking the API seriously makes unnecessary surface stick out like a sore thumb.

## Own the seam

`options?: google.maps.MapOptions` in a public API means 18 files reach into `google.maps.*`. You cannot *evaluate* another provider, let alone switch — the question never even gets asked.

**Own the contract. The vendor is an implementation detail.**

- Wrap the vendor behind an adapter; no vendor type escapes it.
- The adapter surface stays small — the shared config was five fields against those 18 leaking files. Complexity goes away; it doesn't move.
- Switching providers is a one-line change at the call site. Components, events, and tests untouched.

## Lift the handle

A `useState` tuple handed *into* a component as a prop threads state through a dozen files. State, component, and API end up three disconnected pieces.

**`const [Map, api] = useMap(adapter)`** — state, actions, and the renderable component co-located at the call site. TanStack-style handles.

*If you're inventing machinery to lift state out, the state is in the wrong place.*

## Facts in, decision out

When a library must make a judgment call it cannot know the answer to (which rendering medium per marker? how should this label be placed?), don't make the call behind the consumer's back and grow a prop to override the guess. Hand the consumer a fully-described context and **take a small decision back**:

```ts
resolveMode: (_item, ctx) => {
  if (ctx.isSelected || ctx.isHovered) return "dom"
  if (ctx.markersInViewport > 140) return "symbol"
  return "dom"
}
```

- The library owns the geometry; the consumer owns the policy.
- A default policy always ships, and composes: `(item, ctx) => myRule(item) ? x : pickRenderMedium(ctx)` — your rule wins, else defer to the default.
- A resolver prevents surface. Eight resolvers in one library — *"eight places where the library refused to guess."*
- Resolvers give designers real handles inside a contained callback, without letting anyone loose in the internals.

**Facts in, decision out.**

## Overriding is not composing

A library that decides for you and then lets you undo the decision hasn't given you a choice — it's given you a chore. The tell: to add **one** button, the consumer had to pull the built-ins back out, rebuild all four areas by hand, and restate a field that was always null. The fix was `useDefaultControls` + `useControls` — required config, no internal fallback, not more disable knobs.

## A good API at every level

`MapMarker` as a standalone primitive, `useMarkers` as the medium abstraction, `useAssetsLayer` as the fully-baked layer hook — each tier composes down, none replaces the one below.

> *"Simple things should be simple, complex things should be possible."* — Alan Kay

## No magic

The high-level API is made of the same public pieces, and you can drop down a level and keep going. **If you can't, it wasn't an API — it was a trick.**

## Boolean soup — anti-patterns

Real props, verbatim, from a legacy component:

```ts
elevatedGoogleMapState?: GoogleMapState   // a useState tuple, passed in as a prop
options?: google.maps.MapOptions          // vendor type, straight through the public API
supportOldControls?: boolean              // comment documents its own decay
hideLayerSettings?: boolean
disableInitZoom?: boolean
hideShowInFleet?: boolean
isMapWidget?: boolean
isProgrammaticallyHovered?: boolean
```

Evergreens that don't need their own chapter:

- No conflicting props; two props that fight means the shape is wrong.
- No `disableWhatever` / `hideX` knobs — absence is the default, composing is the override.
- String literals over booleans — a halfway house between a boolean and a resolver.
- Boolean soup is what you get when adding a prop is cheaper than making a decision.

## Break, don't accrete

`supportOldControls?: boolean` shipped with a comment documenting its own decay — that's what compat looks like when it grows one prop at a time. Backwards compatibility is not a default goal: when the shape is wrong, **replace the contract and migrate the call sites** rather than keeping the wrong one alive alongside the right one. The cost of a breaking change to your own code is a find-and-replace; the cost of living with the wrong shape is forever.

## The method

- **Ask for three shapes, not one.** Prototype several API sketches and pick — don't take one and settle. Live with it, then come back. (This doubles as the AI rule: a model will give you one. Ask for three.)
- **Design public, ship internal.** Shipping before you know it's worth it costs too much in maintenance and design lock-in. Nobody else is waiting to be shown your genius.
- When a contract guess turns out wrong, the fix is a **context builder and a resolver** — never `forcedX`, `forceY`, and friends. Record the refusal in an ADR so parallel props don't grow later.
