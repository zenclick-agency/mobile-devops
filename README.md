# DeVOps Mobile — zenclick/mobile-devops

Comprehensive README for a Flutter mobile project with a DevOps mindset.
This document covers project structure, developer setup, build & release
commands, CI/CD recommendations, and troubleshooting notes.

## Table of contents
- Project overview
- Quick start
- Project structure
- Development (local run & env)
- Building & releasing (Android / iOS / Web)
- CI/CD recommendations
- Testing & quality
- Troubleshooting
- Contributing
- License

## Project overview

This repository contains a Flutter app (Android, iOS, Web, Desktop) used by
the zenclick team. The repo is organised to make local development easy and
to enable automation for builds, tests, and releases (CI/CD).

Goals for this README:
- Provide a fast way for developers to setup and run the app locally.
- Document recommended CI/CD flows and build commands to deploy releases.
- Highlight where secrets, environment variables and keys live.

## Quick start

Prerequisites:
- Flutter SDK (stable). See https://docs.flutter.dev/get-started/install
- Android SDK / Android Studio (for Android builds)
- Xcode (for iOS builds, macOS required)
- Node / npm only if you use additional tooling locally (optional)

Clone and bootstrap:

```bash
git clone git@github.com:marouanedbibih/mobile-devops.git
cd mobile-devops
flutter pub get
```

Run the app on a device or emulator:

```bash
flutter run
```

Run tests:

```bash
flutter test
```

## Project structure (key files & folders)

- `lib/` — Flutter app source code (screens, services, models, utils).
- `android/`, `ios/`, `linux/`, `macos/`, `windows/`, `web/` — platform folders.
- `assets/` — images, icons and other static assets.
- `test/` — unit and widget tests.
- `analysis_options.yaml` — Dart analyzer / linter rules.
- `pubspec.yaml` — dependencies and assets.
- `.env` or `dotenv/` — environment files (not checked in; see ENV section).

## Development: environment & local configuration

Environment variables and secrets
- This project uses a `dotenv/` folder (seen in the repo). Do NOT commit
	secrets. Keep `.env` files local or use platform secret stores (GitHub
	Secrets, Bitrise/Codemagic environment variables, etc.).

Local dev steps
1. Install Flutter and platform SDKs.
2. Copy the example env file (if provided):

```bash
cp dotenv/.env.example dotenv/.env
# edit dotenv/.env with local values
```

3. Get dependencies and run:

```bash
flutter pub get
flutter run
```

## Building & releasing

Android
- Debug build:

```bash
flutter build apk --debug
```

- Release build (recommended to sign via CI or use Gradle keystore):

```bash
flutter build appbundle --release
```

iOS (macOS only)
- Debug:

```bash
flutter build ios --debug
```

- Release (use Xcode or `xcodebuild` on CI; consider using Fastlane for
	automated code signing and upload to TestFlight/App Store):

```bash
flutter build ipa --release
```

Web

```bash
flutter build web --release
```

Notes on signing & credentials
- Keep keystore files and signing credentials out of the repo. On CI store
	them in encrypted secrets/secure storage and inject at build time.

## CI/CD recommendations (DevOps guidance)

Suggested pipeline responsibilities:
- lint and static analysis (run `flutter analyze` / `flutter format --set-exit-if-changed`)
- unit & widget tests (`flutter test`)
- build artifacts for distribution (Android App Bundle, iOS IPA)
- integration with distribution (Firebase App Distribution, Play Store, TestFlight)

Example GitHub Actions (high-level):
- jobs:
	- analyze (flutter analyze)
	- test (flutter test)
	- build (flutter build appbundle / ipa) — runs on `main` or release tags
	- release (upload artifacts to Play Store / TestFlight) — gated by tag

Use Fastlane for iOS to simplify code signing, screenshots and uploads.
Use `supply` or the Google Play Developer API to upload Android artifacts.

CI secrets (store securely):
- `KEYSTORE_BASE64` / `KEYSTORE_PASSWORD` (Android signing)
- `MATCH` or Apple signing credentials (for Fastlane/iOS)
- API tokens (Google Play / App Store Connect / Firebase)

## Testing & quality gates

- Unit & widget tests: `flutter test`
- Integration tests: use `flutter drive` or the newer `integration_test` package
- Linting: `flutter analyze` (respects `analysis_options.yaml`)
- Formatting: `flutter format .` (CI should enforce)

Tip: Fail the pipeline early on analysis/lint failures to keep the repo healthy.

## Troubleshooting

- If `flutter pub get` fails: run `flutter clean` then try again.
- Android build signing errors: verify keystore paths and CI secret injection.
- iOS signing errors: ensure correct provisioning profile and team ID; use
	Fastlane match or automatic signing in Xcode.

## Useful commands

- Get dependencies: `flutter pub get`
- Run analyzer: `flutter analyze`
- Run tests: `flutter test`
- Build Android AAB: `flutter build appbundle --release`
- Build iOS IPA: `flutter build ipa --release` (macOS + proper signing)

## Contributing

1. Open an issue for non-trivial changes.
2. Create a topic branch and send a pull request.
3. Ensure CI passes (analysis, tests, builds) before merge.

## Next steps & Helpful additions

- Add a GitHub Actions workflow example in `.github/workflows/` for:
	- PR checks (analyze + test)
	- Release pipeline (build + upload on tag)
- Add a `fastlane/` setup for iOS releases (optional but recommended).

## License

Specify your project license here (e.g., MIT). If unknown, add a `LICENSE`
file at the repository root.

---

If you want, I can also:
- Add a GitHub Actions workflow stub (PR checks + release) to the repo.
- Add an example `.env.example` file to the `dotenv/` folder.

Completion summary
- Rewrote `README.md` to focus on developer setup and DevOps practices.

