# Marvel HQ · Flutter catalog

A legacy Dart and Flutter catalog with comic details and a cart. The [manifest](marvel_hq-master/pubspec.yaml) requires Dart 2.7 or later, below 3.0. Choose a compatible Flutter SDK.

## Terminal

Run these commands from the repository root.

```sh
cd marvel_hq-master
flutter --version
flutter pub get
flutter analyze
# With a configured device and the required services available
flutter run
```

## Development notes

Trace an item from `lib/services/api.dart` into `lib/model/comic.dart`, then through `lib/controller/comicsController.dart` to `lib/view/details.dart`. If a title disappears on the details screen, inspect the object passed to that screen before repeating the HTTP request.

The Firebase and HTTP dependencies are old. Check service availability and supply your own development credentials. Keep secrets out of commits.
