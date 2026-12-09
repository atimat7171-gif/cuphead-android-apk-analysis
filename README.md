# Cuphead Android APK — Static Analyses

## Summary

This repository contains **read-only static-analysis documentation** for two unofficial Cuphead Android projects:

- `cuphead_v1.0.2.apk` — a Unity fan port (`com.gabedeveloper.cuphead`) containing the base game and DLC assets.
- `Cuphead CDV Pre-Beta 2.0.3 Hotfix 15.05.2022.apk` — an HTML5/Cordova fan remake (`com.andrewdev.cupheadgame`) containing part of Inkwell Isle 1.

Neither APK was installed or run during analysis.

> **This repository does not contain the APK, game assets, or game code.**  
> Cuphead and all related assets are copyright © Studio MDHR Entertainment Inc. This repository is not affiliated with or endorsed by Studio MDHR. The material is provided for educational and security-research purposes only.

## Repository contents

| File | Description |
|---|---|
| [`cuphead_v1.0.2_apk_analysis.md`](cuphead_v1.0.2_apk_analysis.md) | Detailed analysis of the Unity fan port: APK structure, native libraries, assets, security, installation, limitations |
| [`cuphead_v1.0.2_second_ai_review.md`](cuphead_v1.0.2_second_ai_review.md) | Plain-language explanation written by a second AI that read the report above |
| [`cuphead_cdv_prebeta_2.0.3_apk_analysis.md`](cuphead_cdv_prebeta_2.0.3_apk_analysis.md) | Detailed analysis of the HTML5 fan remake, including a comparison with v1.0.2 |
| [`LICENSE`](LICENSE) | CC BY 4.0 license for the documentation |
| [`NOTICE`](NOTICE) | Copyright and scope notice |

## At a glance

| Item | v1.0.2 (Unity fan port) | CDV Pre-Beta 2.0.3 (HTML5 fan remake) |
|---|---|---|
| Package | `com.gabedeveloper.cuphead` | `com.andrewdev.cupheadgame` |
| Version | 1.0.2 (versionCode 1) | 1.0.0 (versionCode 10000) |
| Size | 1,946,333,031 bytes (1.95 GB) | 220,250,898 bytes (220 MB) |
| Engine | Unity 2017.4.40f1 + IL2CPP | Cordova + PixiJS 6.3.0 + Booty5 2.5 + Box2D |
| Native code | `arm64-v8a`, `armeabi-v7a` | None |
| minSdk / targetSdk | 16 / 29 | 22 / 28 |
| Signature | v1 + v2 + v3, Android Debug certificate | v1 + v2, Android Debug certificate |
| Permissions | None | Storage, network state, internet |
| Debuggable | `false` | `true` |
| Content | Base game + DLC assets | Part of Inkwell Isle 1 + test levels |
| Online | None | Firebase signaling + custom WebRTC multiplayer |

## Cuphead v1.0.2 (Unity fan port)

### Key findings

| Item | Value |
|---|---|
| Package | `com.gabedeveloper.cuphead` |
| Version | 1.0.2 (versionCode 1) |
| Size | 1,946,333,031 bytes (1.95 GB) |
| ZIP entries | 1,551 |
| Engine | Unity 2017.4.40f1 + IL2CPP |
| ABI | arm64-v8a, armeabi-v7a |
| minSdk / targetSdk | 16 / 29 |
| Signature | v1 + v2 + v3, **Android Debug certificate** |
| Permissions | **None** (no INTERNET, storage, contacts, or location) |
| Components | One activity (`UnityPlayerActivity`); no services, receivers, or providers |
| SHA-256 | `67dc02c8d56c1b93c6a19ba26f7cd50f34b14b687358da6b1ca06d439b328f86` |

Internal summary: `classes.dex` is 84 KB (Unity Player only), native libraries total 110 MB, `assets/AssetBundles` is 1.79 GB across 419 files (stored uncompressed), and `assets/bin/Data` is 461 MB across 1,114 files. The assets include the base game and DLC “The Delicious Last Course” content (Saltbaker phases 1–4, snowcult, cowgirl, bishop, oldman, DLC maps and cutscenes) plus localization text in many languages; no Lao or Thai text was found.

**Security:** no permissions, ads, analytics, or mod-menu strings were found in static analysis. However, this is a third-party APK signed with a debug key — scan it with antivirus software and verify its hash before use.

