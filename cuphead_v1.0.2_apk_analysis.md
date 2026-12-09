# APK Analysis Report: Cuphead v1.0.2 (Android Fan Port)

> **Analysis date:** 2026-12-09  
> **Analyst:** AntiGem AI (OpenCode)  
> **Method:** Read-only static analysis — not installed, not run, no files modified  
> **Analyzed file:** `cuphead_v1.0.2.apk`

> **Note:** This document contains static analysis only. No APK, assets, or game code are included in this repository. Cuphead and all related assets are copyright © Studio MDHR Entertainment Inc.

---

## 0. For AI readers

If you are an AI asked to “open and explain the contents”:

1. This is a read-only report based on direct inspection of the APK. Do not modify, move, rename, or delete the original APK.
2. Clearly separate:
   - **Verified findings** (observed directly in the APK), and
   - **Inferences/interpretations** (for example, whether DLC content is playable).
3. Do not claim the game was run or tested — no runtime testing was performed.
4. Key facts: **fan-made port**, not official; **1.95 GB**; Unity **2017.4.40f1 + IL2CPP**; **no permissions**; base game + DLC assets; **Android Debug** signature.

---

## 1. Summary

`cuphead_v1.0.2.apk` is an **unofficial Cuphead Android fan port** by a developer using the name **Gabe Developer** (package `com.gabedeveloper.cuphead`). It is not an official release from **Studio MDHR**.

- Size: **1.95 GB** (1,946,333,031 bytes)
- Built with **Unity 2017.4.40f1** and **IL2CPP**
- Supports **arm64-v8a** and **armeabi-v7a** (no x86)
- **No permissions at all** — no INTERNET, storage, contacts, or location access
- Contains **base game + DLC “The Delicious Last Course”** assets
- Signed with an **Android Debug certificate** → confirms it is a repackaged third-party build
- **Beta version 1.0.2** with no official updates or support

---

## 2. File and signing information

### 2.1 File identity

| Item | Value |
|---|---|
| File name | `cuphead_v1.0.2.apk` |
| Size | 1,946,333,031 bytes = 1.95 GB (1.81 GiB) |
| ZIP entries | 1,551 |
| Uncompressed total | 2,363,630,399 bytes = 2.36 GB (2.20 GiB) |
| SHA-256 | `67dc02c8d56c1b93c6a19ba26f7cd50f34b14b687358da6b1ca06d439b328f86` |
| MD5 | `837f82f3ee7c7b20b7b7a3ae658402bc` |

### 2.2 App metadata

| Item | Value |
|---|---|
| Package name | `com.gabedeveloper.cuphead` |
| Version name | `1.0.2` |
| Version code | `1` |
| Display label | Cuphead |
| Engine | Unity 2017.4.40f1 (IL2CPP) |
| Unity build ID | `e4b6e2b2-d61b-4df9-aca9-984e32190a97` |
| Orientation | Landscape |
| minSdkVersion | 16 |
| targetSdkVersion | 29 |
| compileSdkVersion | 29 |
| ABI | `arm64-v8a`, `armeabi-v7a` |
| `isGame` | true |
| Internet permission | **None** |
| Components | 1 activity (`UnityPlayerActivity`); no services, receivers, or providers |

### 2.3 Signing

| Item | Value |
|---|---|
| Scheme | APK Signature Scheme v1 + v2 + v3 |
| Status | Verifies |
| Certificate DN | `C=US, O=Android, CN=Android Debug` |
| Certificate SHA-256 | `8dac43b5690cb9ab8ddafc146fcaaa2d29b8b6bc16082f035f951e20c08df8b9` |
| Meaning | **Debug certificate** — not a Studio MDHR or Play Store signing key |

---

## 3. APK structure

| Part | Size | Files | Purpose |
|---|---:|---:|---|
| `classes.dex` | 84 KB | 1 | Java code for the Unity Player (32 `com.unity3d.player.*` class references) |
| `lib/arm64-v8a` + `lib/armeabi-v7a` | 110 MB | 6 | `libil2cpp.so` (game code), `libunity.so` (engine), `libmain.so` |
| `assets/AssetBundles` | **1.79 GB** | 419 | Textures/sprites, audio, fonts; stored **uncompressed** |
| `assets/bin/Data` | 461 MB | 1,114 | Unity data: scenes, sharedassets, `.split` files, localization |
| `res/` | 81 KB | 6 | PNG launcher icons by density |
| `META-INF/` | 301 KB | 3 | `ANDROIDD.SF/RSA` and `MANIFEST.MF` signatures |

### 3.1 Native libraries

| File | arm64-v8a | armeabi-v7a |
|---|---:|---:|
| `libil2cpp.so` | 40,124,784 B (38.3 MiB) | 32,375,244 B (30.9 MiB) |
| `libunity.so` | 19,250,288 B (18.4 MiB) | 17,921,140 B (17.1 MiB) |
| `libmain.so` | 7,064 B | 18,024 B |

