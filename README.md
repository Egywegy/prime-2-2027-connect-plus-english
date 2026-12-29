# دروس آدم — Prime 2 (2027) Connect Plus English

تطبيق أندرويد صغير يفتح دروس الإنجليزي الخاصة بآدم من غير إنترنت خالص.

A minimal Android WebView shell that shows the offline lesson app. The whole
app (lessons, audio and images) is one self-contained HTML file inside
`app/src/main/assets/adam.html`, so the APK needs no internet permission at all.

- Package: `com.mohamed.adamlessons`
- App name: دروس آدم
- minSdk 24, targetSdk 34

## Build

GitHub Actions builds a debug APK on every push to `main` and attaches it to the
`v1.0` release. Locally: `gradle assembleDebug` (JDK 17 + Android SDK 34).

## Install on the phone

Download `app-debug.apk` from the latest release, tap it, and allow installing
from this source when Android asks.
