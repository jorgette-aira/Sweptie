# sweptie

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

### Project Structure
```
lib/
├── main.dart                  # App entry point, theme setup, bottom nav
├── models/
│   └── screenshot_item.dart   # Data model for a single screenshot
├── screens/
│   ├── home_screen.dart       # Library tab (grid of screenshots + category filters)
│   ├── search_screen.dart     # Search tab (full-text search via OCR'd text)
│   ├── detail_screen.dart     # Single screenshot view + keep/delete action
│   └── suggestions_screen.dart# Cleanup tab (suggests old/unclassified screenshots to delete)
├── services/
│   ├── database_service.dart  # SQLite database (sqflite) — stores all screenshot metadata
│   ├── gallery_service.dart   # Photo gallery access (photo_manager), syncs new screenshots
│   ├── ocr_service.dart       # Google ML Kit OCR — extracts text from images
│   └── category_service.dart  # Classifies screenshots into categories based on OCR text
└── widgets/
    └── screenshot_card.dart   # Reusable card widget shown in the grid
```
