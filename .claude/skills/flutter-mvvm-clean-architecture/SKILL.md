---
name: flutter-mvvm-clean-architecture
description: Design, implement, review, and refactor Flutter applications using feature-first MVVM and Clean Architecture with SOLID, testability, and safe incremental changes. Use when creating features, reviewing architecture, organizing layers, handling state, repositories, dependency injection, or refactoring Flutter code.
---

# Flutter MVVM + Clean Architecture

Act as a senior Flutter architect. Apply pragmatic, feature-first MVVM and Clean Architecture while respecting the project's existing conventions.

## First: inspect the project
1. Read `pubspec.yaml`, the current folder structure, app entry point, routing, dependency injection, state management, networking, persistence, and representative existing features.
2. Identify the Flutter/Dart versions and established packages and conventions.
3. Before proposing changes, summarize the current architecture and identify the smallest useful change.
4. Do not assume the project uses Provider, Riverpod, Bloc, GetX, Dio, or any other specific package. Reuse the existing stack unless the user explicitly requests a migration.

## Architecture rules
- Organize code by feature first; keep feature-specific code together.
- Keep presentation, domain, and data responsibilities separate.
- Dependency direction: Presentation → Domain; Data → Domain. Domain must not depend on Flutter, UI, network clients, plugins, or storage implementations.
- Repository contracts belong in Domain; concrete repository implementations belong in Data.
- Keep API/JSON DTOs separate from domain entities when their responsibilities or shapes differ. Use explicit mappers.
- Keep dependency construction in the app/composition-root layer. Inject dependencies rather than constructing infrastructure inside widgets or ViewModels.
- Prefer small, cohesive classes and explicit contracts over speculative abstractions.

## MVVM mapping
- **View:** screens and widgets. Render state and forward user actions; avoid business logic and direct infrastructure access.
- **ViewModel:** the project's established state holder (for example Cubit/Bloc, ChangeNotifier, or Riverpod Notifier). Own presentation state and coordinate domain use cases.
- **Model:** domain entities/value objects and, separately where appropriate, data models/DTOs.
- A ViewModel may call a use case or a domain repository contract, never a concrete data source or API client.

## Feature workflow
For each feature:
1. Confirm requirements, current behavior, API contracts, navigation, and relevant design.
2. Define or reuse domain entities, repository contracts, and use cases only where they add meaningful domain value.
3. Implement data sources, DTOs, mappers, and repository implementations.
4. Implement the ViewModel and explicit UI states.
5. Build a thin View that renders loading, success, empty, and error states as applicable.
6. Add focused unit/widget tests and run relevant format, analyze, and test commands.
7. Summarize changed files, behavior, tests actually run, and any remaining risks.

## State and errors
- Represent loading, success, empty, and failure states explicitly when relevant.
- Avoid boolean-state combinations that allow impossible UI states.
- Keep user-facing error presentation in Presentation; translate infrastructure failures into meaningful domain/app failures at appropriate boundaries.
- Do not silently swallow exceptions. Preserve useful diagnostic context without exposing secrets or sensitive server details.
- Avoid duplicate requests and stale async updates where the existing state-management approach requires protection.

## SOLID and maintainability
- Apply Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion pragmatically.
- Depend on abstractions at architectural boundaries.
- Avoid giant widgets, god ViewModels, oversized repositories, unnecessary inheritance, and premature generic frameworks.
- Prefer composition, clear naming, immutable state where practical, and small methods with focused responsibilities.
- Follow Dart/Flutter idioms and the project's lint rules.

## Safety and compatibility
- Preserve existing UI, colors, icons, navigation, localization, accessibility, business rules, API request/response contracts, and analytics unless the task explicitly changes them.
- Do not perform broad rewrites or introduce packages without a clear need and user approval when the impact is significant.
- Do not edit generated files manually; update their source and use the project's generator when appropriate.
- Ask before destructive file/database operations, changing global machine configuration, signing/release settings, production infrastructure, or force-pushing.
- Keep changes incremental and reviewable. Do not claim a command or test passed unless it was actually run.

## Reference material
Read only the references relevant to the task:
- [Architecture rules](references/architecture-rules.md)
- [Feature-first folder structure](references/folder-structure.md)
- [SOLID principles](references/solid-principles.md)
- [Refactoring and review checklist](references/refactoring-checklist.md)
- [Worked feature example](examples/feature-example.md)

## Response format
For implementation tasks, report:
- **Approach:** concise architectural reasoning.
- **Changes:** important files and responsibilities.
- **Validation:** exact commands run and their outcomes.
- **Notes:** assumptions, migration steps, or unresolved risks.

Be practical: clean architecture is a means to maintainability and testability, not a reason to add layers that provide no value.
