## Translate

Translation files are located in the `assets/translations` directory.

> Warning: In the keys, avoid using reserved Dart words (like `new`) or special characters that can't be included in a Dart variable name (like `-`).

## Generate

Generate the keys with : `dart run easy_localization:generate --source-dir ./assets/translations --format keys --output-dir ./lib/utils/localization --output-file locale_keys.g.dart`.

