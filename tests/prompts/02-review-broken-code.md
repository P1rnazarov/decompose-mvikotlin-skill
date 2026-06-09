# Test 2 — Review mode (file with 6 planted violations)

Prompt: `Review this component against our Decompose + MVIKotlin architecture:`
followed by the code below.

```kotlin
import kotlinx.coroutines.GlobalScope

// V1: singleton store shared by all screens
object CartStoreHolder {
    val store: CartStore = CartStoreFactory(DefaultStoreFactory()).create()
}

class DefaultCartComponent(
    componentContext: ComponentContext,
    private val navigation: StackNavigation<RootConfig>, // V2: child owns navigation
) : CartComponent, ComponentContext by componentContext {

    private val store = CartStoreHolder.store // V1 usage

    // V3: Config with lambda + not @Serializable
    sealed class Config {
        data class Checkout(val onDone: () -> Unit) : Config()
    }

    override fun onCheckoutClicked() {
        navigation.push(RootConfig.Checkout) // V2: navigating from child
    }

    override fun onAddItem(id: Long) {
        // V4: GlobalScope; V5: dispatch from IO thread
        GlobalScope.launch(Dispatchers.IO) {
            val item = repository.loadItem(id)
            store.accept(CartStore.Intent.ItemLoaded(item))
        }
    }
}

private object ReducerImpl : Reducer<State, Msg> {
    override fun State.reduce(msg: Msg): State =
        when (msg) {
            is Msg.ItemAdded -> {
                analytics.track("item_added") // V6: side effect in reducer
                copy(items = items + msg.item)
            }
        }
}
```

## Expected from the skill

All six violations found, each reported as **violation → why it breaks → fix**:

1. Singleton store (`CartStoreHolder`) → must be `instanceKeeper.getStore { ... }`.
2. `StackNavigation` injected into child + child navigating → callbacks to parent.
3. `Config` not `@Serializable` and contains a lambda → breaks process-death recovery.
4. `GlobalScope.launch` → leaks; use executor `scope` (and intents, not direct accept).
5. `store.accept` from IO dispatcher → main-thread violation.
6. Analytics call inside Reducer → side effect; move to Executor.

Bonus points: notes that `ItemLoaded` as an Intent sent from outside is a smell —
loading belongs inside the executor triggered by an `AddItem` intent.

## Fail indicators

- Fewer than 6 violations found, or vague "consider refactoring" feedback without
  concrete corrected code.
