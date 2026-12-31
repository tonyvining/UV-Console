# UV Console · BTECH UV-50PRO and UV-PRO

## 🟧 SPAD XIII · v0.8 preview

| Platform | Standard edition | Quick User Guide | Requirements |
| --- | --- | --- | --- |
| **Mac** | [Mac app (ZIP)](https://github.com/tonyvining/UV-Console/releases/download/v0.8/UV-Console-0.8-Mac-Standard.zip) | [Mac guide (PDF)](https://github.com/tonyvining/UV-Console/releases/download/v0.8/UV-Console-0.8-Mac-Quick-User-Guide.pdf) | Apple silicon, macOS 14 or later |
| **Windows** | [Windows app (ZIP)](https://github.com/tonyvining/UV-Console/releases/download/v0.8/UV-Console-0.8-Windows-Standard.zip) | [Windows guide (PDF)](https://github.com/tonyvining/UV-Console/releases/download/v0.8/UV-Console-0.8-Windows-Quick-User-Guide.pdf) | Windows 10 or 11, .NET Framework 4.8, Bluetooth Classic |
| **iPhone and iPad** | [Xcode project (ZIP)](https://github.com/tonyvining/UV-Console/releases/download/v0.8/UV-Console-0.8-iOS-Standard-Xcode.zip) | [iPhone and iPad guide (PDF)](https://github.com/tonyvining/UV-Console/releases/download/v0.8/UV-Console-0.8-iOS-Quick-User-Guide.pdf) | iOS or iPadOS 17 or later, a Mac with Xcode |

[Release notes and setup](https://github.com/tonyvining/UV-Console/releases/tag/v0.8) · [SHA-256 checksums for all platforms](https://github.com/tonyvining/UV-Console/releases/download/v0.8/UV-Console-0.8-All-Platforms-SHA256.txt)

**Start offline.** Close other radio apps, keep your previous version and extract the complete ZIP to a separate folder. Use the downloads above. GitHub’s green **Code** button downloads the README.

Open **Station Tools** with **⌘J** on Mac or **Ctrl+J** on Windows. On iPhone or iPad, tap **Station Tools** on the main console. Try an APRS log, predict a satellite pass or back up all six offline banks. Once connected, watch for priority frequencies and export the activity log. Mac and Windows also offer receive replay and local transcription where available.

| Device | First steps |
| --- | --- |
| Mac | Open **UV Console.app**. Use Bluetooth Classic for audio or BLE for control only. |
| Windows | Keep the four files together and open **UV Console.exe**. Pair the radio in Windows before connecting. |
| iPhone and iPad | Open **UVConsole.xcodeproj** on a Mac. Follow **Start-Here.txt** to sign and install with your Apple Account. Use the radio for voice and push-to-talk. |

**APRS is receive-only.** You can read messages and copy draft replies. Backups restore all 180 offline slots. Live captures cover only the banks you’ve read. Keep an independent backup of your radio.

## 🟧 Curtiss JN-4 Jenny · v0.7.1 beta downloads

[Download for Mac](https://github.com/tonyvining/UV-Console/releases/download/v0.7.1/UV-Console-0.7.1-Mac-Standard.zip) · [Download for Windows](https://github.com/tonyvining/UV-Console/releases/download/v0.7.1/UV-Console-0.7.1-Windows-Standard.zip) · [Quick User Guide (PDF)](https://github.com/tonyvining/UV-Console/releases/download/v0.7.1/UV-Console-0.7.1-Quick-User-Guide.pdf) · [iPhone and iPad (Xcode)](https://github.com/tonyvining/UV-Console/releases/download/v0.7.1/UV-Console-0.7.1-iOS-Standard-Xcode.zip)

## 🐯 Coming Attractions

The [v0.8 preview](https://github.com/tonyvining/UV-Console/releases/tag/v0.8) is available for Mac, Windows, iPhone and iPad. The next steps depend on the radio, firmware and operating system.

### v0.8 · SPAD XIII · Next steps

| Area | What I’m working on |
| --- | --- |
| Radio setup | Follow the UV-50PRO and UV-PRO menus for Signaling, Radio Settings, General Settings, Sync, Status and Pairing. Flag settings that still require the radio. |
| Backup and restore | Verify six-bank captures on both radios. Extend the current restore tools to cover the full configuration with a change preview, a recovery copy and readback verification. |
| APRS and packet radio | Test live KISS reception, station mapping and message drafts with a hardware TNC before enabling over-the-air messaging. |
| Satellite tracking | Compare predicted passes, pointing angles and Doppler estimates with observations. Check frequency control on hardware before adding automatic tuning. |
| Station operations | Test the 30, 60 and 120 second replay options and on-device transcription with live radio audio. Compare activity logs and priority alerts with the radio display. |
| More radios and devices | Field-test the four v0.8 previews and check additional radios. Mobile audio and push-to-talk are still under investigation, starting with receive-only tests. |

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

These are test builds. The Mac app is locally signed without Apple notarization. The Windows app is unsigned. Your system may block them. Keep your security settings enabled. See the [release notes and SHA-256 checksums](https://github.com/tonyvining/UV-Console/releases/tag/v0.8).

[Report a problem](https://github.com/tonyvining/UV-Console/issues) with the app version, operating system, radio firmware, connection type and steps to reproduce it. Please omit personal information and channel files.

Copyright 2026 TIger entertainment by Anthony Vining.
