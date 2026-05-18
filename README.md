# Bill Splitter

A Flutter app that splits restaurant bills with OCR. Snap a photo of the receipt — Gemini extracts the line items, tax, and tip; you assign items to people; the app computes per-person shares with proportional tax/tip allocation.

## Features

- **Receipt OCR** via Gemini 2.5 Flash — items, tax, tip parsed from a photo
- **Multi-person item sharing** — split shared dishes equally between any subset of people
- **Proportional tax/tip** — heavier eaters pay more tax, by share of subtotal
- **Bill history** — completed splits saved locally, browsable and swipe-to-delete
- **Light & dark themes** — warm terracotta palette, follows system by default
- **Share the split** — native share sheet (text), screenshot image, or copy to clipboard
- **Mobile preview** — toggle a constrained mobile frame when running on desktop or web

## Setup

```bash
flutter pub get
```

Copy `.env.example` to `.env` and paste your Gemini API key:

```bash
cp .env.example .env
# then edit .env and put your key after GEMINI_API_KEY=
```

Get a free key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).

## Run

```bash
flutter run                  # default device
flutter run -d chrome        # web
flutter run -d windows       # desktop
```

## Test

```bash
flutter test                            # all tests
flutter test test/widget_test.dart      # single file
flutter analyze                         # lint
```

## Architecture

See [CLAUDE.md](CLAUDE.md) for the codebase tour — screen flow, currency precision, share internals, theme system, and history persistence.
