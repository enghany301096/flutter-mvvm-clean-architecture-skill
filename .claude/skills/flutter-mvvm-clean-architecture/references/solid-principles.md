# SOLID principles in Flutter

Apply these principles to reduce coupling and improve changeability. Do not turn every class into an interface or abstraction.

## Single Responsibility
A widget renders; a ViewModel coordinates presentation; a repository abstracts domain data access; a data source communicates with one external system. Split a class when it has multiple independent reasons to change.

## Open/Closed
Prefer adding a new implementation behind a stable contract when behavior genuinely varies. Avoid speculative extension points for requirements that do not exist.

## Liskov Substitution
Implementations of a contract must honor its documented behavior, including nullability, error semantics, ordering, and side effects. Do not create fake implementations that violate caller expectations.

## Interface Segregation
Keep contracts focused on the operations their consumers need. Avoid giant repositories or service interfaces that force unrelated dependencies on every consumer.

## Dependency Inversion
High-level business and presentation policies should depend on abstractions, not concrete infrastructure. Inject implementations at the composition root.

## Flutter-specific review prompts
- Does a widget perform network/database work directly?
- Does a ViewModel know about a concrete Dio client, SQL database, or plugin?
- Does Domain import Flutter or serialization packages unnecessarily?
- Are DTO-to-entity conversions explicit and testable?
- Can a feature's core behavior be tested without pumping a widget or making a network request?
- Is an abstraction solving a real boundary, or only adding indirection?