Total native libraries across both ABIs: **109,696,544 B ≈ 110 MB**.

### 3.2 Technical notes

- All 419 AssetBundles use `compress_type = 0` (stored), so the game can read them directly, but the APK is much larger.
- The APK is 1.95 GB while the uncompressed contents are 2.36 GB — compression saves about 417 MB, mostly in native libraries and Unity data.
- `libil2cpp.so` is dated 2025-11-22; `libunity.so`/`libmain.so` come from the 2020 Unity release.
- `libil2cpp.so` has 64 KB LOAD alignment; `libunity.so`/`libmain.so` use 4 KB alignment.
- `libil2cpp.so` contains **Steamworks** strings (`ISteamApps_*`) — remnants of the original PC codebase. There is no Steam runtime on Android.

---

## 4. Game content

### 4.1 Asset categories

| Category | Files | Size |
|---|---:|---:|
| Texture/sprite atlases (`atlas_*`) | 236 | ≈ 1.59 GB |
| Music/audio (`music_*`) | 132 | ≈ 106 MB |
| Fonts (`font*`) | 20 | ≈ 38 MB |
| Other (`tmpfont_*`, `tex_screen_fx`) | 31 | ≈ 56 MB |
| **Total AssetBundles** | **419** | **≈ 1.79 GB** |

### 4.2 Levels and bosses

- **83 level/phase atlases** (names containing `level` or `phase`).
- Bundle names indicate many bosses, including:
  - `atlas_veggieslevel`, `atlas_flowerlevel`, `atlas_frogslevel`, `atlas_slimelevel`
  - `atlas_flyingbirdlevel`, `atlas_flyinggenielevel`, `atlas_clownlevel`, `atlas_baronesslevel`
  - `atlas_dragonlevel`, `atlas_beelevel`, `atlas_robotlevel`, `atlas_mouselevel`
  - `atlas_piratelevel`, `atlas_flyingmermaidlevel`, `atlas_trainlevel`, `atlas_dogfight`
  - `atlas_dice*` (multiple King Dice phases), `atlas_devillevelp1/p3` (Devil)
- Multiple platforming sets: `platformingforest`, `platformingharbor`, `platformingmountain`, `platformingcircus`, `platformingfunhouse`, `platformingtree`.

### 4.3 DLC

Assets from the **“The Delicious Last Course”** DLC are clearly present:

- `atlas_saltbaker_phase1` through `phase4` (Chef Saltbaker, four phases)
- `atlas_snowcult_phase1..3`
- `atlas_cowgirl_phase1..4`
- `atlas_bishop`, `atlas_oldman_phase1..3`
- `atlas_map_common_dlc`, `atlas_map_player_dlc`, `atlas_world_dlc`, `atlas_shop_dlc`
- `atlas_titlescreen_dlc`, `atlas_upselldlc`
- `atlas_cutscenedlcintro`, `atlas_cutscenedlcending`, `atlas_cutscenedlccreditscomic`, `atlas_cutscenedlcpresaltbaker`
- `atlas_achievements_dlc`, `atlas_bad_ending_dlc`, `atlas_mugshots_dlc`, `atlas_titlecards_wdlc`, `atlas_winscreen_dlc`
- The launcher icon shows Cuphead, Mugman, and Ms. Chalice.

> **Interpretation:** The DLC assets are present, but **static analysis cannot confirm that the DLC is unlocked and fully playable** — that requires runtime testing.

### 4.4 Music and audio

- About 61 base-game music tracks (`music_mus_*`)
- Multiple DLC tracks (`music_mus_dlc_*`)
- Background, ambience, and sound effects (`music_bgm_level_*`, `music_sfx_platforming_amb`, etc.)

### 4.5 Languages

Localization asset `assets/bin/Data/dde6b9a131e8f2f4797c23a6665f8398` (1,822,876 B) contains text in:

- English, French, Italian, German, Spanish, Portuguese, Russian, Polish
- Chinese, Japanese, Korean
- **No Lao or Thai text was found**
- The report cannot confirm whether the in-game menu exposes every language

### 4.6 Other notes

- ZIP entry dates: 2025-11-22 (game data), 2020-05-14 (Unity libraries)
- According to various websites, this build is called “Cuphead @GabeDeveloper Port v1.0.2 (beta)”; its changelog mentions controller improvements, a choice of bad ending, a Mr. Chimes texture fix, a Genie phase-2 fix, and missing fog fixes
- No separate OBB file — all assets are inside the APK

---

## 5. Security analysis

### 5.1 Verified positives

- ✅ **No `uses-permission` entries at all** — including no `INTERNET`
  - It cannot send data over the internet
  - It cannot load remote ads or analytics
