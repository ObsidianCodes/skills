# Busly in plain TypeScript / JavaScript (`@busly/js`)

Also for Web Components, Lit, Vue, Svelte and workers. Full guides:
https://busly.obsidiancodes.com/documentation/usage/typescript.md,
https://busly.obsidiancodes.com/documentation/usage/web-components.md,
API: https://busly.obsidiancodes.com/packages/js.md

## Dispatch

```ts
import { createDispatcher, dispatch } from '@busly/js';
import { counterEvents } from './counter.events';

const counter = createDispatcher(counterEvents, { source: 'shell' });
counter.increment();
counter.set(42);
counter.loadSuccess({ count: 42 });

// single event, no group dispatcher
dispatch(counterEvents.set(42), { source: 'shell' });
```

Dispatcher methods are bound, so destructuring is safe: `const { increment } = counter;`.

## Listen

```ts
import { createReceiver } from '@busly/js';

const receiver = createReceiver();

const off = receiver.on(counterEvents.set, ({ payload, source }) => {
  state.count = payload;
});

// several events, one handler; narrow on type
receiver.on([counterEvents.increment, counterEvents.set], (event) => {
  if (event.type === counterEvents.set.type) state.count = event.payload;
  else state.count += 1;
});

off();              // remove one handler
receiver.dispose(); // remove all handlers of this receiver
```

## State with `on`, effects with `lazy`

```ts
const state = { count: 0 };

createReceiver().lazy(counterEvents.set, async () => {
  await fetch('/api/count', { method: 'PUT', body: JSON.stringify(state.count) }); // sees 42
});

createReceiver().on(counterEvents.set, ({ payload }) => {
  state.count = payload;
});

createDispatcher(counterEvents).set(42); // on → lazy
```

## Dispatch-only state

Actions dispatch; never write state directly. The sender's own receiver applies it, same as every other context.

```ts
const counter = createDispatcher(counterEvents);
export const actions = { set: (n: number) => counter.set(n) };
createReceiver().on(counterEvents.set, ({ payload }) => (state.count = payload));
```

## Components / lifecycles

Create a receiver per component, dispose on unmount (`disconnectedCallback`, `onUnmounted`, `onDestroy`).

```ts
class CounterElement extends HTMLElement {
  #receiver = createReceiver();
  connectedCallback() {
    this.#receiver.on(counterEvents.set, ({ payload }) => (this.textContent = String(payload)));
  }
  disconnectedCallback() {
    this.#receiver.dispose();
  }
}
```

## SSR override

Server detection: no `window` and not a worker. Override with `{ server: boolean }` on `createReceiver`, `createDispatcher` or `dispatch`, for example in tests.
