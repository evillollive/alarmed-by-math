<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
    <img src="docs/assets/logo.svg" alt="Alarmed by Math" width="360">
  </picture>
</p>

<p align="center">
  <b>An alarm clock that gives your brain a reason to wake up.</b>
</p>

<p align="center">
  <a href="https://github.com/evillollive/alarmed-by-math/releases/latest"><img src="https://img.shields.io/github/v/release/evillollive/alarmed-by-math" alt="Latest source release"></a>
  <img src="https://img.shields.io/badge/Swift-5-F05138?logo=swift&logoColor=white" alt="Swift 5">
  <img src="https://img.shields.io/badge/SwiftUI-007AFF?logo=swift&logoColor=white" alt="SwiftUI">
  <img src="https://img.shields.io/badge/iOS-17%2B-000000?logo=apple&logoColor=white" alt="iOS 17+">
  <img src="https://img.shields.io/badge/dependencies-none-2ea44f" alt="No dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/evillollive/alarmed-by-math" alt="License: AGPL v3"></a>
  <a href="https://evillollive.github.io/alarmed-by-math/privacy.html"><img src="https://img.shields.io/badge/privacy-no%20tracking-8A2BE2" alt="Privacy: no tracking"></a>
</p>

# Alarmed by Math

Alarmed by Math is a small, focused iOS alarm app built with Swift and SwiftUI.
When an alarm goes off, open the app and solve a configurable math challenge to
complete it. Choose whether audio keeps ringing while you solve or pauses with
a scheduled re-ring. System controls and iOS restrictions still apply; the app
does not provide an unbreakable math gate or guarantee that you will wake up.

<p align="center">
  <img src="docs/assets/demo-preview.svg" alt="Three phone screens: an alarm list, a full-screen ringing alarm, and a math challenge you must solve to dismiss it" width="900">
</p>

> Curious where this is headed? See the [**Roadmap**](ROADMAP.md).

## Quick start

1. Clone the repo:
   ```bash
   git clone https://github.com/evillollive/alarmed-by-math.git
   ```
2. Open `AlarmedByMath.xcodeproj` in Xcode
3. Build and run on a simulator or device
4. Grant alarm access on iOS 26.1+, or notification access on older supported versions

That's it. No dependencies, no pods, no package manager fuss.
If access is denied or scheduling fails, the alarm list shows recovery guidance
and a retry action. A saved alarm is not a guarantee that the system scheduled it.

## Release status