## Cuphead CDV Pre-Beta 2.0.3 (HTML5 fan remake)

### Key findings

| Item | Value |
|---|---|
| Package | `com.andrewdev.cupheadgame` |
| Version | 1.0.0 (versionCode 10000); file name says 2.0.3 |
| Size | 220,250,898 bytes (220 MB) |
| ZIP entries | 1,242 |
| Engine | Cordova + PixiJS 6.3.0 + Booty5 2.5 + Box2D |
| Native libraries | None |
| minSdk / targetSdk | 22 / 28 |
| Signature | v1 + v2, **Android Debug certificate** |
| Permissions | Storage (read/write), network state, internet |
| Debuggable | `true` |
| SHA-256 | `3d1e01e263dcfcdeb0593b491e03e1af61e23fbd64e6db94c920066b127a5a70` |

The game is an HTML5/JavaScript fan remake running in an Android WebView. Its assets total 210.7 MiB, mostly PNG art (157.5 MiB) and audio (36.8 MiB). The main playable content is the tutorial, Elder Kettle’s house, the Inkwell Isle 1 map, Goopy Le Grande, and The Root Pack, plus test levels (`the_light`, `cupsnm`, `betatestloadout`, `test`). No Isle 2, Isle 3, or DLC content was found.

Three PC-format save slots are bundled; they appear to be blank templates. `notas.txt` explains that saves can be transferred between this fangame and Cuphead on PC.

Multiplayer uses Firebase as a signaling channel and a custom WebRTC data channel (`WebRTCDataPeer.js`) for peer-to-peer gameplay. The host creates a 6-character room code; the guest enters it; the host and guest exchange SDP/ICE data through Firebase and then play over the data channel. Only STUN servers are configured (no TURN relay), and the host is authoritative for scene loading and level events.

**Security:** the APK is debuggable, requests broad storage access, embeds a Firebase configuration, and does not appear to enforce a CSP. The Firebase API key values are not reproduced in the report. Firebase security rules were not tested. This is an unofficial fan project using Studio MDHR assets.

## How they differ

- **Not an update.** The two APKs have different packages, engines, signing keys, and asset structures. The “2.0.3” label belongs to the CDV project, not to a continuation of v1.0.2.
- **Different scope.** v1.0.2 is a 1.95 GB Unity build with base game and DLC assets; CDV is a 220 MB partial Isle 1 build with test levels. The size difference is about content, not just compression.
- **Different performance model.** v1.0.2 uses Unity native code; CDV runs in a WebView, so performance and compatibility depend on the device’s WebView.
- **Different security posture.** CDV is debuggable and requests storage/network permissions; v1.0.2 is not debuggable and requests no permissions. Both are unofficial and carry copyright risk.
- **They can coexist but cannot update each other.** Because the package names differ, they can be installed side by side; neither can replace or update the other.

## Method

- `unzip -l` — file list and sizes
- `aapt2 dump badging` / `permissions` / `xmltree` — package, SDK levels, ABI, manifest
- `apksigner verify --print-certs` — signature schemes and certificates
- Python `zipfile` — asset statistics and compression types
- `strings`, `readelf -lW` — native-library inspection (v1.0.2 only)
- `sha256sum`, `md5sum` — hashes
- Read-only inspection; no installation, execution, or modification of either APK

Full details are in the two analysis reports.

## Limitations

- Static analysis only — neither game was installed or run
- Runtime behavior (gameplay, multiplayer, file access, crashes) was not tested
- Firebase security rules and the multiplayer connection were not tested
- `libil2cpp.so` in v1.0.2 was not unpacked or patched for deeper logic analysis
- The presence of DLC assets does not prove that DLC is unlocked or fully playable
- Scene lists come from ZIP inspection; not every scene was confirmed playable
- This is not a 100% security guarantee

## Usage and contributions

- Issues and pull requests are welcome for corrections or additional analysis
- **Do not** submit the APK, Cuphead assets, or game code to this repository
- If you want to develop a game further, create a new project using **your own code and art**; do not reuse the original assets

## License

The documentation in this repository is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — see [LICENSE](LICENSE).

Suggested citation:

> “Cuphead Android APK — Static Analyses”, 2026, CC BY 4.0.
