# BerryStore

BerryStore is an app store for BlackBerry 10. This repository holds the store client and the BAR packages the store offers.

## bb10roots autoload

None of these apps will work unless you have the bb10roots autoload.

Every package published here is for a BlackBerry 10 device that already has that autoload. Install bb10roots autoload on the device first. After that, the apps in this store can run. The same requirement covers the store client and every app in every category.

## What is in this repository

| Path | What it is |
| --- | --- |
| [`BerryStore.bar`](BerryStore.bar) | The BerryStore client, package `com.sw7ft.berrystore`, version 1.0.0.1. |
| [`bars/`](bars/) | BAR packages offered by the store. |
| [`apps.json`](apps.json) | Machine-readable catalog for the BerryStore client (raw GitHub URL). |
| [`CATEGORIES.md`](CATEGORIES.md) | The category list for those packages. |

`bars/` holds published BAR packages. The client loads `apps.json` from `https://raw.githubusercontent.com/sw7ft/berrystore/main/apps.json` and downloads bars from this repository. The store client on the shelf is `bars/BerryStore.bar`.

## Categories

Apps in `bars/` are filed by category in [CATEGORIES.md](CATEGORIES.md). Each app is listed once, under one category, with its package id and BAR file name.

## Distribution

- **Store client:** install `bars/BerryStore.bar` from this repo. Package `com.sw7ft.samplestore`, version **1.3.73.374**. Display name **Berry Store**.
- **Catalog:** `https://raw.githubusercontent.com/sw7ft/berrystore/main/apps.json`
- **BAR downloads:** `https://raw.githubusercontent.com/sw7ft/berrystore/main/bars/`
- **Requires:** bb10roots autoload on the device.
- **Berry Browser** BAR is ~60 MB; install over Wi-Fi when possible.
- **AI Voice** BAR is 316356616 bytes. GitHub rejects a git file over 100 MB, so that bar is the release asset `AIVoice.bar` on tag `aivoice-1.2.1.7` in this same repository. Store 1.3.72 and later download that release. The bar carries SmolLM2, Vosk, Pico, llama, and curl, so the app runs on the phone with no BerryCore install.
- **Legacy HTTP mirror:** copy `mirror/http-apps.json` to `http://berrystore.sw7ft.com/berrystore/apps.json` and serve `bars/` from the same tree (optional; public mirror is still on the Feb 2026 catalog until updated).

### Catalog apps (main)

| App | Package | BAR |
| --- | --- | --- |
| Berry Store | `com.sw7ft.samplestore` | `bars/BerryStore.bar` |
| Berry VNC | `com.sw7ft.berryvnc` | `bars/BerryVNC.bar` |
| Berry Browser | `com.sw7ft.BerryShellV3` | `bars/BerryBrowserV3-3.0.2-build114.bar` |
| QNX Desktop | `com.sw7ft.qnxdesktop` | `bars/QnxDesktop.bar` |
| Remote Desktop | `com.sw7ft.remotedesktop` | `bars/BerryRDP.bar` |
| Code | `com.sw7ft.berryedit` | `bars/BerryEdit.bar` |
| GitHub | `com.sw7ft.github` | `bars/GitHub.bar` |
| Yoto | `com.sw7ft.yotoreader` | `bars/YotoReader.bar` |
| OpenPort | `com.sw7ft.openport` | `bars/OpenPort.bar` |
| Sound Meter | `com.sw7ft.soundmeter` | `bars/SoundMeter.bar` |
| Radio | `com.sw7ft.radio` | `bars/Radio.bar` |
| Motion | `com.sw7ft.motion` | `bars/Motion.bar` |
| Field | `com.sw7ft.field` | `bars/Field.bar` |
| Ruler | `com.sw7ft.ruler` | `bars/Ruler.bar` |
| Gold Vault | `com.sw7ft.goldvault` | `bars/GoldVault.bar` |
| Studio | `com.sw7ft.studio` | `bars/Studio.bar` |
| Comms | `com.sw7ft.comms` | `bars/Comms.bar` |
| AI Voice | `com.sw7ft.berryai2` | release `aivoice-1.2.1.7` / `AIVoice.bar` |
| Rocket.Chat | `com.sw7ft.berryrocket` | `bars/BerryRocket.bar` |
| VPN | `com.sw7ft.berryvpn` | `bars/BerryVPN.bar` |

Every shelf bar comes from this repository. Bars under 100 MB are in `bars/`. AI Voice is the release asset in this repository because the bar is larger than GitHub allows in `bars/`. If a bar is not in this repository, the store does not offer it.

