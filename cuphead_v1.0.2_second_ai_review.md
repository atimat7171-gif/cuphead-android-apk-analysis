# Cuphead v1.0.2 for Android: A Plain-Language Explanation

## Summary

The file `cuphead_v1.0.2.apk` analyzed here is an Android version of Cuphead converted and distributed by a fan (a fan-made port), not an official app from Studio MDHR. Everything below comes from reading the file only (static analysis) — the game was not installed or run, so there is no confirmation that it actually plays correctly.

## 1. What this app is

**Verified findings:** The app displays the name “Cuphead”, uses package name `com.gabedeveloper.cuphead`, and is version 1.0.2 (versionCode 1). The file is 1.95 GB (1,946,333,031 bytes) and expands to 2.36 GB across 1,551 files. It was built with Unity 2017.4.40f1 and IL2CPP, supports arm64-v8a and armeabi-v7a CPUs (no x86), forces landscape orientation, and supports Android 4.1 and later (minSdk 16).

The most important detail is the signature: the file is signed with an **Android Debug certificate** (`CN=Android Debug`), not a Studio MDHR or Google Play key. This is evidence that it was assembled or repackaged by an individual outside the publisher, using the name “Gabe Developer” according to the package and documentation.

**Inference:** Based on the package name and the details above, this is a conversion of the PC version of Cuphead to run on Android, not a game developed for Android from the start.

## 2. Internal structure

**Verified findings:** The APK is divided into four main parts:

- **`classes.dex` (84 KB)** — Java code for the Unity loader only: 32 `com.unity3d.player.*` class references; no additional code from the porter.
- **Native libraries (`lib/`), 110 MB total** — only three files per architecture: `libil2cpp.so` (game code, 38.3 MiB), `libunity.so` (engine, 18.4 MiB), and `libmain.so` (very small).
- **`assets/AssetBundles` (1.79 GB, 419 files)** — images/textures, audio, and fonts. These files are stored **uncompressed**, which lets the game read them quickly but makes the APK much larger.
- **`assets/bin/Data` (461 MB, 1,114 files)** — Unity data such as scenes, sharedassets, and multilingual text. There is also `res/` (icons, 81 KB) and `META-INF/` (signatures, 301 KB).

**Inference:** `libil2cpp.so` contains Steamworks strings (`ISteamApps_*`), which are remnants of the original PC code. They do not work on Android and do not mean the game can connect to Steam.

## 3. Game content

**Verified findings:** There are at least 83 level/phase atlases. File names show many bosses, including vegetables, flowers, frogs, slime, a dragon, a bee, a robot, a pirate, a train, King Dice, and the Devil. There are also several platforming levels (forest, harbor, mountain, circus, funhouse, and a large tree).

Evidence of the DLC “The Delicious Last Course” is also clear: `atlas_saltbaker_phase1` through `phase4`, `snowcult`, `cowgirl`, `bishop`, `oldman`, DLC maps, DLC title screens, DLC intro/ending/credits scenes, and DLC achievements. The app icon shows Cuphead, Mugman, and Ms. Chalice.

On the audio side, there are 132 music/sound files (about 106 MB), including about 61 base-game tracks plus DLC tracks and ambient sound effects. For fonts and other assets, there are 20 font bundles and 31 other bundles (font-related and screen effects). The localization text includes English, French, Italian, German, Spanish, Portuguese, Russian, Polish, Chinese, Japanese, and Korean. **No Lao or Thai text was found.**

**Inference:** Because DLC assets are complete, it is likely that DLC is included in the game, but static analysis cannot confirm that it is unlocked and fully playable. Likewise, it is not known whether the menu lets the player select every language.

## 4. Safety and privacy

**Verified findings (positive):** The app **requests no permissions at all** — no INTERNET, no access to files, contacts, or location. According to the manifest, it therefore cannot send data over the internet or load ads. The app has only one activity (`UnityPlayerActivity`) and no hidden services, receivers, or providers. No advertising SDK or mod menu was found; the “Frida” match is only part of the word “Friday”, and “hack” comes from Unity’s own error messages.

**Cautions:** It is still a third-party APK signed with a debug key and has no official update channel. Mod-menu APKs with the same package name exist online, which can cause confusion; this file does not contain mod-menu strings, but static analysis is not a 100% guarantee. In addition, `libil2cpp.so` is large (38 MB), so every piece of logic cannot be checked by hand.

**Limitations:** This is static analysis only. `libil2cpp.so` was not unpacked or patched to read deeper logic, and runtime behavior (network, file access, crashes) was not tested. The absence of permissions is a strong indicator, but it does not replace dynamic security testing.

## 5. Installation and risks

**Verified findings:** Installation requires about 4 GB of free space (1.95 GB APK plus extracted libraries) and about 2.1 GB after installation. No separate OBB file is needed because everything is inside the APK. “Install from unknown sources” must be enabled, and any other installed version must be uninstalled first because the signing keys differ. The test device (Android 17, arm64, 4 KB page size) meets the minimum requirements.

**Inferred risks:** (1) Copyright — Cuphead is the property of Studio MDHR, and this APK is distributed unofficially. (2) Quality — this is beta 1.0.2, so bugs are possible; there is no cloud save and no updates. (3) Compatibility — Unity 2017 is an old engine, and newer devices using 16 KB pages may fail to load the game. (4) Security — even without permissions or INTERNET, you should scan the APK with antivirus software and verify the SHA-256 (`67dc02c8…328f86`) before installing if you want to confirm it is the same file.

## Conclusion

This is a large Cuphead fan port that includes the main game and DLC assets. It requests no permissions and makes no internet connection, which is a strong privacy positive, but it is still an unverified third-party app. Readers should understand that this report contains no runtime testing; all information comes from reading the file only.

---

*This review was produced from the Markdown analysis report only. No APK or game assets are included in this repository.*
