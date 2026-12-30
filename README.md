# UV Console · BTECH UV-50PRO and UV-PRO

## 🟧 SPAD XIII · v0.8 Mac preview

### [Download v0.8 for Mac](https://github.com/tonyvining/UV-Console/releases/download/v0.8/UV-Console-0.8-Mac-Standard.zip) · [Mac guide (PDF)](https://github.com/tonyvining/UV-Console/releases/download/v0.8/UV-Console-0.8-Mac-Quick-User-Guide.pdf) · [Release notes](https://github.com/tonyvining/UV-Console/releases/tag/v0.8) · [Checksums](https://github.com/tonyvining/UV-Console/releases/download/v0.8/UV-Console-0.8-Mac-SHA256.txt)

**Apple silicon · macOS 14 or later.** Quit v0.7.1 and unzip the preview into a separate folder. Press **⌘J** to open **Station Tools**. Try the APRS map with a saved packet log, plan a satellite pass or back up all six offline banks. You can also log radio activity, set priority alerts, replay received audio and try on-device transcription.

**Testing is still underway.** APRS is receive-only. Live captures cover part of the radio configuration. Keep an independent backup. This build is locally signed without Apple notarization. Keep your Mac’s security settings enabled.

## 🟧 Curtiss JN-4 Jenny · v0.7.1 beta

### [Download for Mac](https://github.com/tonyvining/UV-Console/releases/download/v0.7.1/UV-Console-0.7.1-Mac-Standard.zip) · [Download for Windows](https://github.com/tonyvining/UV-Console/releases/download/v0.7.1/UV-Console-0.7.1-Windows-Standard.zip) · [Quick User Guide (PDF)](https://github.com/tonyvining/UV-Console/releases/download/v0.7.1/UV-Console-0.7.1-Quick-User-Guide.pdf) · [iPhone and iPad (Xcode)](https://github.com/tonyvining/UV-Console/releases/download/v0.7.1/UV-Console-0.7.1-iOS-Standard-Xcode.zip)

**Use the links above to install UV Console.** GitHub’s green Code button downloads the README. The apps are packaged separately under [Releases](https://github.com/tonyvining/UV-Console/releases).

| Device | Requirements | Getting started |
| --- | --- | --- |
| Mac | Apple silicon, macOS 14 or later | Extract the ZIP and open **UV Console.app**. Use Classic for Mac audio or BLE for control only. |
| Windows | Windows 10 or 11, .NET Framework 4.8, Bluetooth Classic | Extract all four files into one folder and open **UV Console.exe**. Pair the radio in Windows first. |
| iPhone and iPad | iOS or iPadOS 17 or later, a Mac with Xcode | Open **UVConsole.xcodeproj** and follow the [installation instructions](https://github.com/tonyvining/UV-Console/releases/tag/v0.7.1). Use the radio for voice and push-to-talk. |

## 🐯 Coming Attractions

The [v0.8 Mac preview](https://github.com/tonyvining/UV-Console/releases/tag/v0.8) is available now. The goals below depend on the radio, firmware and operating system. Windows, iPhone and iPad are still on v0.7.1.

### v0.8 · SPAD XIII · Next steps

| Area | What I’m working on |
| --- | --- |
| Radio setup | Follow the UV-50PRO and UV-PRO menus for Signaling, Radio Settings, General Settings, Sync, Status and Pairing. Flag settings that still require the radio. |
| Backup and restore | Verify six-bank captures on both radios. Extend the current restore tools to cover the full configuration with a change preview, a recovery copy and readback verification. |
| APRS and packet radio | Test live KISS reception, station mapping and message drafts with a hardware TNC before enabling over-the-air messaging. |
| Satellite tracking | Compare predicted passes, pointing angles and Doppler estimates with observations. Check frequency control on hardware before adding automatic tuning. |
| Station operations | Test the 30, 60 and 120 second replay options and on-device transcription with live radio audio. Compare activity logs and priority alerts with the radio display. |
| More radios and devices | Test additional radios and bring verified features to Windows, iPhone and iPad. Mobile audio and push-to-talk are still under investigation, starting with receive-only tests. |

### v0.9 · In development

I’ll bring forward any unfinished v0.8 work. The next priorities are connected AX.25 packet sessions, a bulletin board (BBS), Winlink email and call sign recognition. I’ll move features into v0.8 updates when they’re ready.

The dispatch plan includes multiple radios, secure remote operation and shared operator consoles with one operator controlling transmit at a time. Basic, Advanced and Dispatch views will keep everyday controls easy to reach. Android and Linux are expansion targets.

### v1.0 · Future planning

Test each supported radio and operating system, resolve reliability issues, tune performance and finish the guides and signed installers. I’ll list a radio as supported once I’ve verified control, two-way audio and PTT on the hardware.

[Tell me what you’d like to test](https://github.com/tonyvining/UV-Console/issues). Include your radio model and firmware version. Please keep personal channel files private.

## What’s new in 0.7.1

**Radio Settings** now lets you change settings on the radio itself. Connect and wait for the active bank to load.

- **Mac** — Click **Radio Settings** above receiver A or choose **Radio → Radio Settings…** in the menu bar.
- **Windows** — Choose **Radio → Radio Settings…**.
- **iPhone and iPad** — Tap **Settings → Radio Settings**.

Choose **General** for keypad tones, power saving, units and the screen timeout. Choose **TX** for radio and Bluetooth microphone gain and tail elimination. The hardware TX timeout is read-only. Review changes, select **Apply** and check the values on the radio.

[Full change log, Xcode setup and checksums](https://github.com/tonyvining/UV-Console/releases/tag/v0.7.1)

## AI disclosure and warranty disclaimer

Parts of UV Console’s code were generated by AI.

> **My ONLY guarantee is that this software will do SOMETHING.** Whether that’s what you had in mind is another question.

Jokes aside, **UV Console is provided “as is.” To the fullest extent permitted by law, I disclaim all warranties, express or implied, including merchantability and fitness for a particular purpose.**

Back up your radio settings before making changes. Verify the frequency, power and tone on the radio before transmitting.

## First connection

Standard editions start offline with empty banks. Desktop push-to-talk starts locked. Connect your radio, check the bank and frequency against its display, then test receive. On Mac or Windows, choose your transmit microphone before enabling TX.

These are test builds. The Mac app is locally signed without Apple notarization. The Windows app is unsigned. Your system may block them. Keep your security settings enabled. See the [release notes and SHA-256 checksums](https://github.com/tonyvining/UV-Console/releases/tag/v0.7.1).

[Report a problem](https://github.com/tonyvining/UV-Console/issues) with the app version, operating system, radio firmware, connection type and steps to reproduce it. Please omit personal information and channel files.

Copyright 2026 TIger entertainment by Anthony Vining.
