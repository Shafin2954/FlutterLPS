# Live Parade State: Flutter UI

An early Flutter mock-up of the interface for a cadet college parade-state app: a side menu (Home, Houses, Forms, Login, Settings) built with `easy_sidemenu`, plus the college and house artwork.

It is a UI experiment only. The menu pages are placeholders and nothing is saved or loaded.

## Run it

The repo holds only the source and assets, so add it to a fresh Flutter project:

```bash
flutter create lps
```

Copy `pubspec.yaml` and `assets/` into `lps/`, and `main.dart` into `lps/lib/`. Then, inside `lps/`:

```bash
flutter pub get
flutter run
```
