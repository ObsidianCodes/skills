# Busly in React (`@busly/react`, `@busly/zustand`)

Full guide: https://busly.obsidiancodes.com/documentation/usage/react.md
API: https://busly.obsidiancodes.com/packages/react.md, https://busly.obsidiancodes.com/packages/zustand.md

## Source label

```tsx
import { BusProvider } from '@busly/react';

createRoot(el).render(
  <BusProvider source="checkout-mfe">
    <App />
  </BusProvider>,
);
```

## Dispatch

```tsx
import { useBusDispatch } from '@busly/react';

function Controls() {
  const counter = useBusDispatch(counterEvents);
  return <button onClick={() => counter.increment()}>+1</button>;
}
```

## Listen

`useBusEvent` subscribes on mount, unsubscribes on unmount.

```tsx
import { useBusEvent } from '@busly/react';

function Count() {
  const [count, setCount] = useState(0);
  useBusEvent(counterEvents.set, ({ payload }) => setCount(payload));
  useBusEvent(counterEvents.increment, () => setCount((n) => n + 1));
  return <span>{count}</span>;
}

// several events
useBusEvent([counterEvents.increment, counterEvents.set], (event) => log(event.type));
```

## No `on`/`lazy` in React

`setState` is async, so ordering buys nothing. In one handler: update state, run effects that need only the payload. Effects that depend on new state go in `useEffect`.

```tsx
useBusEvent(cartEvents.added, ({ payload }) => {
  setItems((list) => [...list, payload]);
  track('cart_add', payload.id);
});
useEffect(() => localStorage.setItem('cart-size', String(items.length)), [items.length]);
```

## Zustand

Middleware `busly`: actions dispatch, `on` cases reduce.

```ts
import { create } from 'zustand';
import { createDispatcher } from '@busly/js';
import { busly, on } from '@busly/zustand';

const counter = createDispatcher(counterEvents);

export const useCounter = create<CounterState>()(
  busly(
    () => ({
      count: 0,
      set: (n) => counter.set(n),          // dispatch, don't set()
      increment: () => counter.increment(),
    }),
    on(counterEvents.set, ({ payload }) => ({ count: payload })),
    on(counterEvents.increment, (_event, state) => ({ count: state.count + 1 })),
  ),
);
```

Existing store: `busReducer`.

```ts
import { busReducer, on } from '@busly/zustand';
const off = busReducer(useCounter, on(counterEvents.set, ({ payload }) => ({ count: payload })));
```

Effects after reduction: `lazy` from `@busly/js` (Zustand updates are sync, so state is already reduced).

```ts
import { createReceiver } from '@busly/js';
createReceiver().lazy(counterEvents.set, async () => {
  await api.save(useCounter.getState().count);
});
```

In a component, create the receiver in `useEffect` and return `() => receiver.dispose()`.
