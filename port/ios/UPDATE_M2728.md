# M2.6.128 — OpenCE build 706

This source update integrates [OpenCE build 706](https://github.com/OpenCommunityEdition/OpenCE/releases/tag/build-706), commit `4eab4cdd411aae520e902be1b13c9b914ef63069`, over M2.6.127 (build 704). The regular app identity is **0.2.128 / 2728** and Mod Test is **0.2.128.1**. The network version is **46** (it plays with machines on network 43 to 46); the game state is 23068672 bytes.

## What changed for iOS

- Build 706 over 704: Community Maps, map-vote and Mods menu fixes. Upstream now frees the map catalogue with the C library, which is the heap mismatch behind the iOS blue screens when leaving the server browser or opening Mods. No iOS runner changes. Network version stays 46.
- Upstream's engine, networking, menu, renderer and platform changes are merged. With `HALO_IOS_GUEST` disabled, the 54 iOS-adapted engine files are identical to build 706.
- The iOS shader lookups, per-draw profiling, scene-phase timing, text keyboard, chat keyboard, direct-link and map-load recovery hooks were carried into upstream's reworked renderer, menus and map loading.
- The guest ABI is now 3. The host's HTTPS fetch takes the new request-header argument (used for ranged downloads) and no longer returns an error string.
- Upstream's Linux, Windows and Android build workflows are not added: this fork builds only the iOS IPA, manually.

## Validation and device checklist

Strict upstream acceptance, host-import coverage, identity, workflow and map-recovery checks were run locally. Source checks do not prove the guest compiles or runs; there is no local Mac or Xbox-SDK C compiler. The IPA workflow is manual (`workflow_dispatch`), so pushing or merging does not start an IPA build.

Run CI, then manually build the regular IPA. On device, test boot, stock campaign, save/reload, Custom Edition map import and maps with many textures, mods, touch and controller input, chat, menus (including the LAN Connect by IP prompt and Direct Link), sound and rendering, and internet host/join on IPv4 and IPv6. Then test Mod Test and Non-Jailbreak separately.
