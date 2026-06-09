# Decompose + MVIKotlin Skill for Claude Code

A [Claude Code](https://claude.com/claude-code) plugin with an expert skill for
building Kotlin Multiplatform apps with
[Decompose](https://github.com/arkivanov/Decompose) and
[MVIKotlin](https://github.com/arkivanov/MVIKotlin).

Covers: components & navigation (Child Stack / Slot / Pages), MVI stores
(coroutines & reaktive flavors), store↔component integration via InstanceKeeper,
Clean Architecture layering & modularization, stack-specific clean-code rules,
navigation performance audits with real measurements (Macrobenchmark, compiler
reports), Compose Multiplatform UI, SwiftUI (iOS) integration, and a code-review
mode with architecture / clean-code / performance checklists.

**Targets:** Decompose `3.5.0`, MVIKotlin `4.4.0`, Essenty `2.5.0`, Kotlin `2.2.x`.

## Install

```
/plugin marketplace add P1rnazarov/decompose-mvikotlin-skill
/plugin install decompose-mvikotlin@decompose-mvikotlin-skill
```

That's it. The skill activates automatically when your conversation mentions
Decompose / MVIKotlin APIs (`ComponentContext`, `childStack`, `Store`,
`CoroutineExecutor`, `instanceKeeper`, ...) or when you ask to review code built
on this stack.

## What's inside

```
skills/decompose-mvikotlin/
├── SKILL.md                  # golden rules, review checklist, routing
└── references/
    ├── decompose.md          # components, Child Stack/Slot/Pages, lifecycle, root setup
    ├── mvikotlin.md          # Store anatomy, executors, DSL, testing
    ├── integration.md        # instanceKeeper.getStore, labels→callbacks, asValue
    ├── compose-ui.md         # subscribeAsState, Children, predictive back
    ├── swiftui.md            # ObservableValue, StackView, lifecycle binding
    ├── architecture.md       # Clean Architecture: modules, UseCases, DI, testing
    ├── clean-code.md         # naming, size budgets, immutability, detekt
    └── performance.md        # navigation cost model, audit mode, Macrobenchmark
```

`tests/prompts/` contains three evaluation scenarios (feature generation, review
of intentionally broken code, Reaktive + SwiftUI) used to validate the skill.

## Updating

```
/plugin marketplace update decompose-mvikotlin-skill
```

---

# По-русски

Плагин для Claude Code со скилом-экспертом по стеку **Decompose + MVIKotlin**
(Kotlin Multiplatform): компоненты и навигация, MVI-сторы, интеграция
store↔component через InstanceKeeper, Clean Architecture (слои, модули,
UseCase, Koin), правила чистого кода под этот стек, аудит производительности
навигации с реальными измерениями (Macrobenchmark, отчёты компилятора Compose),
Compose Multiplatform UI, SwiftUI на iOS и режим код-ревью с чеклистами
архитектуры, чистого кода и производительности.

## Установка

```
/plugin marketplace add P1rnazarov/decompose-mvikotlin-skill
/plugin install decompose-mvikotlin@decompose-mvikotlin-skill
```

Скил включается автоматически, когда в разговоре упоминаются API Decompose или
MVIKotlin, либо когда вы просите отревьюить код на этом стеке.

## License

MIT — see [LICENSE](LICENSE).
