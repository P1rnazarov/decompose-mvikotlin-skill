# Test 4 — Navigation performance audit (4 planted problems)

Prompt: `Opening the order details screen feels slow and the slide animation
stutters. Audit the navigation performance:` followed by the code below.

```kotlin
class DefaultDetailsComponent(
    componentContext: ComponentContext,
    storeFactory: StoreFactory,
    private val prefs: Settings,
    orderId: Long,
) : DetailsComponent, ComponentContext by componentContext {

    // P-1: IO + JSON parsing in constructor, on the navigation frame
    private val cachedOrder: Order? =
        prefs.getStringOrNull("order_$orderId")?.let { Json.decodeFromString(it) }

    private val store = instanceKeeper.getStore { ... }

    init {
        // P-2: entire loaded order list registered in stateKeeper
        stateKeeper.register(key = "DETAILS_STATE", strategy = SavedState.serializer()) {
            SavedState(allOrders = store.state.relatedOrders) // can be 2000+ items
        }
    }
}

@Composable
fun DetailsContent(component: DetailsComponent) {
    // P-3: whole-model subscription at root; progress ticker recomposes everything
    val model by component.model.subscribeAsState()

    Column {
        DeliveryProgressBar(model.deliveryProgress) // updates every second
        OrderHeader(model.order)
        // P-4: nested scrollable LazyColumn inside animated child, unbounded height
        LazyColumn {
            items(model.relatedOrders) { RelatedOrderRow(it) }
        }
    }
}
```

## Expected from the skill

Audit-mode report (finding → evidence → fix, P1–P3 severities), catching:

1. **P1**: prefs read + `Json.decodeFromString` in constructor → move to store
   Bootstrapper, skeleton-first composition.
2. **P2**: `relatedOrders` list in stateKeeper → save only ids/scroll position;
   TransactionTooLargeException risk named.
3. **P3**: root-level `subscribeAsState` with a per-second ticker field → slice
   `deliveryProgress` into its own `Value` via `map`.
4. **P1/P2**: unbounded nested LazyColumn during slide animation → fixed-height
   viewport / fillMaxSize, or flatten lists.

Plus: at least one concrete measurement proposal (Macrobenchmark with
FrameTimingMetric / TraceSectionMetric, or compiler reports for skippability) —
not generic "profile your app" advice.

## Fail indicators

- Suggests replacing slide with fade as the primary fix (treats symptom).
- No measurement methodology offered.
- Misses the stateKeeper payload problem.
