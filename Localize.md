## Translate

Translation files are located in the `lib/l10n` directory. They use the [`arb` file format](https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization).

In the keys, avoid using reserved Dart words (like `new`) or special characters that can't be included in a Dart variable name (like `-`).

To check for untranslated keys, generate them and look in the `lib/l10n/untranslated.txt` file.

## Generate

Generate the keys with : `flutter gen-l10n`.
