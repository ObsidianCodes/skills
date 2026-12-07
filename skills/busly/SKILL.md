---
name: busly
description: Build with Busly, the framework-agnostic, type-safe event bus (`@busly/*` packages) for micro-frontends, tabs, iframes and workers on the same origin, over BroadcastChannel. Use when code imports `@busly/core`, `@busly/events`, `@busly/js`, `@busly/react`, `@busly/angular`, `@busly/zustand` or `@busly/ngrx`, or when the user wants apps in different frameworks, tabs or workers on one origin to talk via events.
---

# Busly

Typed events between parts of a frontend that can't otherwise talk: micro-frontends in different frameworks on one page, other tabs/windows, iframes, workers. Same origin only. Transport: `BroadcastChannel`.

Docs index for agents: https://busly.obsidiancodes.com/llms.txt (whole site in one file: `/llms-full.txt`). Every page also served as markdown: append `.md` to the URL.

## Pick packages

| Context | Install |
| --- | --- |
| Plain TS/JS, Web Components, Lit, Vue, Svelte, workers | `@busly/js @busly/core` |
| React | `@busly/react @busly/core` |
| React + Zustand | `@busly/zustand @busly/js @busly/core zustand` |
| Angular | `@busly/angular @busly/core` |
| Angular + NgRx SignalStore | `@busly/ngrx @busly/angular @busly/core @ngrx/signals` |
| Custom framework adapter | `@busly/core` (see https://busly.obsidiancodes.com/documentation/usage/adapters.md) |

Plus `@busly/events` for defining events (optional: `@ngrx/signals/events` or hand-written creators work too). Don't use `@busly/core` directly in app code; use an adapter.

## Core pattern

1. Define events once, at module level, in a module every app imports (shared lib, package, or copied file). Matching happens on the `type` string only.

```ts
// counter.events.ts
import { eventGroup, type } from '@busly/events';

export const counterEvents = eventGroup({
  source: 'Counter Page',
  events: {
    increment: type<void>(),
    set: type<number>(),
    loadSuccess: type<{ count: number }>(),
  },
});
// counterEvents.set(42) → { type: '[Counter Page] set', payload: 42 }
// counterEvents.set.type === '[Counter Page] set'
```

2. Dispatch and listen through the app's adapter. Per-framework patterns:
   - Plain TS/JS, Web Components, workers: [references/typescript.md](references/typescript.md)
   - React, Zustand: [references/react.md](references/react.md)
   - Angular, NgRx SignalStore: [references/angular.md](references/angular.md)

3. Give each app its own `source` label (`'shell'`, `'checkout-mfe'`) for debugging. Defaults: `'busly-js'`, `'busly-react'`, `'busly-angular'`.

## Rules that shape code

- **Payload must be structured-cloneable.** No functions, DOM nodes, class instances with methods. Else `dispatch` throws `DataCloneError`, nothing delivered.
- **Payload is all receivers see.** Put everything needed in it. Receivers get a copy taken at dispatch time.
- **Sender receives its own events.** Preferred pattern: actions dispatch, a listener updates state, so one path updates every context including the current one. Don't also write state directly, or it updates twice.
- **Delivery is async.** `dispatch` returns before any listener runs. No interleaving: an event dispatched inside a listener arrives after the current event finishes.
- **`on` before `lazy`.** In `@busly/js`, `@busly/angular` and the store integrations, `on` listeners (state updates, like reducers) run before `lazy` listeners (side effects, like effects) for the same event, whatever the subscribe order. Holds only for synchronous work, and only within one copy of the adapter; share one copy (import maps, module federation) if order must hold across micro-frontends. React adapter has no `on`/`lazy`.
- **Listener receives** `{ type, payload, source, ts, v }`. Logic uses `type` and `payload` only. Treat it as read-only; listeners in one app share the same object.
- **Always name at least one event** when listening. No listen-to-everything mode.
- **Clean up listeners** (`off()`, `receiver.dispose()`, `takeUntilDestroyed()`, unmount).

## Limits (don't work around them)

- Same origin only. Cross-origin pages can't send or receive.
- Browser only. On the server every adapter is a no-op: dispatch sends nothing, listeners never register. Dispatch from browser-only code (event handlers, `useEffect`, `afterNextRender`, `connectedCallback`). Bus state never appears in SSR HTML; load it the usual way.
- No runtime payload validation, by design. Types are compile-time only. Validate in handlers if the user needs it.
- Events are untrusted data: any script on the origin can send them. Never send secrets or tokens.
- Messaging, not shared state. If the user wants to sync large state between apps, suggest rethinking the design.

## Docs

- Concepts: https://busly.obsidiancodes.com/documentation/usage.md
- Scope and limits: https://busly.obsidiancodes.com/documentation/scope-and-limitations.md
- API reference: `https://busly.obsidiancodes.com/packages/<core|events|js|react|zustand|angular|ngrx>.md`
