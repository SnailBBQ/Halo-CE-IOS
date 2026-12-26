# M2.6.125 — OpenCE build 435

This source update integrates [OpenCE build 435](https://github.com/OpenCommunityEdition/OpenCE/releases/tag/build-435), commit `c6855d9cd7b70a6b339a19c911f7bce649a323d8`, over the build-387 iOS source. The regular app identity is **0.2.125 / 2725** and Mod Test is **0.2.125.1**. OpenCE's network protocol remains **44**; network compatibility still depends on the peer's supported range and map type.

Build 435 brings upstream engine, networking, menu and platform changes. The iOS chat keyboard overlap was reviewed manually. iOS now implements the new IPv6 tunnel host calls, while the Android frame hint and SDL text-input query have iOS-specific host mappings. With `HALO_IOS_GUEST` disabled, all 54 adapted upstream files match the exact build-435 archive. Existing Custom Edition map import remains. MCC package loading/sharing and Steam Workshop downloads remain unavailable on iOS; integrating upstream source alone does not enable them.

## Validation and device checklist

Strict upstream acceptance, host-import coverage, identity, workflow and map-recovery checks pass locally. Source checks do not prove the guest compiles or runs; there is no local Mac or C compiler. The IPA workflow is manual (`workflow_dispatch`), so pushing or merging does not start an IPA build.

Run CI, then manually build the regular IPA. On device, test boot, stock campaign, save/reload, Custom Edition map import, mods, touch and controller input, chat opening/typing/closing, sound and rendering. Test internet host/join on IPv4 and IPv6, including switching networks and reconnecting. Build and test Mod Test and Non-Jailbreak separately if needed. Collect logs for any failure. No IPA or device result is claimed for M2.6.125.
