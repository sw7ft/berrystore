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

`bars/` holds published BAR packages. The client loads `apps.json` from `https://raw.githubusercontent.com/sw7ft/berrystore/main/apps.json` and downloads every bar from `bars/` in this repository. The apps will be added there. The store client is already included as `BerryStore.bar`.

## Categories

Apps in `bars/` are filed by category in [CATEGORIES.md](CATEGORIES.md). Each app is listed once, under one category, with its package id and BAR file name.

## Distribution

- **Store client:** install `BerryStore.bar` from this repo — built from **SampleStore** (product name **SW7FT Store**) (`com.sw7ft.samplestore`, devMode **1.3.69** — catalog from , bars from . Display name **Berry Store**.**
- **Catalog:** `https://raw.githubusercontent.com/sw7ft/berrystore/main/apps.json`
- **BAR downloads:** `https://raw.githubusercontent.com/sw7ft/berrystore/main/bars/`
- **Requires:** bb10roots autoload on the device.
- **Berry Browser** BAR is ~60 MB; install over Wi‑Fi when possible.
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

Every shelf bar is downloaded from `bars/` in this repository. If a bar is not in `bars/`, the store does not offer it.

