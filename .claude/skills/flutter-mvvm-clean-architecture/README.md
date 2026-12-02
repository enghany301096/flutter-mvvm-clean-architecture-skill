# Flutter MVVM + Clean Architecture — Claude Code Skill

A practical Claude Code skill for building and reviewing Flutter apps with feature-first MVVM and Clean Architecture.

## Install in a project

Copy the `.claude/skills/flutter-mvvm-clean-architecture` directory into the root of your Flutter repository:

```text
your_flutter_app/
  .claude/
    skills/
      flutter-mvvm-clean-architecture/
        SKILL.md
        references/
        examples/
```

Claude Code can then use the skill when a task matches its description. You can also ask explicitly:

> Use the flutter-mvvm-clean-architecture skill to review this feature and propose a safe incremental refactor.

## Principles
- Feature-first organization
- MVVM with the project's existing state-management solution
- Clean Architecture dependency boundaries
- SOLID applied pragmatically
- Dependency injection and testability
- Incremental, compatibility-preserving refactoring

See `SKILL.md` for the full instructions and the `references/` directory for detailed guidance.

## Compatibility
The skill is framework- and state-management-agnostic. It instructs Claude to inspect the project first and preserve established conventions rather than forcing a package migration.
