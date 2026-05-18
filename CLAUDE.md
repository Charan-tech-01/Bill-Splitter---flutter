# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Flutter app that splits a restaurant bill. The user photographs a receipt, the image is sent to the Gemini API for line-item extraction, and the user reviews/edits items before assigning them to people.

Targets all Flutter platforms (android/ios/web/windows/macos/linux scaffolding is present). The Gemini call branches on `kIsWeb` because `image_picker` returns a blob URL on web vs. a file path on mobile/desktop.

## Commands

```bash
flutter pub get                      # install deps; rerun after pubspec.yaml or .env changes
flutter run                          # run on default device
flutter run -d chrome                # run on web
flutter analyze                      # lint (uses package:flutter_lints/flutter.yaml)
flutter test                         # all tests
flutter test test/widget_test.dart   # single test file
flutter test --name "smoke"          # filter by test name
```

The `.env` file is declared as a bundled asset in [pubspec.yaml](pubspec.yaml). After editing `.env`, do a full restart (not hot reload) and re-run `flutter pub get` if assets aren't picked up.

## Architecture

Three files do all the work:

- [lib/main.dart](lib/main.dart) — entire UI. No state management library; each screen is a `StatefulWidget` managing its own state and passing data forward via constructor args.
- [lib/gemini_service.dart](lib/gemini_service.dart) — REST client for `gemini-2.5-flash` via `generativelanguage.googleapis.com/v1beta`. Sends image as base64 `inline_data`, parses a JSON-only response, strips markdown code fences if the model adds them. `BillItem` has two factories — `BillItem.fromJson` for the Gemini response shape (uses `item_name`, generates an id) and `BillItem.fromStoredJson` for round-tripping the persisted form (preserves the original id).
- [lib/storage.dart](lib/storage.dart) — SharedPreferences-backed persistence for bill history and settings. Exposes two global `ValueNotifier`s (`billHistoryNotifier`, `themeModeNotifier`) watched by the UI.

Screen flow (push-based navigation, no router):

```
HomeScreen → ReviewScreen(imagePath) → PeopleScreen → AssignScreen → SummaryScreen
```

- `ReviewScreen` calls `GeminiService.extractBill()` in `initState`, shows a loading spinner; subtotal is computed from items, total = subtotal + tax + tip. Tax/tip are independently editable.
- `AssignScreen` holds the assignment state: `Map<String itemId, Set<String> personNames>`. Each item card shows a `FilterChip` per person plus an "Everyone" action chip. Items can be assigned to multiple people; cost splits equally among them. The "See summary" button is disabled until every item has at least one assignee.
- `SummaryScreen` uses two top-level pure functions: `computeBillBreakdown()` returns `Map<String, PersonBill>`, and `formatBillSummary()` turns the same inputs into shareable plain text. Tax/tip are split **proportionally to each person's item subtotal**, with an equal-split fallback if the bill subtotal is 0. "Done" pops back to `HomeScreen` via `Navigator.popUntil(..., (r) => r.isFirst)`.

`BillItem` carries a stable `id` (assigned by an auto-incrementing static counter in `BillItem`'s constructor, or preserved across edits via `copyWith`). The id is used as the `Dismissible` key and as the assignment map's key — don't switch back to list-index keys.

### Dialogs

`ItemFormDialog` and `AmountFormDialog` are `StatefulWidget`s — controllers and `GlobalKey<FormState>` are owned by the dialog `State` (initState/dispose), not by ad-hoc try/finally inside the caller. **Do not** revert to declaring `GlobalKey<FormState>()` inside `showDialog`'s caller scope — the previous version triggered an `_dependents.isEmpty is not true` assertion when the keyed `Form` deactivated while `TextFormField`s still depended on it. Validation is done via `TextFormField.validator`; inline error text and Save-blocking come for free.

### Sharing

`SummaryScreen`'s share icon opens a bottom sheet with three options:

- **Share as text** — `Share.share()` from `share_plus` (v10.x legacy API; `SharePlus.instance` was introduced in v11+).
- **Copy to clipboard** — `Clipboard.setData()`, snackbar confirms.
- **Share as image** — captures a `RepaintBoundary` (key `_captureKey`) via `RenderRepaintBoundary.toImage(pixelRatio: 3.0)`, then on mobile/desktop writes the PNG to `getTemporaryDirectory()` and shares the file; on web uses `XFile.fromData()`. The captured area includes a "Bill split — ₹total" header so screenshots have context.

All three actions are wrapped in try/catch and surface failures as a `SnackBar`. If you see `MissingPluginException(... on channel dev.fluttercommunity.plus/share)`, the share_plus native plugin wasn't registered — run `flutter clean && flutter pub get && flutter run`. Hot reload only picks up Dart changes; new plugins require a full native rebuild.

The grand total appears twice on `SummaryScreen` by design — once inside the captured boundary (for screenshots), once in the bottom bar (for live UI). Tests that count its occurrences should expect `findsNWidgets(2)`.

### Currency precision

Two top-level helpers:

- `fmtMoney(amount)` → `'₹${amount.toStringAsFixed(2)}'` — used for **everything except the bill's grand total**: line items, subtotal, tax, tip, per-person totals, line shares, tax shares, tip shares.
- `fmtTotal(amount)` → `'₹${amount.toStringAsFixed(0)}'` — used **only for the bill's grand total** (the "Total" row on `ReviewScreen`, the header inside `SummaryScreen`'s `RepaintBoundary`, the "Grand total" row in the bottom bar, and the "Bill split — Total ₹X" line in `formatBillSummary`).