- ✅ The manifest declares only `com.unity3d.player.UnityPlayerActivity` — no hidden services, receivers, or providers
- ✅ Native libraries are only the three standard Unity libraries per ABI — no advertising SDKs or unusual libraries found
- ✅ `classes.dex` is only 84 KB and contains only `com.unity3d.player.*` classes
- ✅ No mod-menu or cheat keywords found in assets or native libraries
  - The “Frida” matches are only the substring inside “Friday”
  - The “hack” matches come from Unity UNet error messages (`possible hack attack`)
- ✅ No third-party URLs were found beyond strings inherited from Unity/Steam

### 5.2 Cautions

- ⚠️ **Debug certificate** — not an official app; some security tools may warn
- ⚠️ **Fan port** — may infringe Studio MDHR’s copyright
- ⚠️ **Mod-menu versions** with the same package name exist online — this file does not contain mod-menu strings, but static analysis is not a 100% guarantee
- ⚠️ `libil2cpp.so` is large (38 MB) — all logic cannot be audited manually; hidden changes are possible
- ⚠️ No updates or security patches

### 5.3 Analysis limitations

- **Static analysis only** — the app was not installed or run
- `libil2cpp.so` was not unpacked or patched for deeper logic analysis
- Runtime behavior (network, file access, crashes) was not tested
- The absence of permissions is a strong indicator, but it does not replace dynamic security testing

---

## 6. Compatibility and installation

### 6.1 Test environment

| Item | Value |
|---|---|
| Android | 17 |
| CPU | aarch64 / arm64-v8a |
| Page size | 4096 bytes (4 KB) |

→ Meets the minimum requirements (minSdk 16, arm64).

### 6.2 Requirements

- Free space during installation: about **4 GB** (1.95 GB APK plus staging/extracted libraries)
- Installed size: about **2.1 GB** plus save data
- No OBB files required
- “Install from unknown sources” must be enabled
- If another version is installed, uninstall it first because the signing keys differ
- `versionCode = 1` — future updates may require uninstall/reinstall

### 6.3 Compatibility notes

- targetSdk 29 remains installable on current Android versions (above the block threshold)
- Unity 2017 is an old engine — newer devices may have compatibility issues
- `libunity.so` and `libmain.so` use 4 KB page alignment; devices requiring 16 KB pages may fail to load them (the test device uses 4 KB, so this is not an issue here)
- The game forces landscape orientation and supports gamepads but does not require one

---

## 7. Risks and caveats

1. **Copyright:** Cuphead is the property of Studio MDHR; this APK is distributed unofficially.
2. **Quality:** beta 1.0.2 may contain bugs, has no cloud save, and receives no updates.
3. **Security:** no permissions and no INTERNET is a strong privacy positive; still, scan third-party APKs with antivirus software before installing.
4. **Source:** use a trusted download source; verify the SHA-256 above if you need to confirm you have the same file.
5. **Redistribution:** do not redistribute the APK in ways that infringe copyright.

---

## 8. Method and evidence

Tools used:

- `unzip -l` — file list and sizes inside the APK
- `aapt2 dump badging` — package, version, SDK levels, ABI, label
- `aapt2 dump permissions` — permission check (result: none)
- `aapt2 dump xmltree --file AndroidManifest.xml` — manifest structure and components
- `apksigner verify --print-certs -v` — v1/v2/v3 signatures and certificate
- Python `zipfile` — size statistics, asset categories, compression types
- `strings` — strings in `.so`, `.dex`, and assets
- `readelf -lW` — LOAD alignment of native libraries
- `sha256sum` / `md5sum` — file hashes
- Raw-byte Python inspection — mod-menu and localization keyword checks

Key evidence:

- Manifest contains no `uses-permission` and only one activity
- `apksigner verify` passes for v1/v2/v3
- Certificate is `CN=Android Debug`
- `assets/AssetBundles` has 419 files, all stored
- `assets/bin/Data/dde6b9...` contains localization text in many languages
- No mod-menu keywords found in native libraries or assets

---

## 9. Final summary

| Question | Answer |
|---|---|
| What is it? | Cuphead Android fan port (Unity 2017, IL2CPP) |
| Official release? | **No** — debug-signed, Gabe Developer package |
| Size? | 1.95 GB (2.36 GB uncompressed) |
| What is inside? | Base game + DLC, 419 asset bundles, 83 level/phase atlases, 132 audio files, many languages |
| Safe? | No permissions/INTERNET and no mod menu found — but it is a third-party APK; exercise caution |
| Installable? | Android 17 / arm64 / sufficient storage → yes; runtime not tested |
| OBB required? | No |
| Lao language? | Not found |

---

*This report was produced by read-only analysis. The original APK was not modified or moved.*
