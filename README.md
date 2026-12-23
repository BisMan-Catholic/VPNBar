# VPN Bar

[![Build](https://github.com/BisMan-Catholic/VPNBar/actions/workflows/build.yml/badge.svg)](https://github.com/BisMan-Catholic/VPNBar/actions/workflows/build.yml)
[![Validate](https://github.com/BisMan-Catholic/VPNBar/actions/workflows/validate.yml/badge.svg)](https://github.com/BisMan-Catholic/VPNBar/actions/workflows/validate.yml)
![macOS 26+](https://img.shields.io/badge/macOS-26%2B-blue)
![Data Not Collected](https://img.shields.io/badge/data%20collected-none-brightgreen)

Connect to the VPNs configured on your Mac from the menu bar or Control Center.

VPN Bar doesn't store VPN settings of its own. It lists whatever macOS has set up, so VPNs you add in System Settings or through another VPN's app appear automatically.

## Install

1. Download the latest zip from [Releases](../../releases).
2. Unzip it and move **VPN Bar** to Applications.
3. Open it, then look for the shield in the menu bar.

To add a toggle to Control Center, open **Control Center > Edit Controls** and add **VPN**. Add it once per VPN and choose which VPN each toggle controls. A toggle with no VPN chosen follows the one you used most recently.

## Features

- **Connection time:** the menu shows how long each VPN has been connected, counted from when VPN Bar first saw it connect.
- **Notifications:** VPN Bar tells you when a VPN connects, disconnects or drops. Turn this off with **Notify When VPNs Connect or Drop**.
- **Reconnect Dropped VPNs:** when a VPN you connected through VPN Bar disconnects without you turning it off there, VPN Bar tries to reconnect it three times. This is off until you turn it on. Disconnect from VPN Bar or Control Center so it isn't treated as a drop.
- **Keyboard shortcut:** press Control-Option-V in any app to connect or disconnect the VPN you used most recently. Turn this off with **Toggle Last VPN with ⌃⌥V**.

## Privacy

VPN Bar doesn't collect anything. It reads the names and status of the VPNs on your Mac and keeps your preferences and connection times on your Mac. The version from GitHub checks GitHub once a day for updates, and the Mac App Store version makes no network connections of its own. There are no analytics, ads or tracking. Read the full [privacy policy](PRIVACY.md).

## Requirements

- Mac with macOS 26 or later
- At least one VPN set up in System Settings or by a VPN's own app

## Support

Found a bug or have an idea? [Open an issue](https://github.com/BisMan-Catholic/VPNBar/issues). Please leave your VPN servers and account names out of it.

## Development

Install [XcodeGen](https://github.com/yonaskolb/XcodeGen) if you don't have it, then generate the Xcode project:

```bash
xcodegen generate
```

Open `VPNBar.xcodeproj` in Xcode and run the **VPNBar** scheme (or **VPNBarAppStore** for the sandboxed Mac App Store build). Signing is set to Automatic. Put your Team ID in `Config/Local.xcconfig` first (copy `Config/Local.xcconfig.example`; it isn't committed), or Xcode asks you to pick a team.

To change the app icon, edit `Design/make-icon.swift`, then run:

```bash
swift Design/make-icon.swift Shared/AppIcon.icon
```

## Releasing

The repository uses the shared workflows from `BisMan-Catholic/.github` for CI builds, TestFlight uploads, and App Store Connect submissions (`build.yml`, `validate.yml`, `draft-release.yml`, `testflight.yml`, and `app-store-release.yml`).

- **TestFlight:** run **Actions → TestFlight → Run workflow** or push a version tag (e.g., `v1.0.0`).
- **App Store Connect:** run **Actions → App Store Release → Run workflow** with the version to submit.
- **GitHub Release (direct Sparkle build):** pushing a version tag also builds, signs, and notarizes the direct distribution app via `developer-id-release.yml`:

```bash
git tag v1.0.0
```

```bash
git push origin v1.0.0
```

### Required repository secrets

| Secret | Value |
|---|---|
| `APPLE_TEAM_ID` | Your 10-character Team ID (an organization secret works too) |
| `DEVELOPER_ID_CERTIFICATE_P12` | Your Developer ID Application certificate, exported as `.p12` and base64-encoded |
| `DEVELOPER_ID_CERTIFICATE_PASSWORD` | The password you set when exporting the `.p12` |
| `NOTARY_KEY_P8` | An App Store Connect API key (`.p8`), base64-encoded |
| `NOTARY_KEY_ID` | That API key's ID |
| `NOTARY_ISSUER_ID` | Your App Store Connect issuer ID |
| `SPARKLE_PRIVATE_KEY` | The private half of the update signing key, whose public half is `SUPublicEDKey` in `Config/App-Info.plist` |

### Updates

Release builds check daily for new versions using [Sparkle](https://sparkle-project.org) and offer to install them. Each release publishes an `appcast.xml` describing itself, and the app reads it from the latest release.

Back up the update signing key. If it's lost, installed copies can't verify new versions, and everyone would need to download the next version by hand.

## License

© 2026 BisMan Catholic. All rights reserved.
