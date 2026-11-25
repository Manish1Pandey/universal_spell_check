## 0.1.3

* Flutter 3.50 compatibility: silence the `package:flutter/material.dart` and `package:flutter/cupertino.dart` deprecations (the `material_ui`/`cupertino_ui` migration would break apps still on the framework's libraries). No behaviour change.

## 0.1.2

* Homepage and README now link to the package's documentation page on flutterdev.in. No code changes.

## 0.1.1

* Documentation only: added a demo GIF showing misspellings underlined and a suggestion applied. No code changes.

## 0.1.0

* Initial release.
* `UniversalSpellCheckService`, a `SpellCheckService` for every platform:
  NSSpellChecker (macOS), ISpellChecker (Windows 8+), Enchant-2 loaded at
  runtime (Linux), a pure-Dart Hunspell engine (web and fallback), and
  Flutter's `DefaultSpellCheckService` (Android/iOS).
* Pure-Dart Hunspell engine: PFX/SFX with cross products and continuation
  classes, FLAG char/long/num/UTF-8, AF, TRY, KEY, REP, MAP, ICONV/OCONV,
  KEEPCASE, NOSUGGEST, FORBIDDENWORD, NEEDAFFIX, ONLYINCOMPOUND,
  COMPOUNDRULE, BREAK; edit-based and n-gram suggestions.
* Runs in a background isolate on native platforms; yields to the event loop
  on the web.
* Bundled SCOWL en_US dictionary (size 60) with its license.
* `UniversalSpellCheck.configuration()`, a suggestions toolbar for desktop,
  and a context menu builder with suggestions and "Ignore".
