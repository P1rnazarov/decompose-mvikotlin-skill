# Clean Code for Decompose + MVIKotlin

Senior-level code quality rules specific to this stack. General Kotlin style is
assumed (official Kotlin style guide + ktlint); this file covers what matters
HERE.

## Naming conventions

| Thing | Pattern | Examples |
|---|---|---|
| Component interface | `<Feature>Component` | `OrdersComponent` |
| Implementation | `Default<Feature>Component` | `DefaultOrdersComponent` |
| Store | `<Feature>Store` | `OrdersStore` |
| Store factory | `<Feature>StoreFactory` | `OrdersStoreFactory` |
| Composable screen | `<Feature>Content(component, modifier)` | `OrdersContent` |
| Intent | imperative verb — a command | `Refresh`, `SetFavorite`, `SubmitPin` |
| Msg | past tense — a fact that happened | `Loaded`, `Failed`, `FavoriteChanged` |
| Label | past-tense event the outside reacts to | `ItemDeleted`, `PinAccepted` |
| Config | noun = destination | `Config.Details(itemId)` |
| Callbacks in constructors | `on<Event>` | `onOrderSelected`, `onFinished` |

Naming smells: `Msg.Load` (imperative msg = executor logic leaking into reducer),
`Intent.ShowLoading` (UI rendering decision as intent), `Label.NavigateToDetails`
(label should state WHAT happened — `OrderSelected` — the parent decides where to
navigate).

## Size and responsibility budgets

Heuristics that trigger refactoring (not hard laws — flag and justify):

- Component with **more than one store** → split the screen or merge stores deliberately.
- Component interface with **> ~7 callback methods** → screen does too much; split
  into child components (Child Slot/separate region components).
- Executor method **> ~30 lines** or doing mapping/validation inline → extract a
  use case (domain) or private function.
- `when` over Intent with **> ~8 branches** → feature is overloaded; consider
  splitting the store.
- State data class with **> ~10 fields** → group into nested value objects
  (`State(form: FormState, loading: LoadingState)`).
- One file = one component (interface + Default impl together is fine).
  Store interface + factory live in one file next to the component.

## Immutability and types

- `State`, `Model`, domain models: `val` only, immutable collections in the
  public type (`List`, not `MutableList`). Never mutate then `copy` — always
  `copy` with new values.
- Wrap primitive IDs: `value class OrderId(val raw: Long)` — prevents
  `onOrderSelected(userId)` class of bugs across component boundaries.
- UI models exposed to Compose: mark `@Immutable`/`@Stable` where the compiler
  can't infer it (e.g., classes from a non-Compose module), or enable strong
  skipping and keep models truly immutable.
- Prefer `sealed interface` over `sealed class` (no state in the parent), `data
  object` for parameterless cases.
- Exhaustive `when` WITHOUT `else` over sealed types — adding a new Intent/Msg
  must break compilation at every handling site.

## Visibility discipline

- `Default*Component`, `*Store`, `*StoreFactory`, `Msg`, `Action` → `internal`
  (feature module) or `private` (Msg/Action inside the factory file).
- Component exposes `Value<Model>` / `StateFlow<Model>` — NEVER `MutableValue` /
  `MutableStateFlow` in the interface type.
- Shared/feature modules: enable `explicitApi()` in Gradle — accidental public
  API becomes a compile error.

## Error handling rules

1. Never empty `catch`. Minimum: log with context + rethrow or convert to typed error.
2. `runCatching` in suspend code must rethrow `CancellationException`
   (see `safeRunCatching` in architecture.md) — otherwise cancelled coroutines
   "succeed" with a failure result and retry loops run after the screen is gone.
3. Catch at the boundary (executor / repository), not in every function.
4. Error states are data: `State.error: ErrorUi?` rendered by UI; transient
   errors are Labels. Never both for the same error.
5. No `!!` in production code paths; `checkNotNull(x) { "context" }` when an
   invariant truly guarantees presence.

## Comments and documentation

- KDoc on the component INTERFACE (it's the feature's public API): one line on
  what the screen does + each callback's contract.
- No comments narrating code (`// set loading to true`). Comments explain WHY:
  threading constraints, ordering requirements, workarounds with issue links.
- Project-specific helpers copied from samples (`asValue`, `ObservableValue`)
  carry a header comment stating origin and that they're project code.

## Formatting / static analysis baseline

Recommend in review if absent:

```kotlin
// build-logic: apply to all modules
detekt {
    buildUponDefaultConfig = true
    config.setFrom("$rootDir/config/detekt.yml")
}
```

Useful detekt rules for this stack: `LargeClass`, `LongMethod`, `ComplexMethod`
(catch fat executors), `ForbiddenImport` (ban `com.arkivanov.mvikotlin` from UI
source sets and `kotlinx.coroutines.GlobalScope` everywhere), `ExceptionRaisedInUnexpectedLocation`.

`ForbiddenImport` config example:

```yaml
ForbiddenImport:
  active: true
  imports:
    - value: 'kotlinx.coroutines.GlobalScope'
    - value: 'com.arkivanov.mvikotlin.*'
      reason: 'Only feature internals may import MVIKotlin; UI must not.'
      # scope this rule to UI source sets via separate config
```

## Clean-code review checklist (use in review mode)

- [ ] Names follow the table above; Msg past-tense, Intent imperative
- [ ] No god-components (1 store, ≤7 callbacks, focused Model)
- [ ] State/Model fully immutable; IDs are value classes at module boundaries
- [ ] Exhaustive `when` without `else` over sealed hierarchies
- [ ] `internal`/`private` on everything not part of the feature API
- [ ] No `!!`, no empty catch, `runCatching` cancellation-safe
- [ ] No dead code: unused Intents/Msgs/Labels removed (sealed types make this visible)
- [ ] Helpers documented as project code vs library API
