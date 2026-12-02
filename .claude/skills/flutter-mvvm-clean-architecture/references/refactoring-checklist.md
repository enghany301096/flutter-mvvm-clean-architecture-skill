# Refactoring and review checklist

## Before editing
- [ ] Inspect project conventions, dependencies, and neighboring features.
- [ ] Identify behavior and API contracts that must remain unchanged.
- [ ] Identify generated files and their source definitions.
- [ ] Agree the scope; avoid unrelated cleanup.

## Architecture
- [ ] Views contain presentation code, not infrastructure or business rules.
- [ ] ViewModels expose state and coordinate domain operations.
- [ ] Domain is independent of Flutter and infrastructure.
- [ ] Repository contracts are in Domain; implementations are in Data.
- [ ] DTOs, entities, and mapping responsibilities are clear.
- [ ] Dependencies are injected through the existing DI/composition root.
- [ ] Shared code is truly shared and not feature logic moved prematurely.

## Quality
- [ ] Loading, success, empty, error, and retry states are handled where relevant.
- [ ] Errors are not silently swallowed and sensitive details are not shown to users.
- [ ] Async operations handle duplicate/stale updates appropriately.
- [ ] Names and APIs are clear; classes and methods have focused responsibilities.
- [ ] Tests cover meaningful behavior and regressions.

## Compatibility and safety
- [ ] UI, navigation, localization, accessibility, and business behavior are preserved.
- [ ] API payloads, status handling, and backend expectations are preserved.
- [ ] No unrequested package or framework migration was introduced.
- [ ] No generated files were edited manually.
- [ ] Destructive or global changes were approved first.

## Validation
Run only commands relevant to the project and report exact outcomes:
- `dart format --output=none --set-exit-if-changed .`
- `flutter analyze`
- `flutter test` (or focused test paths)
- Relevant build/test commands for the affected platform when needed.

Do not report validation as successful if it was not run. If a command fails, include the meaningful failure and distinguish pre-existing issues from regressions where evidence allows.
