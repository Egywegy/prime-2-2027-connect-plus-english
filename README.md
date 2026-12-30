# دروس آدم — Prime 2 (2027) Connect Plus English

تطبيق أندرويد صغير يفتح دروس الإنجليزي الخاصة بآدم من غير إنترنت خالص.

A minimal Android WebView shell that shows the offline lesson app. The lessons,
audio and images are one self-contained HTML file that is packaged into
`app/src/main/assets/adam.html`, so the APK needs no internet permission at all.

- Package: `com.mohamed.adamlessons`
- App name: دروس آدم
- minSdk 24, targetSdk 34
- Current release: v1.0, APK ≈ 53 MB, full-quality audio

## Where the lesson HTML lives

The finished HTML is about 55 MB, which is too big for GitHub's web uploader, so
it is stored split in `full/` as `adam-full.part0 ... part4` (together exactly
55,498,978 bytes). The first build step concatenates them in name order into
`app/src/main/assets/adam.html` and then checks the size and the md5
(`9d5e9107794b9e3a82ec098c95efa989`). If the parts do not add up, the build fails
instead of shipping a broken app.

To ship a new version, replace those five parts with the same split of the new
file, update the expected size and md5 in the workflow, and push to `main`.

## Build

GitHub Actions builds a debug APK on every push to `main` and attaches it to the
`v1.0` release. Locally: `gradle assembleDebug` (JDK 17 + Android SDK 34), after
assembling the HTML as described above.

## Install on the phone

Download `app-debug.apk` from the latest release, tap it, and allow installing
from this source when Android asks.
