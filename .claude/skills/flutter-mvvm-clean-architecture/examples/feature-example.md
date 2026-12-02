# Worked example: loading a user profile

This is a conceptual example. Adapt syntax and state-management APIs to the packages already used by the project.

## Domain

```dart
class User {
  const User({required this.id, required this.name});

  final String id;
  final String name;
}

abstract interface class UserRepository {
  Future<User> getUser(String id);
}

class GetUser {
  const GetUser(this.repository);

  final UserRepository repository;

  Future<User> call(String id) => repository.getUser(id);
}
```

## Data

```dart
class UserDto {
  const UserDto({required this.id, required this.name});

  final String id;
  final String name;

  factory UserDto.fromJson(Map<String, dynamic> json) => UserDto(
        id: json['id'] as String,
        name: json['name'] as String,
      );

  User toEntity() => User(id: id, name: name);
}

class UserRepositoryImpl implements UserRepository {
  UserRepositoryImpl(this.remoteDataSource);

  final UserRemoteDataSource remoteDataSource;

  @override
  Future<User> getUser(String id) async {
    final dto = await remoteDataSource.fetchUser(id);
    return dto.toEntity();
  }
}
```

The remote data source owns HTTP details and returns a DTO. The repository maps the DTO into a domain entity. Production code should also map transport failures into the project's agreed failure model.

## Presentation

```dart
sealed class ProfileState {
  const ProfileState();
}

class ProfileInitial extends ProfileState {
  const ProfileInitial();
}

class ProfileLoading extends ProfileState {
  const ProfileLoading();
}

class ProfileLoaded extends ProfileState {
  const ProfileLoaded(this.user);
  final User user;
}

class ProfileFailure extends ProfileState {
  const ProfileFailure(this.message);
  final String message;
}
```

A project-specific ViewModel (Cubit, Notifier, ChangeNotifier, etc.) receives `GetUser` through injection, emits loading, calls the use case, then emits loaded or failure. The screen observes the state and renders the appropriate UI. It must not call the remote data source directly.

## Tests to add
- Use-case test with a fake `UserRepository`.
- Repository test verifying DTO mapping and failure conversion.
- ViewModel tests for loading → loaded and loading → failure.
- Widget test confirming the screen renders loading and profile content.

The example intentionally omits framework-specific wiring so it can be adapted to the project's existing stack.
