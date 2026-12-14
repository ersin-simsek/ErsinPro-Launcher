[English](README.md) | [Türkçe](README.tr.md) | [Deutsch](README.de.md)

# ErsinPro

The interface on my Android projector was slow and contained advertisements. Since the device also had limited hardware resources, I wanted to create a lightweight, simple and ad-free home screen.

That is how ErsinPro started. I developed and tested the application using my Yasomi Optive X5 projector, which runs Android 9 and has 1 GB of RAM. The main goals are easy remote-control navigation, application organisation and usability on devices with limited hardware resources.

![ErsinPro home screen with the Entertainment row focused](docs/media/home-v0.2.7-1080p.png)

*English UI on an Android 13 emulator at 1920 × 1080. The same view at 1280 × 720: [720p screenshot](docs/media/home-v0.2.7-720p.png). Third-party app names and icons in screenshots belong to their owners and do not imply affiliation.*

**Java · Android SDK · Android 9 (API 28) and above · v0.2.7-alpha**

## What it does

- Two rows — Entertainment and Apps & Tools — with installed app icons, favourites, custom ordering and a Focus Mode that hides distractions.
- Navigate with a remote: Up/Down between the header and rows, Left/Right inside a row, OK to open an app or Settings. Hold OK on a card, or use **Settings → Manage applications**, to hide/show apps or reorder them.
- English, Turkish and German interface, including dates and greetings.
- Settings are kept locally. The app needs no Internet permission and runs no background service.

## Testing on real hardware

I tested ErsinPro on my physical Yasomi Optive X5 (Android 9, ARMv7, 1 GB RAM, remote control), following HOME and ActivityManager events with ADB and logcat. v0.2.7-alpha starts early through `BOOT_COMPLETED` / `LOCKED_BOOT_COMPLETED` when storage is available, with normal boot completion as fallback. On the device it stayed in the foreground for 120.3 seconds in the recorded run, and Settings, FileManager and Back focus behaviour were checked. The same-signed previous APK is the rollback route. Details: [Compatibility](docs/compatibility.md).

Measured on that X5, the interval from the factory launcher's first draw to ErsinPro's first draw fell from about 91.9 s (v0.2.6-alpha) to 3.627 s (v0.2.7-alpha). This is **not** the total power-button-to-home time, which was not measured. A memory snapshot on v0.2.6-alpha showed about 36 MiB total PSS at that moment. Methods and limits: [Performance](docs/performance.md).

## Building and installing

You need JDK 17, PowerShell 7, Android SDK Platform 34 and Build Tools 34.0.0. Set `ANDROID_HOME` or pass `-SdkRoot` (Windows also checks the standard Android Studio SDK path).

```powershell
./tools/test.ps1
./tools/build.ps1 -Lint
```

This builds `build/ersinpro-debug.apk` with a locally generated debug key on first use. If the Windows Lint launcher fails on a path with spaces, pass `-LintJar` pointing to the SDK's `lib/lint-classpath.jar`.

To install: copy the APK to a USB stick and open it through the projector's file manager, allowing installation from that source if asked. Open ErsinPro from the factory app list and keep the existing HOME selection while testing. Updates in place need the same signing key.

For local UI tests use a disposable emulator with an English system locale: `./tools/test-ui.ps1 -Serial emulator-5554`. CI runs the build, model tests, localisation checks, Lint and remote tests on API 28 (720p) and API 33 (1080p).

## Good to know

- OEM firmware can still intercept the HOME key and open its own launcher, even when ErsinPro is the preferred HOME app. No root or firmware change is needed.
- Implemented today: the home screen, categories, favourites, Focus Mode, hide/show and ordering, and the early-start handling above. Planned later: device profiles, diagnostics and adaptive performance. See the [Changelog](CHANGELOG.md).

## Technical documentation (English)

- [Architecture](docs/architecture.md) · [Compatibility](docs/compatibility.md) · [Performance](docs/performance.md) · [Release process](docs/release.md)

## My contribution

I defined the requirements and design decisions, used AI-assisted development tools during implementation, and tested and improved the application on the physical projector. ErsinPro was developed with assistance from OpenAI Codex.

[Contributing](CONTRIBUTING.md) · [Apache License 2.0](LICENSE)
