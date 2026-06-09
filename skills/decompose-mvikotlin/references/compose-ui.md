# Compose Multiplatform UI for Decompose

Dependency: `com.arkivanov.decompose:extensions-compose:3.5.0`
(experimental extras: `extensions-compose-experimental`).

## Observing component state

```kotlin
@Composable
fun DetailsContent(component: DetailsComponent, modifier: Modifier = Modifier) {
    val model by component.model.subscribeAsState() // Value<T> → State<T>

    Column(modifier) {
        if (model.isLoading) CircularProgressIndicator()
        model.item?.let { item ->
            Text(item.title)
            Switch(
                checked = item.isFavorite,
                onCheckedChange = component::onFavoriteToggled,
            )
        }
        Button(onClick = component::onRefreshClicked) { Text("Refresh") }
    }
}
```

- `subscribeAsState()` from `com.arkivanov.decompose.extensions.compose`.
- If the component exposes `StateFlow` instead: `collectAsState()`.
- UI receives the component INTERFACE — previews use a fake implementation:

```kotlin
@Preview
@Composable
fun DetailsPreview() {
    DetailsContent(component = object : DetailsComponent {
        override val model: Value<Model> = MutableValue(Model(previewItem, isLoading = false))
        override fun onRefreshClicked() {}
        override fun onFavoriteToggled(value: Boolean) {}
    })
}
```

## Rendering Child Stack

```kotlin
@Composable
fun RootContent(component: RootComponent, modifier: Modifier = Modifier) {
    Children(
        stack = component.childStack,
        modifier = modifier,
        animation = stackAnimation(slide()),
    ) { child ->
        when (val instance = child.instance) {
            is RootComponent.Child.ListChild -> ListContent(instance.component)
            is RootComponent.Child.DetailsChild -> DetailsContent(instance.component)
        }
    }
}
```

- `Children` from `com.arkivanov.decompose.extensions.compose.stack`.
- Animations: `stackAnimation(fade())`, `slide()`, `scale()`, combinable:
  `stackAnimation(fade() + scale())`; per-child:
  `stackAnimation { child -> if (...) slide() else fade() }`.

## Predictive back (Android 14+ / iOS swipe-back)

```kotlin
Children(
    stack = component.childStack,
    animation = predictiveBackAnimation(
        backHandler = component.backHandler,        // component implements BackHandlerOwner
        fallbackAnimation = stackAnimation(slide()),
        onBack = component::onBackClicked,           // component calls nav.pop()
    ),
) { ... }
```

Root component exposes `BackHandlerOwner` and an `onBackClicked()` method. The
gesture/animation lives in UI; the POP decision lives in the component.

## Rendering Child Slot (dialogs)

```kotlin
val dialogSlot by component.dialog.subscribeAsState()

dialogSlot.child?.instance?.also { dialog ->
    AlertDialog(
        onDismissRequest = dialog::onDismissClicked,
        text = { Text(dialog.message) },
        confirmButton = { TextButton(onClick = dialog::onDismissClicked) { Text("OK") } },
    )
}
```

## Rendering Child Pages

```kotlin
ChildPages(
    pages = component.pages,
    onPageSelected = component::selectPage,
    scrollAnimation = PagesScrollAnimation.Default,
) { _, page -> PageContent(page) }
```

(`ChildPages` is in `extensions-compose-experimental`.)

## Rules

1. No `remember { DefaultSomeComponent(...) }` for real components — components are
   created in the component tree (root via `retainedComponent` on Android). For
   desktop/web entry points use `runOnUiThread` + `LifecycleRegistry` setup, not
   ad-hoc `remember`.
2. UI files import Decompose UI extensions + the component interface — never
   MVIKotlin packages.
3. One-off UI effects (snackbars): expose a `Flow`/callback from component; collect
   with `LaunchedEffect(component)`.
4. Don't pass `Modifier` deep into children's internal layouts — each `*Content`
   takes a `modifier` parameter for its root only.
