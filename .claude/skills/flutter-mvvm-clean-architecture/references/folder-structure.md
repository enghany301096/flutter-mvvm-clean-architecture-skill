# Feature-first folder structure

Adapt names to the repository's conventions; this is a guide, not a mandate.

```text
lib/
  app/
    app.dart
    router/
    di/
  core/
    errors/
    network/
    storage/
    utils/
    widgets/
  features/
    auth/
      data/
        data_sources/
          remote/
          local/
        models/
        mappers/
        repositories/
      domain/
        entities/
        repositories/
        use_cases/
      presentation/
        view_models/   # or blocs/, cubits/, providers/ per project
        screens/
        widgets/
    profile/
      data/
      domain/
      presentation/
```

## Placement rules
- Put code used by one feature inside that feature.
- Move code to `core/` only when it is genuinely cross-feature infrastructure or a shared primitive.
- Keep shared design-system components separate from feature-specific widgets when the project has a design system.
- Keep route registration and dependency wiring in the established app-level locations.
- Do not create empty folders or placeholder abstractions.
- If a project already uses `presentation/bloc`, `application/`, or another consistent naming convention, preserve it rather than renaming everything.

## Naming
Use descriptive names that communicate intent:
- `LoginViewModel`, `LoginState`, `LoginScreen`
- `User` for a domain entity; `UserDto` or `UserModel` for a transport model, according to local convention
- `AuthRepository` for the domain contract; `AuthRepositoryImpl` for its data implementation
- `LoginUseCase` for a meaningful domain operation
- `AuthRemoteDataSource` for a remote source

Avoid ambiguous names such as `Helper`, `Manager`, or `Utils` when a more specific responsibility can be named.
