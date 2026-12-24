# SORI Flutter Example

Minimal Flutter app that uses `sorisdk_flutter` to listen for SORI audio
recognition events and render recognized campaigns as cards.

The lockfile selects [`sorisdk_flutter` 0.7.4](https://pub.dev/packages/sorisdk_flutter/versions/0.7.4)
from pub.dev. It bundles SORI SDK 5.4.3 for both Android and iOS.

## Requirements

- Flutter with Dart `^3.11.0` (tested with Flutter 3.41.1)
- Android Studio with its bundled JDK 25 runtime
- Android API level 24 or later
- iOS 13.0 or later
- SORI `app_id` and `secret_key` from SORI Console

Keep Flutter's JDK override unset so Flutter and Gradle use Android Studio's
bundled JDK. The project-local Gradle daemon criteria select Java 25 without a
machine-specific installation path. The Java and Kotlin 17 settings under
`android/` are bytecode compatibility targets, not a JDK runtime requirement.

Do not commit real SORI credentials. This example reads them from
`--dart-define` values, which avoids source-control disclosure but still compiles
the values into the app. Do not treat build-time injection or code obfuscation
as perfect protection from binary extraction. Before distributing a production
app, apply application-specific protection and credential-rotation controls
appropriate to your threat model.

## Setup

```bash
flutter pub get
```

Run the app with your SORI credentials:

```bash
flutter run \
  --dart-define=SORI_APP_ID=your-application-id \
  --dart-define=SORI_SECRET_KEY=your-secret-key
```

For Android, the Flutter plugin merges the required microphone, network,
foreground-service, and notification declarations. `startRecognition()` asks
for microphone permission when needed. If your Android 13+ product flow must
show the foreground-service notification normally, request notification
permission before starting recognition.

For iOS, this project includes `NSMicrophoneUsageDescription`. Background audio
mode is not enabled because this boilerplate keeps the example focused on the
foreground recognition flow.

## Implementation

The main implementation is in `lib/main.dart`.

- Creates `SORIAudioRecognizer` with `SORI_APP_ID` and `SORI_SECRET_KEY`.
- Subscribes to `recognizer.events` before recognition starts.
- Uses the floating mic button to call `startRecognition()` and
  `stopRecognition()`.
- Uses the app bar sync button to call `updateDatabase()`.
- Renders `event.campaign` or campaign payloads as cards with image, title,
  description, marker, and action affordance.
- Calls `handleActionUrl()` when a campaign card with an action URL is tapped.

### Microphone recovery

A long session may emit `STARTED` only once. Keep listening to
`recognizer.events` throughout the session. If the SDK recovers microphone
input, it continues delivering results through the same subscription.
If recovery fails permanently, the SDK sends an `error` event followed by
`stateChanged` with `STOPPED`. Tap the mic button to start again.

Reference: <https://docs.soriapi.com/integration/flutter>
