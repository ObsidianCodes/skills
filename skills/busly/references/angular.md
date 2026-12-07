# Busly in Angular (`@busly/angular`, `@busly/ngrx`)

Full guide: https://busly.obsidiancodes.com/documentation/usage/angular.md
API: https://busly.obsidiancodes.com/packages/angular.md, https://busly.obsidiancodes.com/packages/ngrx.md

## Source label

```ts
import { provideBusDispatcher } from '@busly/angular';

bootstrapApplication(App, { providers: [provideBusDispatcher({ source: 'shell' })] });
```

## Dispatch

```ts
import { injectBusDispatch, BusDispatcher } from '@busly/angular';

@Component({ template: `<button (click)="counter.increment()">+1</button>` })
export class Controls {
  protected readonly counter = injectBusDispatch(counterEvents);
  // outside injection context: injectBusDispatch(counterEvents, { injector })
}

// in a service
this.#dispatcher = inject(BusDispatcher);
this.#dispatcher.dispatch(counterEvents.set(1));
```

Dispatch from browser-only code: event handlers, `afterNextRender`. On the server dispatch sends nothing and `on`/`lazy` complete immediately.

## Listen

`BusEvents.on(...)` / `.lazy(...)` return Observables. Always tear down.

```ts
import { BusEvents } from '@busly/angular';

const events = inject(BusEvents);

events.on(counterEvents.set).pipe(takeUntilDestroyed()).subscribe(({ payload }) => this.count.set(payload));

// as signal
count = toSignal(events.on(counterEvents.set).pipe(map((e) => e.payload)), { initialValue: 0 });

// several events: pass them as separate arguments
events.on(counterEvents.increment, counterEvents.set);

// side effect after state
events.lazy(counterEvents.set).pipe(switchMap(() => http.put('/api/count', this.count())), takeUntilDestroyed()).subscribe();
```

## NgRx

Busly sits next to NgRx, it doesn't replace it. NgRx events stay in one app; Busly events cross apps/tabs. Decide per event. `@ngrx/signals/events` creators work on both buses.

- **Never feed Busly events to NgRx `withReducer`** (never sees them) **or `withEventHandlers`** (re-dispatches passed-through Busly events into NgRx → double reducers, possible loops). Use `@busly/ngrx` instead.
- `signalState`: subscribe with `events.on(...)` and `patchState`.

SignalStore:

```ts
import { signalStore, withState } from '@ngrx/signals';
import { BusEvents } from '@busly/angular';
import { on, withBusReducer, withBusEventHandlers } from '@busly/ngrx';

export const CounterStore = signalStore(
  withState({ count: 0 }),
  withBusReducer(
    on(counterEvents.set, ({ payload }) => ({ count: payload })),
    on(counterEvents.increment, (_e, state) => ({ count: state.count + 1 })),
  ),
  withBusEventHandlers((store, events = inject(BusEvents), api = inject(CounterApi)) => ({
    // emitted new event → dispatched on the bus
    save$: events.lazy(counterEvents.set).pipe(
      switchMap(() => api.save(store.count())),
      map((count) => counterEvents.loadSuccess({ count })),
    ),
    // received event passed through → ignored, no loop
    log$: events.lazy(counterEvents.set).pipe(tap((e) => console.log(e.source))),
  })),
);
```

Handlers: listen with `lazy` so they read reduced state. Never emit a spread copy (`{ ...e }`) of a received event with the same type: counts as new, infinite loop.
