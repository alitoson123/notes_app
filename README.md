# Notes App

A simple offline notes app built with Flutter and Hive.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white) ![Bloc](https://img.shields.io/badge/State-Bloc%2FCubit-5A45FF) ![Hive](https://img.shields.io/badge/Local%20DB-Hive-FFB300)

## Features

- Create, edit and delete notes
- Choose a color for each note
- See the date each note was created
- Everything stays on the device, with no account or internet connection
- Dark theme

## How it works

Notes are stored as typed `NotesModel` objects in a Hive box. `AddNotesCubit` saves new notes and `ReadNotesCubit` refreshes the list after each change.

```text
lib/
├── Cubits/     add and read notes
├── Models/     NotesModel and its Hive adapter
├── Views/      home and edit screens
└── Widgets/    note card, color picker, input form
```

## Getting started

You need the Flutter SDK (Dart 3.6.2 or newer) and an Android or iOS device or emulator.

```bash
git clone https://github.com/alitoson123/notes_app.git
cd notes_app
flutter pub get
flutter run
```

If you change `NotesModel`, regenerate its adapter:

```bash
dart run build_runner build --delete-conflicting-outputs
```

## Author

**Ali Toson**, Flutter developer · [Portfolio](https://ali-toson.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ali-toson/) · [GitHub](https://github.com/alitoson123)
