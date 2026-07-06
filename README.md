# trendauto-releases

Public release channel for the **Rusification Installer** desktop app.

This repo holds only built artifacts — no source. Each release is published
automatically by CI in the private source repo
(`Asylniet/chinese-auto-rusification`) on a `desktop-v*` tag.

## Contents of a release

- `rusification-installer_<version>_x64-setup.exe` — Windows installer
- `latest.json` — update manifest read by the app's built-in updater

## How updates work

Installed apps check the latest release's `latest.json` on launch, and if a
newer signed build is available they download, verify the signature, install,
and relaunch. Do not edit releases by hand.

## First install

Download the newest `…_x64-setup.exe` from the
[Releases](../../releases) page and run it. On first launch the app asks for an
API key; the backend URL is baked in.