**[v1.7.0](https://github.com/evillollive/alarmed-by-math/releases/tag/v1.7.0),
build 6** is a source-code release dated October 1, 2026. It includes the merged
alarm-planning and audio updates, silent math practice, alarm duplication,
Sound V2, and the refreshed clock artwork and typography.
See the [changelog](CHANGELOG.md) for changes, migrations, and known limitations.

This GitHub release contains source, not a signed app, TestFlight build, or
App Store release. Building requires **Xcode 27 with the iOS 27 SDK**; the app
still supports **iOS 17+**. Local development checks do not qualify physical
wake reliability. Locked/background ringing, Focus and volume behavior, audio
routes, native recurring DST delivery, and private Premium/signing checks
remain on the [roadmap](ROADMAP.md). Skip-next is not included.

## How it actually works

The flow is intentionally simple so there's nothing between you and the alarm doing its job:

1. **Set an alarm.** Pick a time, give it a label if you want, choose which days it repeats.
2. **It goes off.** On iOS 26.1+, AlarmKit presents a system alarm, including on
   the Lock Screen. Older supported versions use notification sounds. Opening
   the app presents the ringing screen.
3. **Solve to dismiss.** Open the challenge and complete the configured number
   of problems. Keep-ringing mode retains audio; auto-snooze pauses it and
   schedules a re-ring after the chosen delay, which defaults to 5 minutes.
4. **Wrong answer?** Try a new problem. Completing the challenge dismisses the
   active alarm and cancels its pending re-rings.
5. **System controls still apply.** AlarmKit's Stop action attempts a bounded
   series of re-rings while the challenge is unsolved. Delivery depends on
   system permissions and scheduling; this is not an unlimited enforcement loop.
6. **One-time alarms expire cleanly.** After a one-time alarm fires, it is marked fired and disabled so it doesn't silently roll into future days.

## Free vs Premium

This repository is the **complete free app**: it builds and runs on its own with the full alarm flow. Premium is an optional one-time StoreKit 2 unlock whose code lives in a separate private companion repo.

| | Free | Premium |
|---|:---:|:---:|
| Solve-to-dismiss alarm flow | ✅ | ✅ |
| Difficulty: Easy → Expert | ✅ | ✅ |
| Repeating & one-time schedules | ✅ | ✅ |
| Themes & accessibility support | ✅ | ✅ |
| Live themed clock in the widget | ✅ | ✅ |
| **Whiz** difficulty | No | ✅ |
| Solve soundtrack from your library | No | ✅ |
| Widget alarms + solve streak | No | ✅ |
| Widget customization (digital/analog, size, date) | No | ✅ |

Locked Premium features show a working, redacted preview that opens a single paywall. Premium code and its operational details live only in the private companion repo; public builds keep the free behavior.

## The clever bits

- **Silent math practice.** Try the same keypad and problems without creating an alarm, playing audio, or touching your stats.
- **Copy without surprises.** Duplicate an alarm and review the copy before saving; cancelling leaves the original alone.
- **Your clock preferences.** Times, day labels, and the first day of the week follow your device settings.
- **One clock-and-math identity.** The icon, in-app art, and analog widget share the same bells-and-triangle geometry.
- **A curated sound collection.** Eight wake sounds, melodic and insistent, with separate preview and select controls.
- **Safer one-time alarms.** A one-time alarm fires once and turns off; it never quietly rolls into tomorrow.
- **Your choice of ring policy.** Keep ringing while you solve, or auto-snooze with a re-ring after a delay you pick.
- **A live, themed widget.** A Home Screen clock that matches your theme, with your next alarm and streak in Premium.

[Feature details](docs/DETAILS.md#feature-details) has the full story on each.

## Requirements

- iOS 17+ on the phone. iOS 26.1+ uses AlarmKit; iOS 17 to 26.0 uses notifications, with weaker silent-mode and Focus behavior.
- Xcode 27 or later with the iOS 27 SDK to build.

## Accessibility

Alarmed by Math is built to be usable for everyone, not just people who can see the screen clearly at 6 AM:

- **VoiceOver labels** on custom controls, including theme rows and the new Premium purchase and restore actions
- **VoiceOver labels on day toggles and number pad controls** so alarm setup and math input stay clear
- **Announcements** for correct and incorrect answers so you don't have to squint at feedback
- **Reduce Motion support** for ringing and challenge animations, because pulsing and shake effects aren't for everybody
- **Dynamic Type** with minimum scale factors so text stays readable at any size
- **Contrast-aware settings cards** and full-row tap targets so the Premium purchase flow stays understandable under low vision and shaky-morning conditions
- **Backend-specific setup guidance** distinguishes AlarmKit access from notification
  access and disabled notification sounds. Scheduling failures are visible with
  a retry action, rather than appearing only in logs.
- **Scrollable ringing and challenge screens** keep controls reachable when text
  grows or the available height is small. Repeated submissions are ignored while
  an answer is being processed.

## Privacy

Alarmed by Math collects nothing. There are no accounts, no servers, no analytics, and
no app-operated data backend. Alarm, setting, and statistics data lives locally in `UserDefaults`.
The optional Premium solve soundtrack reads your music library only to let you pick and
play a song, and the widget reads a small derived snapshot the app writes to a shared
App Group; neither leaves your device. The bundled
[`PrivacyInfo.xcprivacy`](AlarmedByMath/PrivacyInfo.xcprivacy) manifest
declares no tracking, no collected data, and the required-reason `UserDefaults` API
usage, and `ITSAppUsesNonExemptEncryption` is set so uploads skip the export-compliance
prompt. The hosted [Privacy Policy](https://evillollive.github.io/alarmed-by-math/privacy.html)
says the same in plain language.

## Documentation

| Need | Start here |
| --- | --- |
| How every feature works, scheduling, sound, artwork, code layout, and dev checks | [Details](docs/DETAILS.md) |
| What changed | [Changelog](CHANGELOG.md) |
| Where it's headed | [Roadmap](ROADMAP.md) |

## License

AGPL-3.0-or-later © Alex Perrault. See [LICENSE](LICENSE).
