# Veltrix Sports

Flutter app for a coaching, events and ticketing platform. Three verticals share one account and one payment identity:

| Vertical | What it covers |
|---|---|
| **Training** | Running, cycling and triathlon plans — B2C subscriptions and B2B coaching, with AI plan generation and device sync |
| **Events** | Event listing, registration, live tracking and results |
| **Ticketing** | Self-serve organiser tools, a public marketplace, QR check-in, commission handling and payouts |

## Stack

Flutter · Dart · Riverpod · go_router · Dio · Firebase (core, messaging) · flutter_secure_storage · Lottie · flutter_screenutil

## Quick start

```bash
flutter pub get
flutter run
```

Firebase configuration is required for messaging. Add your own
`android/app/google-services.json` / `ios/Runner/GoogleService-Info.plist`
before running on a device.

## Documentation

The repository keeps the full product record alongside the code:

- [Project summary](PROJECT_SUMMARY.md) — product scope and verticals
- [Feature specifications](FEATURE_SPECIFICATIONS.md) — 45+ features with acceptance criteria
- [Database schema](DATABASE_SCHEMA.md) · [API documentation](API_DOCUMENTATION.md)
- [Roadmap](ROADMAP.md) · [Sprint plan](SPRINT_PLAN_2_WEEKS.md)
- [Testing strategy](TESTING_STRATEGY.md) · [Security checklist](SECURITY_CHECKLIST.md)
- [App Store guide](APP_STORE_GUIDE.md) · [Deployment guide](DEPLOYMENT_GUIDE.md)

## Web companion

The analytics and marketing web app lives in
[veltrix-sports-web](https://github.com/BezaleelPaul/veltrix-sports-web).

## Status

Active development. Planning documents live at the repository root; application
code is under `lib/`.
