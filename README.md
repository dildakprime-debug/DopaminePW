<img src="https://github.com/opa334/Dopamine/assets/52459150/ed04dd3e-d879-456d-9aa3-d4ed44819c7e" width="64" />

# Dopamine (PW)

A rootless semi-untethered jailbreak. This fork tracks [sijan2/Dopamine](https://github.com/sijan2/Dopamine) `3.x` and adds exact-build Terminus profiles for A13 (H12) devices on iOS 27.0 - 27.2.1. Every added address comes from the signed [lara-f2](https://github.com/Ping-2o/lara-f2) profile database, not from guesswork.

IPAs are built by GitHub Actions on every push to `main` and published to the [`main-latest` release](https://github.com/ezvxxx/DopaminePW/releases/tag/main-latest). They are ad-hoc signed: install with TrollStore, or re-sign for your device.

## iOS 27 A13 coverage

| Machine | Device |
| --- | --- |
| iPhone12,1 | iPhone 11 |
| iPhone12,3 | iPhone 11 Pro |
| iPhone12,5 | iPhone 11 Pro Max |
| iPhone12,8 | iPhone SE (2nd generation) |
| iPad12,1 | iPad (9th generation) |
| iPad12,2 | iPad (9th generation, cellular) |

Builds for all six machines: `24A435` / `24A437` (27.0), `24A446` (27.0.1), `24B115` / `24B119` (27.2), `24B156` (27.2.1) — 36 profiles.

Matching is exact machine + build. On an unknown target the app refuses to run rather than guessing kernel addresses. Inherited single-device rows: `iPad16,1-24B156`, `iPhone19,2-24A446`, `iPhone19,4-24A94425`, `iPhone19,4-24C65`. Older iOS support (kfd, weightBufs, dmaFail, multicast_bytecopy, badRecovery, Titan, ClearSword, DarkSword) is inherited from upstream and untouched here.

## Socket carrier

19 of the 37 registered socket targets may open the stable socket carrier: the A13 27.2 / 27.2.1 builds and `iPad16,1-24B156`.

lara-f2 permits the carrier only on the legacy 39-bit geometry — `read_post_object_link_offset == 0`, read planes 235/236, write planes 91/92 — with a classic `0xffffff…` kernel base. The 27.0 / 27.0.1 builds seal redirect geometry (link `0x2710`, planes 237/238 and 93/94), so their 18 rows are registered as **support only**: the carrier stays closed and they run on the ANE relay. Opening it on them fails KRW init outright, so the gate is fail-closed in both `supportsStableSocketCarrier` and the carrier probe.

## Verification status

- All 36 A13 machine/build pairs were compared field by field against the signed profiles: carrier, bulk read, socket offsets, template names, sizes and SHA-256. No mismatches.
- The bundled `read_h12`, `write_max`, `write_exact6` and `zero_h12` templates match the sealed catalog by SHA-256 and size.
- `krw.m`, `target_profile.m` and `transport.m` pass `-fsyntax-only` against the iPhoneOS SDK.
- **No device run on this tree.** The ANE reply-timeout retry that was validated on iPhone12,3 / 24B119 lived in the previous PW tree and is not present here. Treat every row as build-verified only.

## Known issues

- `iphone12,8-24A446` (iPhone SE 2, 27.0.1) carries upstream's legacy geometry while the signed profile seals redirect geometry: link `0` vs `0x2710`, planes 235/236 vs 237/238 and 91/92 vs 93/94, data pointers `+0x8000`. Its socket carrier is closed, but the ANE relay path uses those offsets.
- The release notes text in `.github/workflows/build.yml` still describes the previous PW tree (F2 engine on 27.0/27.0.1, device-validated 24B119). It overstates what this tree does.
- `IPHONE12-3.md`, `SSH.md` and `scripts/build-iphone12-3.sh` are inherited from upstream and describe its single-device setup, not this fork.

## Build

CI only. `.github/workflows/build.yml` runs on a runner labeled `xcode-27` with Xcode 27 and the iOS 27 SDK; Xcode 26.x cannot compile the Terminus iOS 27 layouts.

The workflow builds `trustcache` (CRKatri) and the Procursus `ldid` from source, downloads the Procursus bootstraps, then runs `make -C BaseBin`, `make -C Packages`, `make -C Application`. Output is `Application/Dopamine.ipa`, uploaded as the `DopaminePW-unsigned` artifact and attached to the `main-latest` release.

## Install

Install the IPA with TrollStore, or re-sign it with your own certificate. Semi-untethered: after every full reboot, open the app and jailbreak again.

## Offset provenance

- Profiles: `https://lara-f2-profiles.pages.dev/v1/profile/<Machine>/<build>.json`
- Catalog: `https://lara-f2-profiles.pages.dev/v1/index.json`
- Source database: [Ping-2o/ios-offsets-db](https://github.com/Ping-2o/ios-offsets-db)

## Credits

[opa334/Dopamine](https://github.com/opa334/Dopamine) for the jailbreak, [sijan2/Dopamine](https://github.com/sijan2/Dopamine) for the 3.x base, [Ping-2o/lara-f2](https://github.com/Ping-2o/lara-f2) for the offset database and carrier rules, momentarius for the A13 SPTM bypass.

MIT — see [LICENSE.md](LICENSE.md). Upstream website: https://ellekit.space/dopamine/