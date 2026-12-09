# Cuphead v1.0.2 Android APK — Static Analysis

## Summary

This repository contains **static-analysis documentation** for `cuphead_v1.0.2.apk`, an unofficial **Cuphead Android fan port** using package `com.gabedeveloper.cuphead`. The analysis was performed read-only — the APK was not installed or run.

> **This repository does not contain the APK, game assets, or game code.**  
> Cuphead and all related assets are copyright © Studio MDHR Entertainment Inc. This repository is not affiliated with or endorsed by Studio MDHR. The material is provided for educational and security-research purposes only.

## Repository contents

| File | Description |
|---|---|
| [`cuphead_v1.0.2_apk_analysis.md`](cuphead_v1.0.2_apk_analysis.md) | Detailed analysis: APK structure, native libraries, assets, security, installation, limitations |
| [`cuphead_v1.0.2_second_ai_review.md`](cuphead_v1.0.2_second_ai_review.md) | Plain-language explanation written by a second AI that read the report above |
| [`LICENSE`](LICENSE) | CC BY 4.0 license for the documentation |

## Key findings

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

## Method

- `unzip -l` — file list and sizes
- `aapt2 dump badging` / `permissions` / `xmltree` — package, SDK levels, ABI, manifest
- `apksigner verify --print-certs` — v1/v2/v3 signatures
- Python `zipfile` — asset statistics and compression types
- `strings`, `readelf -lW` — native-library inspection and alignment
- `sha256sum`, `md5sum` — hashes

Full details are in the [analysis report](cuphead_v1.0.2_apk_analysis.md).

## Limitations

- Static analysis only — the game was not installed or run
- `libil2cpp.so` was not unpacked or patched for deeper logic analysis
- Runtime behavior (network, file access, crashes) was not tested
- The presence of DLC assets does not prove that DLC is unlocked or fully playable
- This is not a 100% security guarantee

## Usage and contributions

- Issues and pull requests are welcome for corrections or additional analysis
- **Do not** submit the APK, Cuphead assets, or game code to this repository
- If you want to develop a game further, create a new project using **your own code and art**; do not reuse the original assets

## License

The documentation in this repository is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — see [LICENSE](LICENSE).

Suggested citation:

> “Cuphead v1.0.2 Android APK — Static Analysis”, 2026, CC BY 4.0.
