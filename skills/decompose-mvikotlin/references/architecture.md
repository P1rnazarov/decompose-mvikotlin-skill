# Clean Architecture for Decompose + MVIKotlin

How to layer and modularize a KMP project where Decompose components + MVIKotlin
stores form the presentation layer.

## Module layout

```
project/
├── app/                    # Android entry point: root component creation, DI start
├── iosApp/                 # iOS entry point: RootHolder, lifecycle binding
├── core/
│   ├── common/             # Result/AppError types, dispatchers provider, utils
│   └── design-system/      # Compose theme, reusable components (no features)
├── domain/                 # PURE KOTLIN: use cases, models, repository interfaces
├── data/                   # Repository impls, DataSources (Ktor/SQLDelight), DTOs, mappers
└── feature/
    ├── orders/             # OrdersComponent + store + UI for the feature
    ├── details/
    └── auth/
```

Dependency rules (Gradle `api`/`implementation` must enforce this):

```
app/iosApp → feature:*, core, (data only for DI wiring)
feature:*  → domain, core           # NEVER → data, NEVER → another feature
data       → domain, core
domain     → core:common or nothing # NEVER any framework, NEVER Decompose/MVIKotlin
core       → nothing
```

`domain` is pure Kotlin: no Decompose, no MVIKotlin, no Ktor, no coroutines-android.
`Flow` and `suspend` are allowed (kotlinx-coroutines-core is platform-neutral).

## Where the stack sits

| Clean Architecture layer | In this stack |
|---|---|
| Entities / domain models | `domain` data classes |
| Use cases | `domain` classes with `operator fun invoke` |
| Interface adapters | Components + Stores + UI models (presentation), Repositories + mappers (data) |
| Frameworks | Compose / SwiftUI, Ktor, SQLDelight |

Rules:
- **Executor calls use cases, not repositories or data sources directly** (in
  projects that have a domain layer; in small apps executor→repository is an
  acceptable, documented shortcut — but never executor→Ktor/DB client).
- **Components never see DTOs or entities.** The chain is
  `DTO → domain model (data mappers) → Store.State (executor/reducer) → UI Model (component)`.
  Each boundary mapping is cheap and explicit; skipping steps couples layers.
- **Navigation logic is presentation-only.** Use cases never "navigate"; they
  return results, the store publishes a Label, the component maps it to a callback.

## Feature module API surface

A feature module exposes ONLY the component interface and a factory; everything
else is `internal`:

```kotlin
// feature/orders — public API
interface OrdersComponent {
    val model: Value<Model>
    fun onOrderClicked(id: OrderId)
    fun onRetryClicked()

    data class Model(val orders: List<OrderUi>, val isLoading: Boolean, val error: String?)

    fun interface Factory {
        operator fun invoke(
            componentContext: ComponentContext,
            onOrderSelected: (OrderId) -> Unit,
        ): OrdersComponent
    }
}

// internal implementation
internal class DefaultOrdersComponent(...) : OrdersComponent, ComponentContext by ...
internal interface OrdersStore : Store<Intent, State, Label> { ... }
internal class OrdersStoreFactory(...) { ... }
```

The root (app module) composes features via factories — it never touches stores
or `Default*` classes. Enable `explicitApi()` in shared/feature modules so the
compiler enforces deliberate API surface.

## DI with Koin (or manual)

Stores are NEVER in the DI graph (lifecycle belongs to InstanceKeeper). DI provides
long-lived collaborators; components receive them through constructors:

```kotlin
val appModule = module {
    single<StoreFactory> {
        if (BuildKonfig.DEBUG) LoggingStoreFactory(TimeTravelStoreFactory()) else DefaultStoreFactory()
    }
    single<OrderRepository> { OrderRepositoryImpl(get(), get()) }
    factory { GetOrdersUseCase(get()) }
    factory { ObserveOrderUseCase(get()) }

    factory<OrdersComponent.Factory> {
        OrdersComponent.Factory { ctx, onSelected ->
            DefaultOrdersComponent(ctx, get(), get(), onSelected)
        }
    }
}
```

Manual DI (constructor-passing from root) is equally valid and often better in
KMP — choose one, never mix service locators into components.

Anti-patterns:
- `single { OrdersStore(...) }` or `KoinComponent` inside a component/executor →
  hidden dependencies, broken lifecycle.
- Injecting `StackNavigation` anywhere → navigation is owned by the parent component.

## Error handling across layers

One sealed error type defined in domain (or core), produced in data, consumed in
the executor:

```kotlin
// domain
sealed interface AppError {
    data object Network : AppError
    data object Unauthorized : AppError
    data class Unknown(val cause: Throwable) : AppError
}
typealias AppResult<T> = Result<T> // or custom Either<AppError, T>
```

The **`runCatching` trap** (senior-level requirement): plain `runCatching` inside
a coroutine swallows `CancellationException` and breaks structured concurrency.
Use a safe variant everywhere in executors/repositories:

```kotlin
suspend inline fun <T> safeRunCatching(block: () -> T): Result<T> =
    try {
        Result.success(block())
    } catch (e: CancellationException) {
        throw e            // never swallow cancellation
    } catch (e: Throwable) {
        Result.failure(e)
    }
```

Executor maps failures: recoverable → `Msg.Failed(error)` (rendered in State),
one-off → `Label.ShowError(...)`. The Reducer never inspects Throwables —
by the time a Msg exists, the error is already a domain type.

## Testing strategy by layer

| Layer | Test type | Tools |
|---|---|---|
| domain (use cases) | pure unit tests, no mocks of data classes | kotlin-test |
| data (repositories) | unit + fake DataSources; mapper tests | kotlin-test, Ktor MockEngine |
| store | behavioral: send Intents, assert state/labels | `Dispatchers.setMain`, runTest |
| component | integration: fake store deps, assert navigation callbacks + model mapping | Decompose test utils, `LifecycleRegistry` |
| UI | screenshot/interaction with fake component implementations | Compose UI test / Paparazzi |

Component test skeleton:

```kotlin
@Test fun navigates_to_details_WHEN_order_clicked() {
    val lifecycle = LifecycleRegistry()
    var selectedId: OrderId? = null
    val component = DefaultOrdersComponent(
        componentContext = DefaultComponentContext(lifecycle),
        storeFactory = DefaultStoreFactory(),
        getOrders = GetOrdersUseCase(FakeOrderRepository()),
        onOrderSelected = { selectedId = it },
    )
    lifecycle.resume()
    component.onOrderClicked(OrderId(42))
    assertEquals(OrderId(42), selectedId)
}
```

## Architecture review red flags

1. `feature:*` depending on `data` or another feature → invert via domain interfaces / root wiring.
2. Decompose or MVIKotlin imports in `domain` → layer violation.
3. DTO/entity types appearing in `Store.State` or component `Model` → missing mapper.
4. Business rules in the component (e.g., validation logic in `onXxxClicked`) → move to use case/store.
5. `KoinComponent`/`inject()` inside components or executors → constructor injection only.
6. Public `Default*Component`, public Store in a feature module → `internal` + factory.
7. Cross-feature navigation by direct component reference → parent-owned navigation with configs.
