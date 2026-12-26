# Halo: Combat Evolved for iOS

A native iPhone and iPad port of *Halo: Combat Evolved*, built on the [OpenCE](https://github.com/OpenCommunityEdition/OpenCE) engine. Touch and controller support, cross-play with OpenCE players, iOS/iPadOS 15 or later.

**Status:** playable on jailbroken devices. The Non-Jailbreak build is in beta. Current source: **M2.6.127** (OpenCE build 704, network 46). See [release notes](docs/ios/RELEASE_NOTES.md) and [device tests](docs/ios/DEVICE_TESTS.md).

<p align="center">
  <img src="docs/ios/images/main-menu-xbox-ui.jpg" alt="Halo CE main menu on iPhone" width="640">
</p>

## Features

- Touch controls (Xbox and PlayStation styles, editable layout, gyro aiming) and controller support. [Controls](docs/ios/CONTROLS.md)
- Multiplayer: server browser, direct link, invites, LAN. [Multiplayer](docs/ios/MULTIPLAYER.md)
- 30 / 60 FPS or uncapped, 4:3 or widescreen, HUD editor, AirPlay. [Display](docs/ios/DISPLAY_AIRPLAY.md)
- Mods, backups and a full in-app Settings menu. [Settings](docs/ios/SETTINGS.md)

## Quick start

1. **Get the app.** Build it from **Actions → Halo CE iOS — Build IPA** or use the [latest release](https://github.com/SnailBBQ/Halo-CE-IOS/releases).
2. **Install it.** Re-sign and sideload it. [Install guide](docs/ios/INSTALL.md)
3. **Add your game data.** Import the `.map` files (including `ui.map`) from your own copy of the game. [Game data](docs/ios/GAME_DATA.md)

## Build options

All builds come from the same workflow.

| Option | For | Output |
| --- | --- | --- |
| Regular | Jailbroken devices, TrollStore | `HaloCE.ipa` |
| Non-Jailbreak (beta) | Stock sideloaded iPhones | `HaloCE-NonJailbreak.ipa` |
| Mod Test | Testing mods, installs alongside the others | `HaloCE.ipa` |

## Docs

[Install](docs/ios/INSTALL.md) · [Build](docs/ios/BUILD.md) · [Game data](docs/ios/GAME_DATA.md) · [Backups](docs/ios/BACKUPS.md) · [Settings](docs/ios/SETTINGS.md) · [Controls](docs/ios/CONTROLS.md) · [Multiplayer](docs/ios/MULTIPLAYER.md) · [Mods](docs/ios/MOD_FORMAT.md) · [Troubleshooting](docs/ios/TROUBLESHOOTING.md) · [Release notes](docs/ios/RELEASE_NOTES.md)

## Problems

Open an [issue](https://github.com/SnailBBQ/Halo-CE-IOS/issues/new/choose) and attach the report from **Logs** on the title screen, with your device, iOS version and app version.

## Credits

Built on [OpenCE](https://github.com/OpenCommunityEdition/OpenCE) (other platforms and official downloads live there), [bnunu/halo-1](https://github.com/bnunu/halo-1) and [punpckhdq/halo](https://github.com/punpckhdq/halo). *Halo: Combat Evolved* belongs to Bungie, Microsoft and 343 Industries. Bundled libraries are listed in [`port/third_party`](port/third_party); full credits in [docs/UPSTREAM.md](docs/UPSTREAM.md). Maintained by [SnailBBQ](https://github.com/SnailBBQ).
