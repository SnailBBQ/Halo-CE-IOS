# M2.6.127 — OpenCE build 704

This source update integrates [OpenCE build 704](https://github.com/OpenCommunityEdition/OpenCE/releases/tag/build-704), commit `c219dfcf9b92ad2cef0095e18c8a1ef96d558f8d`, over the build-695 iOS source (the guest ABI 3 and renderer changes of the previous update are unchanged). The regular app identity is **0.2.127 / 2727** and Mod Test is **0.2.127.1**. The network version is **46** (it plays with machines on network 43 to 46); the game state is 23068672 bytes.

## What changed for iOS

- Build 704 over 695: co-op nav-point and checkpoint handling, grenade-throw and vehicle-wreck networking, HUD nav points and damage code. No iOS runner changes were needed. Network version stays 46.
- Upstream's engine, networking, menu, renderer and platform changes are merged. With `HALO_IOS_GUEST` disabled, the 54 iOS-adapted engine files are identical to build 704.
- The iOS shader lookups, per-draw profiling, scene-phase timing, text keyboard, chat keyboard, direct-link and map-load recovery hooks were carried into upstream's reworked renderer, menus and map loading.
- The guest ABI is now 3. The host's HTTPS fetch takes the new request-header argument (used for ranged downloads) and no longer returns an error string.
- Upstream's Linux, Windows and Android build workflows are not added: this fork builds only the iOS IPA, manually.

## Validation and device checklist

Strict upstream acceptance, host-import coverage, identity, workflow and map-recovery checks were run locally. Source checks do not prove the guest compiles or runs; there is no local Mac or Xbox-SDK C compiler. The IPA workflow is manual (`workflow_dispatch`), so pushing or merging does not start an IPA build.

Run CI, then manually build the regular IPA. On device, test boot, stock campaign, save/reload, Custom Edition map import and maps with many textures, mods, touch and controller input, chat, menus (including the LAN Connect by IP prompt and Direct Link), sound and rendering, and internet host/join on IPv4 and IPv6. Then test Mod Test and Non-Jailbreak separately.
