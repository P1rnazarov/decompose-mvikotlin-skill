# Decompose Reference (3.5.0)

Dependencies:

```kotlin
implementation("com.arkivanov.decompose:decompose:3.5.0")
implementation("com.arkivanov.decompose:extensions-compose:3.5.0")          // Compose Multiplatform
implementation("com.arkivanov.decompose:extensions-compose-experimental:3.5.0") // experimental (web, shared transitions)
```

## Component basics

Every component receives a `ComponentContext` — its gateway to `lifecycle`,
`stateKeeper`, `instanceKeeper`, `backHandler`:

```kotlin
interface ListComponent {
    val model: Value<Model>
    fun onItemClicked(id: Long)

    data class Model(val items: List<Item>, val isLoading: Boolean)
}

class DefaultListComponent(
    componentContext: ComponentContext,
    private val onItemSelected: (id: Long) -> Unit, // navigation goes UP via callback
) : ListComponent, ComponentContext by componentContext {

    private val _model = MutableValue(ListComponent.Model(emptyList(), isLoading = true))
    override val model: Value<ListComponent.Model> = _model // expose read-only

    override fun onItemClicked(id: Long) {
        onItemSelected(id)
    }
}
```

Key points:
- `Value<T>` is Decompose's multiplatform observable value holder (works from Swift).
- Implement the context via delegation: `ComponentContext by componentContext`.
- Constructor takes dependencies + callbacks; component factories make testing easy.

## Child Stack (screen navigation)

```kotlin
class DefaultRootComponent(
    componentContext: ComponentContext,
) : RootComponent, ComponentContext by componentContext {

    private val nav = StackNavigation<Config>()

    private val stack: Value<ChildStack<*, RootComponent.Child>> =
        childStack(
            source = nav,
            serializer = Config.serializer(),     // enables state preservation
            initialConfiguration = Config.List,
            handleBackButton = true,              // pops stack on back automatically
            childFactory = ::child,
        )

    override val childStack: Value<ChildStack<*, RootComponent.Child>> = stack

    private fun child(config: Config, context: ComponentContext): RootComponent.Child =
        when (config) {
            is Config.List -> RootComponent.Child.ListChild(
                DefaultListComponent(
                    componentContext = context,
                    onItemSelected = { id -> nav.pushNew(Config.Details(id)) },
                )
            )
            is Config.Details -> RootComponent.Child.DetailsChild(
                DefaultDetailsComponent(
                    componentContext = context,
                    itemId = config.itemId,
                    onFinished = { nav.pop() },
                )
            )
        }

    @Serializable
    private sealed interface Config {
        @Serializable data object List : Config
        @Serializable data class Details(val itemId: Long) : Config
    }
}
```

Navigation operations: `push(config)`, `pushNew(config)` (no-op if already on top),
`pop()`, `popTo(index)`, `replaceCurrent(config)`, `replaceAll(vararg configs)`,
`bringToFront(config)` (for bottom-nav tabs — moves existing entry to top instead
of duplicating), `navigate { stack -> ... }` (arbitrary transform).

Rules:
- `Config` MUST be `@Serializable` sealed class/interface, data-only.
- Pass `serializer = Config.serializer()`; with it, the stack survives process death.
- Children for configs in the back stack are kept alive (STOPPED, not destroyed).

## Child Slot (dialogs, optional child)

```kotlin
private val dialogNav = SlotNavigation<DialogConfig>()

val dialog: Value<ChildSlot<*, DialogComponent>> =
    childSlot(
        source = dialogNav,
        serializer = DialogConfig.serializer(),
        handleBackButton = true,
        childFactory = { config, ctx ->
            DefaultDialogComponent(ctx, config.message, onDismissed = dialogNav::dismiss)
        },
    )

fun showDialog(message: String) { dialogNav.activate(DialogConfig(message)) }
```

Operations: `activate(config)`, `dismiss()`. Slot = zero or one active child.

## Child Pages (tabs / pager)

```kotlin
private val pagesNav = PagesNavigation<PageConfig>()

val pages: Value<ChildPages<*, PageComponent>> =
    childPages(
        source = pagesNav,
        serializer = PageConfig.serializer(),
        initialPages = { Pages(items = listOf(PageConfig.A, PageConfig.B), selectedIndex = 0) },
        childFactory = ::pageChild,
    )

fun selectPage(index: Int) { pagesNav.select(index) }
```

## Lifecycle, StateKeeper, InstanceKeeper, BackHandler

- `lifecycle.doOnDestroy { ... }` / `doOnResume` / `subscribe(callbacks)`.
- Coroutine scope tied to lifecycle (Essenty):
  `private val scope = coroutineScope(Dispatchers.Main.immediate + SupervisorJob())` —
  auto-cancelled on destroy.
- `stateKeeper.consume(key = "STATE", strategy = State.serializer())` +
  `stateKeeper.register(key = "STATE", strategy = State.serializer()) { state }` —
  survives process death (serialized).
- `instanceKeeper.getOrCreate { SomeInstance() }` — survives configuration changes
  (NOT process death). Instance implements `InstanceKeeper.Instance`, cleanup in
  `onDestroy()`. This is where MVIKotlin stores live (see integration.md).
- `backHandler.register(BackCallback { ... })` — intercept back inside a component;
  toggle `isEnabled` as needed.

## Root setup — Android

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // retainedComponent survives configuration changes
        val root = retainedComponent { componentContext ->
            DefaultRootComponent(componentContext)
        }

        setContent { RootContent(component = root) }
    }
}
```

Or non-retained: `DefaultComponentContext(lifecycle = essentyLifecycle())` created
BEFORE `setContent`, on the main thread. Never create components inside a
Composable without `retainedComponent`/`rememberComponentContext`-style handling.

## Root setup — iOS

```kotlin
// iosMain
fun MainViewController(root: RootComponent): UIViewController =
    ComposeUIViewController { RootContent(component = root) }

// Root created in Swift via helper:
class RootHolder {
    val lifecycle = LifecycleRegistry()
    val root = DefaultRootComponent(DefaultComponentContext(lifecycle = lifecycle))
    init { lifecycle.resume() }  // or bind to SwiftUI scene phases
}
```

In Swift, bind `LifecycleRegistry` to scene phases (`stop()` on background,
`resume()` on foreground, `destroy()` when done). See swiftui.md for the
SwiftUI-rendered variant.

## Common mistakes (flag in review)

1. Passing `StackNavigation` into a child component → child must use callbacks.
2. `Config` not `@Serializable` / containing lambdas → crashes state preservation.
3. Creating a component inside `@Composable` without remember/retained handling →
   new component every recomposition.
4. Using the parent `ComponentContext` for a child → broken lifecycle; use `childContext("key")`.
5. Doing IO in the component constructor → components must be cheap to create;
   launch in `scope` after creation.
6. Storing non-serializable state only in memory when it must survive process death
   → use `stateKeeper`.
