# Changelog

## 1.1.0 — 2026-06-10

Senior-level upgrade: architecture, clean code, performance.

- **New** `references/architecture.md` — Clean Architecture for Decompose KMP
  projects: module layout and dependency rules, feature-module API surface
  (`internal` + factories), Koin wiring, DTO→domain→State→Model mapping chain,
  cancellation-safe error handling, per-layer testing strategy.
- **New** `references/clean-code.md` — stack-specific naming conventions
  (Intent/Msg/Label tense rules), size/responsibility budgets, immutability and
  visibility discipline, detekt baseline with `ForbiddenImport` rules.
- **New** `references/performance.md` — navigation cost model (what happens on
  `push`), cheap-constructor rule, `bringToFront` stack hygiene, subscription
  granularity, StateKeeper payload limits, Macrobenchmark / compiler-reports /
  Instruments measurement recipes, and an 8-step performance audit mode with
  P1–P3 severity reporting.
- SKILL.md: golden rules 11–14, performance audit mode, extended review
  checklist and routing; richer activation triggers (clean architecture,
  modularization, slow navigation, jank, performance audit).
- New test scenario `tests/prompts/04-navigation-performance-audit.md`.

## 1.0.0 — 2026-06-10

Initial release.

- Skill `decompose-mvikotlin`: golden rules, review checklist, reference routing.
- References: decompose.md, mvikotlin.md, integration.md, compose-ui.md, swiftui.md.
- Targets Decompose 3.5.0, MVIKotlin 4.4.0, Essenty 2.5.0, Kotlin 2.2.x.
- Test scenarios: feature generation, broken-code review, Reaktive + SwiftUI.
