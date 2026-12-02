# Architecture rules

## Dependency boundaries

```text
Presentation ───────► Domain ◄─────── Data
                         ▲
                         │
                    App / DI
                 (composition root)
```

- Presentation depends on domain-facing contracts and use cases.
- Data implements domain repository contracts.
- Domain contains business concepts and rules and has no Flutter or infrastructure imports.
- App configures implementations and injects them into consumers.

## Layer responsibilities

| Layer | Owns | Must avoid |
|---|---|---|
| Presentation | Screens, widgets, ViewModels, UI state, UI formatting | HTTP, database queries, business rules |
| Domain | Entities, value objects, repository contracts, use cases, domain failures | Flutter, JSON parsing, plugins, concrete clients |
| Data | DTOs, serialization, mappers, data sources, repository implementations | UI widgets and navigation |
| App / Core | Bootstrap, routing, DI setup, shared infrastructure and cross-cutting utilities | Becoming a dumping ground for feature logic |

## Repository and use-case guidance
- A repository abstracts how domain data is obtained or persisted.
- Keep interfaces in Domain and implementations in Data.
- Use a use case when it names a meaningful business operation, coordinates domain behavior, or is reused. Do not create trivial pass-through classes automatically.
- Data sources should focus on a particular external source (REST API, local database, secure storage).
- Map transport/storage errors at the Data boundary into stable failures understood by Domain or the application.

## ViewModel guidance
- Expose state and user-intent methods; do not expose widgets or BuildContext.
- Do not instantiate API clients, databases, or concrete repositories in a ViewModel.
- Keep state immutable where practical.
- Keep navigation and transient UI effects aligned with the project's existing navigation/state conventions.

## Testing boundaries
- Domain use cases: unit tests with fake repository implementations.
- Data repositories and mappers: unit tests with mocked/fake data sources and representative payloads.
- ViewModels: unit tests for initial, loading, success, empty, error, and retry behavior as applicable.
- Views: widget tests for important rendering and user interactions.
- Prefer fakes for simple deterministic dependencies; mock only where interaction verification is useful.
