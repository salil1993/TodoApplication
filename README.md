# TodoApplication

A simple Android to-do list app with local sign-up and sign-in.

> **Note:** This is a learning/demo project from my early Android days, kept here as a portfolio sample. It is not published on the Play Store. Credentials are stored locally in plain text in SQLite, so it is not suitable for real use.

## Features

- Register with name, email and password (fields validated, email format checked).
- Log in with email and password; the logged-in state is remembered with SharedPreferences so the next launch goes straight to the task list.
- Add a task with a title and a due date chosen from a date picker.
- Tasks are listed newest first, and each can be marked Done or left Pending from a dialog; the task list has an empty-state view.
- A task can be deleted from the list.
- All data is stored on the device in SQLite (one table for tasks, one for users).

## Tech stack

- Language: Java
- Min SDK 16, target/compile SDK 29
- Android Gradle Plugin 4.0.0, Gradle 6.1.1 wrapper
- Libraries: AndroidX AppCompat 1.1.0, ConstraintLayout 1.1.3, Material Components 1.1.0, Lifecycle Extensions 2.2.0, Gson 2.8.6
- Storage: Android SQLite (`SQLiteOpenHelper`) and SharedPreferences
- Tests: only the default Android Studio example unit/instrumented test stubs

## Build and run

1. Clone the repository: `git clone https://github.com/salil1993/TodoApplication.git`
2. Open the project folder in Android Studio (File > Open).
3. Let Gradle sync, then pick an emulator or a connected device and press Run.

The project uses an older Android Gradle Plugin, so a recent Android Studio may ask you to upgrade the plugin or use a compatible JDK.

## Project structure

```
app/src/main/java/com/deftskill/todoapplication/
  ui/          LoginActivity (launcher), RegisterActivity, MainActivity (task list)
  Model/       Todo, User
  db/          SQLite contract and helper
  util/        PrefsManager (SharedPreferences wrapper), Constants
```

## Known limitations

- Passwords are stored unhashed.
- Tasks are not separated per user.
- There is no logout action.

## Author

Salil Samdarshy - https://github.com/salil1993
