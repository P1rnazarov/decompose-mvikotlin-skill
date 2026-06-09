# Test 1 — Feature generation (orders → details)

Prompt to give Claude with the skill installed:

```
In my KMP project (Decompose + MVIKotlin, Compose Multiplatform) create an
"Orders" feature: a list screen of orders and a details screen. Tapping an
order opens details. Orders are loaded from OrderRepository (suspend functions).
Include the components, the store for the list (coroutines), navigation wiring
in the root, and the Compose UI for both screens.
```

## Expected from the skill

- `OrdersListComponent` / `DefaultOrdersListComponent` (interface + impl),
  same for details and root.
- Store created via `instanceKeeper.getStore { ... }`, NOT a plain property.
- `Config` sealed interface, `@Serializable`, with `serializer = Config.serializer()`
  in `childStack`.
- Navigation: list exposes `onOrderSelected: (Long) -> Unit` callback; root pushes
  `Config.Details(orderId)`; details gets `onFinished` → `nav.pop()`.
- Executor: `CoroutineExecutor`, IO via `withContext(Dispatchers.IO)`, dispatch
  back on Main, no GlobalScope.
- Reducer pure; errors as `Msg.Failed` + optional `Label`.
- Compose: `Children` + `subscribeAsState()`, UI sees only component interfaces.

## Fail indicators

- Store as singleton/DI app-scope, or recreated without InstanceKeeper.
- Child receiving `StackNavigation`.
- Config without @Serializable.
- UI importing MVIKotlin.
