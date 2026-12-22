# Waste Management Tracking App

A Flutter UI prototype for coordinating waste-collection services. It explores separate dashboards and navigation for facility owners, drivers, login masters and administrators.

## Workflows implemented in the UI

| Role | Screens |
| --- | --- |
| Facility owner | Request creation/history, trip details, settings, profile and notifications |
| Driver | Assigned trips, trip history, earnings summary, distance/fuel and support |
| Login master | Request assignment, drivers/vehicles, attendance, collection and performance reports |
| Admin | User management, charts, reporting and notifications |

Login, signup, password recovery and role-selection screens connect to the role dashboards. The app uses Flutter and Dart, with chart and PDF packages, local notifications, permission handling and QR widgets.

## Code map

- `lib/main.dart`: application routes and initial login view.
- `lib/screens/`: screen implementations organized by role.
- `pubspec.yaml`: dependencies and assets.
- `test/widget_test.dart`: starter widget test.

## Run locally

Install Flutter with Dart 3.x, enable a suitable SDK/emulator, then:

```bash
flutter pub get
flutter run
```

Use `flutter analyze` and `flutter test` for a local check. Some dashboards and metrics contain fixture data; the current UI does not establish complete live backend integration. The related backend is [waste_management_server_code](https://github.com/suman1406/waste_management_server_code). Review that repository's startup cautions before using it alongside the app.

This is a UI prototype; data persistence, role authorization and platform-specific permissions require further verification. No runtime build or integration test was performed in this documentation review.
