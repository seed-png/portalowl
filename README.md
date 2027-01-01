# NightGenie

![NightGenie: your PC games on your TV. Free for Windows and Linux, works with Moonlight](pictures/cover.jpg)

**The PC app for [PortalOwl](https://portalowl.com).** Play your PC games on a TV, tablet or phone. Install it on your gaming PC, type a PIN once, and start a game from the couch.

**Play with [our Android app](https://play.google.com/store/apps/details?id=com.badassstudios.xbportal), out now on Google Play** for phones and tablets and [at Amazon for Fire TV](https://www.amazon.com/gp/mas/dl/android?p=com.badassstudios.xbportal), or with [Moonlight](https://moonlight-stream.org), also on other TVs. Our app for Android TV and Google TV is coming soon.

> **PortalOwl for PC is now NightGenie.** We renamed it so that nobody mixes it up with PortalOwl, our Android app. It is the same program, still free. When you update, your devices, games and settings stay.

**[Download the newest version](https://github.com/seed-png/portalowl/releases)** · [Setup guide](https://portalowl.com/pc-guide) · **[Website: portalowl.com](https://portalowl.com)**

![NightGenie on a gaming PC, ready to stream](pictures/home.webp)

## What it does

- **Finds your games** from Steam, Epic, GOG and Xbox, and your emulators. You can stream the whole desktop too.
- **Keeps them all in one place.** Play a game right on your PC or stream it. Your last game comes first, and you can star your favorites and filter by store or console.
- **Tests your graphics card** and picks the way to encode that works on it.
- **Follows your network.** When it gets slower, the bitrate goes down so that the picture keeps moving.
- **Keeps your game open** when you disconnect, so that you can go on where you stopped.
- **Works with a controller.** You can use the whole window from the couch.
- **Lets your AI agent help**, if you want that. Agents such as Claude Code, Codex or Cursor can find and fix problems. It's off until you turn it on.

| Pair with a PIN | Pick your games |
| --- | --- |
| ![The PC asks for the PIN of a TV](pictures/pin.webp) | ![Games found on this PC](pictures/games.webp) |

## Install

**Windows 10 (1809 or newer) and Windows 11, 64-bit**

1. Download `NightGenie-Setup-0.2.3.exe` from [Releases](https://github.com/seed-png/portalowl/releases) and open it.
2. We don't pay for a certificate, so Windows says "Windows protected your PC". Select **More info**, then **Run anyway**. If Smart App Control is on in Windows 11, it can block the setup without that button.
3. Open our Android app on your Fire TV, phone or tablet, or Moonlight on another TV, pick your PC, and type the PIN it shows into NightGenie.

**Linux**

Get the `.deb` (Ubuntu 24.04 or newer, Debian 13) or the `.rpm` (Fedora 45) from [Releases](https://github.com/seed-png/portalowl/releases). See the [setup guide](https://portalowl.com/pc-guide).

You can keep Sunshine or Apollo on the same PC. NightGenie uses other network ports when the usual ones are taken. If Moonlight doesn't list the PC a second time, add it by its address with `:50989` at the end.

Each release has a `SHA256SUMS` file, so you can check that your download is the real one.

## What we have tested

| Graphics | Windows | Linux |
| --- | --- | --- |
| AMD | Tested | Tested on a laptop |
| NVIDIA | Tested | Tested on a laptop |
| Intel | Not tested yet | Tested |

This is an early beta. HDR and AV1 are new in 0.2.0 and work on Windows only for now. We tested both with an AMD Radeon RX 7900 GRE and our own Android app, not with Moonlight yet.

## More on portalowl.com

- [NightGenie](https://portalowl.com/pc): what it does, downloads and checksums
- [Set it up with Moonlight](https://portalowl.com/pc-guide), step by step
- [NightGenie compared with Sunshine](https://portalowl.com/guides/portalowl-vs-sunshine), including what it can't do yet
- [All guides](https://portalowl.com/guides): Sunshine, Moonlight, Steam and Xbox
- [Tawny](https://portalowl.com/tawny), our light browser for gamers
- [The Android app on Google Play](https://play.google.com/store/apps/details?id=com.badassstudios.xbportal), for your PC games and your Xbox
- [The app for Fire TV at Amazon](https://www.amazon.com/gp/mas/dl/android?p=com.badassstudios.xbportal)

## Is it open source?

No. NightGenie is free, but its code isn't public. This page is for downloads, news and problem reports. You may use it under the terms in [LICENSE.txt](LICENSE.txt). The open-source parts it uses are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Something doesn't work?

[Open an issue](https://github.com/seed-png/portalowl/issues) and tell us your graphics card, your system and the app you play with. In NightGenie, **Settings > Fix problems** checks the most common causes.

---

Game names and covers in the pictures belong to their owners, who don't sponsor NightGenie.