The rationale: real restaurants round the final total but show line-item precision on the receipt. Following that convention means the displayed grand total can differ from `sum(per-person totals)` by a few paise — that's expected, the math underneath is exact, only the display rounds.

Per-person amounts intentionally stay at 2dp so each person sees their accurate share. If you want to round those too, call `fmtTotal` instead of `fmtMoney` at those sites — but don't add another threading mechanism; pick one mode and stick with it.

### Theme

Warm restaurant palette via `ColorScheme.fromSeed(seedColor: Color(0xFFB45309))` (terracotta/deep amber). `_buildTheme(Brightness)` produces both `_lightTheme` (cream surface, `#FAF6F0`) and `_darkTheme` (deep-coffee surface, `#1A1714`) from the same seed. `BillSplitterApp` watches `themeModeNotifier` (from storage.dart) and sets `MaterialApp.themeMode` accordingly — toggle is a 3-way cycle (system / light / dark) in HomeScreen's AppBar, persisted by `SettingsService.setThemeMode`.

Custom themes (`CardTheme`, `AppBarTheme`, `FilledButtonTheme`, `ChipTheme`, `ListTileTheme`) live in `_buildTheme` — don't override colors per-widget; let the theme drive.

Per-person avatars on `SummaryScreen` use `colorForPerson(name)` which deterministically picks from `_personPalette` (6 warm hues). Stable across sessions because the hash is the sum of code units — same name → same colour.

### History

`SummaryScreen` auto-saves to `BillHistoryService` in `initState` when `saveToHistory: true` (the default). Set `saveToHistory: false` when re-opening a bill from history — `HomeScreen._openSavedBill` does this — to avoid inserting duplicates.

`BillHistoryService` keeps `billHistoryNotifier` in sync with disk. The UI watches the notifier via `ValueListenableBuilder`, so add/delete updates appear instantly without manual reload. JSON encoding lives on `SavedBill`; `assignments` (Set values) become `List`s in JSON and are restored to `Set`s on read.

Corrupted JSON in SharedPreferences is treated as "start fresh" (caught in `BillHistoryService.load`) — history is non-critical UX, never crash the app over it. Same principle applies in `_autoSave`: errors are swallowed silently.

### Mobile/desktop view toggle

Global `ValueNotifier<bool> mobileViewMode` (top-level in main.dart) drives `MaterialApp.builder`. When `true` **and** the available width > 420px, the app renders inside a centered 414×896 frame on a dark backdrop — a simulated mobile preview for desktop/web. The toggle button (`_ViewModeToggle`) lives in `HomeScreen`'s AppBar; the icon shows the *target* state (smartphone = "tap to enter mobile view"). The notifier is global by design so the toggle persists across navigation; tests should reset it via `addTearDown` if they touch it.

## Configuration

Requires `.env` in the project root with `GEMINI_API_KEY=...`. `main()` calls `dotenv.load()` before `runApp`; missing key throws at first Gemini call, not at startup.

## Known gotchas

- Prices/totals are formatted with `₹` (INR) hardcoded throughout the UI.
- The Gemini call hardcodes `mime_type: 'image/jpeg'` even though `image_picker` may return PNG/HEIC — usually fine but can fail on edge formats.
- Widget tests pump `BillSplitterApp` (or a specific screen) directly, bypassing `main()` and therefore `dotenv.load()`. Don't add tests that exercise `GeminiService` without first calling `dotenv.testLoad(fileInput: '...')`.
