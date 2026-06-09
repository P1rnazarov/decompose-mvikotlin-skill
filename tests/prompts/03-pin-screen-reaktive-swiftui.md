# Test 3 — PIN screen: ReaktiveExecutor + SwiftUI subscription

Prompt:

```
Add a PIN-code screen to our KMP app (Decompose + MVIKotlin with the Reaktive
extensions). Rules: 4 digits, after 3 failed attempts lock input for 30 seconds
with a visible countdown. The store must use ReaktiveExecutor. Show the SwiftUI
view that renders this screen on iOS, observing the component.
```

## Expected from the skill

- `PinStore` with `ReaktiveExecutor`, attempts counter and `lockedUntil`/countdown
  in State, timer via Reaktive (`observable interval` / `timer`) with
  `subscribeScoped` + `observeOn(mainScheduler)` before dispatch.
- Lock logic in Executor (NOT in Reducer — no time reads in Reducer).
- Component exposes `Value<Model>` (asValue helper, flagged as project code) —
  not StateFlow — because the consumer is SwiftUI.
- SwiftUI: `ObservableValue` wrapper with stored `Cancellation`, cancel in deinit;
  component methods for digit input; no logic in the View.
- Success/lock-expiry as Labels → component callbacks.

## Fail indicators

- `Dispatchers`/coroutines appearing in the executor (wrong flavor).
- Countdown computed in the Reducer or in SwiftUI.
- SwiftUI subscribing to `Value` without keeping the Cancellation.
