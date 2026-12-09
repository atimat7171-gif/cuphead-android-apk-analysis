# APK Analysis Report: Cuphead CDV Pre-Beta 2.0.3 (Android Fan Remake)

> **Analysis date:** 2026-12-09  
> **Analyst:** AntiGem AI (OpenCode)  
> **Method:** Read-only static analysis — not installed, not run, no files modified  
> **Analyzed file:** `Cuphead CDV Pre-Beta 2.0.3 Hotfix 15.05.2022.apk`  
> **Size:** 220,250,898 bytes (210.0 MiB)  
> **SHA-256:** `3d1e01e263dcfcdeb0593b491e03e1af61e23fbd64e6db94c920066b127a5a70`  
> **MD5:** `324fb445ce0ac75d742a1f19c37111eb`

> **Note:** This document contains static analysis only. No APK, assets, or game code are included in this repository. Cuphead and all related assets are copyright © Studio MDHR Entertainment Inc.

---

## 1. Summary

- The new APK is **not an update** to `cuphead_v1.0.2.apk`. It is a separate fan project called **Cuphead CDV** by **AndrewDev**.
- The previous APK (`cuphead_v1.0.2.apk`) is a Unity 2017.4.40f1 + IL2CPP build, 1.95 GB, containing the base game and DLC assets, with package `com.gabedeveloper.cuphead`.
- The new APK is an HTML5/JavaScript game running in a Cordova WebView, 220 MB, containing only part of Inkwell Isle 1 plus test levels, with package `com.andrewdev.cupheadgame`.
- The two use different engines, packages, signing keys, and asset structures. They **cannot update or install over each other**.
- The new APK is a debug build: `debuggable=true`, signed with an Android Debug certificate, requests four permissions, and includes Firebase/WebRTC multiplayer.
- The previous APK is also debug-signed but `debuggable=false`, requests no permissions, and has no network access.
- Neither app is official, and both use Studio MDHR assets without permission.

---

## 2. Core APK data

| Item | Value |
|---|---|
| Display label | Cuphead |
| Package | `com.andrewdev.cupheadgame` |
| Version name | `1.0.0` |
| Version code | `10000` |
| File name | Pre-Beta 2.0.3 Hotfix 15.05.2022 |
| minSdkVersion | 22 (Android 5.1) |
| targetSdkVersion | 28 (Android 9) |
| compileSdkVersion | 28 |
| Launch activity | `com.andrewdev.cupheadgame.MainActivity` |
| Native libraries | None (0 `.so` files) |
| File size | 220,250,898 bytes (210.0 MiB) |
| Uncompressed size | 222,944,047 bytes (212.6 MiB) |
| ZIP entries | 1,242 |
| DEX files | 2 |
| Signature | Android Debug, v1 + v2 |
| Debuggable | `true` |

The manifest version name is `1.0.0` even though the file name says `2.0.3`. This is a development-build detail: the file name is the project’s release label, but the manifest version was not bumped. The installed app label is simply **“Cuphead”**, not “Cuphead CDV”.

`minSdkVersion 22` means Android 5.1 or newer is required. `targetSdkVersion 28` means the app was built for Android 9 behavior; both SDK numbers are old compared with current Android releases, so compatibility on newer devices is not guaranteed.

The APK contains no native `.so` libraries. The game runs through Android’s WebView instead of a Unity native runtime.

### 2.1 Signing

| Item | Value |
|---|---|
| Scheme | APK Signature Scheme v1 (JAR signing) + v2 |
| Status | Verifies |
| Certificate DN | `C=US, O=Android, CN=Android Debug` |
| Certificate SHA-256 | `46dea2a65039149f5ba8e7e8cd1f26a15ca99bf60e86bf129d3fd6cc72626491` |
| Key | RSA 2048-bit |
| Meaning | Debug certificate — not a release key from Studio MDHR or Google Play |

This is a debug certificate, not a protected release identity. Anyone who modifies the APK can sign it with a different key, and there is no trusted update path.

### 2.2 Permissions

| Permission | Likely purpose |
|---|---|
| `READ_EXTERNAL_STORAGE` | Read external files (save/import) |
| `WRITE_EXTERNAL_STORAGE` | Write or modify external files |
| `ACCESS_NETWORK_STATE` | Check network availability |
| `INTERNET` | Online features, Firebase, multiplayer |

No camera, microphone, location, contacts, or SMS permissions were found. The storage permissions are broader than a typical game needs; their exact use was not runtime-tested.

---

## 3. APK structure

| Part | Uncompressed size |
|---|---:|
| `assets/cupheadgame/` | 210.7 MiB |
| `res/` | 1.2 MiB |
| `META-INF/` | 0.3 MiB |
| `assets/www/` (Cordova shell) | 0.2 MiB |
| Root-level files | 0.2 MiB |

### 3.1 Main file types

| Extension | Size |
|---|---:|
| `.png` | 157.5 MiB |
| `.ogg` | 26.1 MiB |
| `.jpg` | 14.1 MiB |
| `.mp3` | 10.7 MiB |
| `.js` | 2.4 MiB |
| `.cup` | 0.5 MiB |
| `.dex` | 0.2 MiB |
| `.otf` | 0.2 MiB |
| `.json` | 0.2 MiB |

The APK is dominated by 2D art and audio. There are no large 3D models or video files. The largest individual files are:

- `MUS_ElderKettle_Orch.mp3` — 4.8 MiB
- `MUS_Slime.ogg` — 3.8 MiB
- `MUS_Intro.ogg` — 3.7 MiB
- `MUS_BotanicPanic.mp3` — 3.7 MiB
- `world1_large_island_main_01/02.png` — 3.4/3.3 MiB
- Mugman/Cuphead sprite atlases — 3.3/3.0 MiB

The new APK is about **8.8× smaller** than the 1.95 GB Unity build. That is not because of better compression; it is because the new APK contains far less content and has no native runtime or DLC.

---

## 4. Technology and architecture

### 4.1 No Unity runtime

The APK does not contain `libunity.so`, `libil2cpp.so`, or any other native library. It runs an HTML5/JavaScript game inside **Android WebView** through **Apache Cordova**.

### 4.2 Main engine components

`assets/cupheadgame/main.json` lists the load order:

- **PixiJS 6.3.0** — 2D renderer (compiled 23 March 2022)
- **Booty5 2.5** — game framework
- **Box2D** (`box2dweb.min.js`) — physics
- **pixi3d** — optional 3D layer
- **booty5.sound** — audio
- **firebase-app / firebase-database** — online services
- **WebRTCDataPeer** — peer-to-peer connection
- **xml2js / ini** — data parsing
- **Game.js** — main game code

### 4.3 Cordova plugins

- File
- FullScreen
- ScreenOrientation
- NetworkStatus
- Clipboard
- StatusBar
- Whitelist
- Permissions
- ChromeSystemMemory

`res/xml/config.xml` describes the project as **“A fangame made with effort.”** and lists the author as **AndrewDev738**.

### 4.4 Game structure

- Game scripts use the `.cup` extension.
- Scenes use `.scene` plus `level.json` and `bossData.json`.
- Saves are `.sav` files in JSON format.
- The header of `Game.js` says **CUPHEAD CDV / AUTHOR: ANDREWDEV** and tells users they may modify the code, but must not claim it as their own.

### 4.5 Online and multiplayer

- `WIFI_MULTIPLAYER.cup` contains an embedded **Firebase Realtime Database** configuration (`apiKey`, `databaseURL`, `projectId`). The values are not reproduced in this report.
- Firebase is used as a **signaling channel**, not for gameplay traffic.
- The WebRTC layer is a custom wrapper in `WebRTCDataPeer.js` (written by AndrewDev), not the PeerJS library. It creates a negotiated `RTCDataChannel` and encodes the SDP offer/answer plus ICE candidates into a base64 string.
- Host flow: create a WebRTC offer, generate a 6-character room code, write `{hostCode, guestCode}` to Firebase under that room code, and wait for the guest.
- Guest flow: enter the 6-character room code, read the host’s offer from Firebase, create an answer, and write it to `guestCode`.
- Host flow (continued): read the guest’s answer, complete the WebRTC handshake, and remove the Firebase room entry. Gameplay then runs peer-to-peer over the data channel.
- The host is authoritative for scene loading and level events. Inputs are exchanged at up to 60 Hz when they change, and position/velocity corrections are sent periodically to reduce drift.
- The guest controls player 2 only and the host controls player 1 only. The guest’s pause button is hidden; the host can pause and remove player 2.
- Only Google STUN servers are configured; there is no TURN relay. Connections can fail on restrictive or symmetric NAT networks.
- The data channel ID is derived from `new Date().getMonth()`, so both peers must agree on the current month for the negotiated channel to match.
- There is no matchmaking or account system; players exchange the room code manually. The room entry is short-lived and removed after connection, but Firebase security rules were not tested.

---

## 5. Game content

### 5.1 Scenes (575 files)

| Scene | Files | Note |
|---|---:|---|
| `slime` | 136 | Goopy Le Grande level |
| `veggies` | 99 | The Root Pack level (potato/onion/carrot) |
| `elder_kettle_house` | 60 | Elder Kettle’s house |
| `winscreen` | 48 | Victory screen |
| `inkwellIsle1` | 30 | Inkwell Isle 1 map |
| `intro_book_cutscene` | 29 | Opening book cutscene |
| `common_worldmap` | 25 | Shared world-map components |
| `common_bosslevel` | 23 | Shared boss-level components |
| `title` | 20 | Title screen |
| `common_platforming` | 18 | Shared platforming components |
| `tutorial` | 17 | Tutorial level |
| `common_level` | 15 | Shared level components |
| `betatestloadout` | 13 | Loadout test |
| `the_light` | 9 | Test level (500 HP) |
| `common` | 9 | Shared components |
| `cupsnm` | 8 | Test/bonus level |
| `notice` | 6 | Notice screen |
| `main_menu` | 6 | Main menu |
| `test` | 3 | Test level |
| `clown` | 1 | Leftover sound effect |

The file count is not the number of playable levels. Many files are art, audio, scripts, or shared components.

### 5.2 Playable content

Based on the scene structure, the main playable content appears to be:

- Tutorial
- Elder Kettle’s house
- Inkwell Isle 1 map
- **Goopy Le Grande** (`slime`)
- **The Root Pack** (`veggies`)

There are also test/bonus scenes: `the_light`, `cupsnm`, `betatestloadout`, `test`, and a leftover `clown` sound.

**No Isle 2, Isle 3, DLC levels, or full-game content were found.** This is consistent with the Pre-Beta label.

### 5.3 Bundled saves

- Three slots: `cuphead_player_data_v1_slot_0/1/2.sav`
- 16,199 bytes each
- Blank/default save data in the PC game’s format
- `notas.txt` is in Spanish and explains that the saves come from the PC version and can be transferred between this fangame and the original game

The PC-format saves are additional evidence that this is a fan project designed for compatibility with Cuphead on PC. The bundled files appear to be templates, not personal user data.

---

## 6. Comparison with Cuphead v1.0.2

| Item | v1.0.2 (old) | CDV Pre-Beta 2.0.3 (new) |
|---|---|---|
| Project type | Unity port with full game content (Gabedeveloper) | HTML5 fan remake (AndrewDev) |
| Package | `com.gabedeveloper.cuphead` | `com.andrewdev.cupheadgame` |
| Version name / code | `1.0.2` / `1` | `1.0.0` / `10000` |
| File name | `cuphead_v1.0.2.apk` | `Cuphead CDV Pre-Beta 2.0.3 Hotfix 15.05.2022.apk` |
| Size | 1,946,333,031 B (1.95 GB) | 220,250,898 B (220 MB) |
| ZIP entries | 1,551 | 1,242 |
| Engine | Unity 2017.4.40f1 + IL2CPP | Cordova + PixiJS 6.3.0 + Booty5 2.5 + Box2D |
| Native code | arm64-v8a, armeabi-v7a (3 `.so` per ABI) | None |
| minSdk / targetSdk | 16 / 29 | 22 / 28 |
| Signature | Android Debug (V3 signer present) | Android Debug (v1 + v2) |
| Debuggable | `false` | `true` |
| Permissions | None | 4 (storage, network state, internet) |
| Content | Base game + DLC, 83 level/phase atlases, 419 AssetBundles | Part of Isle 1 + test levels, no DLC |
| Online | None | Firebase + WebRTC multiplayer |
| Save format | Unity save | PC-format 3 slots |
| Install over each other | No | No |
| Official status | Unofficial | Unofficial |

### 6.1 Additional notes on the old APK

- It is a Unity build with full game and DLC assets embedded.
- It requests no permissions and has `debuggable=false`.
- It is signed with an Android Debug certificate, but with a different certificate from the new APK.
- It is much larger and uses native code, which generally gives better performance than a WebView.
- The 419 AssetBundles and 83 level/phase atlases come from the previous v1.0.2 analysis.

### 6.2 Additional notes on the new APK

- It is a JavaScript fan project whose main code is readable and editable, as stated in `Game.js`.
- It is about 8.8× smaller because it has no DLC, no full-game content, and no native runtime.
- It is suitable for a light trial, but performance and compatibility depend on the device’s WebView.
- It has online features that the old APK does not have.

---

## 7. What the differences mean

1. **It is not an update.** The two APKs are separate projects with separate engines and packages. The “2.0.3” label does not mean it follows v1.0.2.
2. **The size difference is about scope.** 1.95 GB versus 220 MB reflects full game + DLC + native runtime versus a partial Isle 1 build running in a WebView.
3. **The gameplay experience differs.** The old APK uses Unity native code and is generally smoother for a full game. The new APK is a web game that may stutter or behave differently on specific devices.
4. **The security profile differs.** The new APK is debuggable, requests more permissions, and has online features. The old APK has fewer permissions and no network access, but it still infringes copyright.
5. **They serve different purposes.** Use the old APK if you want full content; try the new one if you want a light fan remake with multiplayer. Neither should be installed on a primary device unless you trust the source.

---

## 8. Risks and caveats

- **Debug build:** `debuggable=true` and a debug certificate mean there is no protected release identity. Anyone with device or file access can attach a debugger, modify the APK, or re-sign it. It is not suitable as a normal production app.
- **Storage access:** The app requests broad read/write access to external storage. This is more than a typical game needs; deny or limit it if possible.
- **Firebase API key in the client:** A Firebase API key embedded in JavaScript is an identifier, not a secret. Security depends on Firebase security rules. The rules were **not tested** for this report.
- **WebView and CSP:** The game loads HTML/JS in a WebView. The CSP meta tag in `index.html` is commented out, and no CSP preference was found in `config.xml`, so the app does not appear to enforce a CSP. `access origin="*"` allows network requests to any origin, and `allow-intent` supports `http://*/*` and `https://*/*`. However, `allow-navigation` is limited to `cdvfile:*`, so the WebView itself is not configured to navigate to arbitrary remote pages.
- **No native libraries:** This reduces the native attack surface, but the WebView and JavaScript engine remain an attack surface.
- **Copyright:** The app uses Studio MDHR’s names, characters, art, and music. It is not official and could be removed or blocked.

---

## 9. Limitations

- This is a **static** analysis only; the APK was not installed or run.
- Gameplay, multiplayer, Firebase security rules, and runtime behavior were not tested.
- The scene and asset lists come from ZIP listings and JSON/JS inspection; not every scene was confirmed playable.
- The “fan game” conclusion comes from `Game.js`, `config.xml`, and `notas.txt` inside the APK; external release history was not investigated.
- Old APK data (419 AssetBundles, 83 atlases) comes from the previous v1.0.2 analysis.

**Verified directly:** package, version, SDK levels, signature, permissions, debuggable flag, ZIP entry count, absence of native libraries, engine file versions, scene list, presence of Firebase configuration, and save files.

**Inferred:** the fan-project status, which scenes are fully playable, and the exact purpose of each permission.

---

## 10. Conclusion

The new APK is **Cuphead CDV Pre-Beta 2.0.3**, an HTML5/JavaScript fan remake running in a Cordova WebView. It is 220 MB, contains only part of Inkwell Isle 1 plus test levels, has no DLC, but adds online multiplayer through Firebase/WebRTC. It is **not an update** to the 1.95 GB Unity-based Cuphead v1.0.2, which contains the base game and DLC assets. Both are unofficial and carry copyright risk; avoid installing them on a primary device and do not grant storage or network permissions unless necessary.

---

## Appendix: Quick reference

```
File: Cuphead CDV Pre-Beta 2.0.3 Hotfix 15.05.2022.apk
Size: 220,250,898 bytes
SHA-256: 3d1e01e263dcfcdeb0593b491e03e1af61e23fbd64e6db94c920066b127a5a70
MD5: 324fb445ce0ac75d742a1f19c37111eb
Package: com.andrewdev.cupheadgame
versionName: 1.0.0
versionCode: 10000
minSdk: 22
targetSdk: 28
Signature: Android Debug (v1 + v2)
Cert SHA-256: 46dea2a65039149f5ba8e7e8cd1f26a15ca99bf60e86bf129d3fd6cc72626491
Debuggable: true
Native libs: none
ZIP entries: 1,242
```

```
Old: cuphead_v1.0.2.apk
Size: 1,946,333,031 bytes
SHA-256: 67dc02c8d56c1b93c6a19ba26f7cd50f34b14b687358da6b1ca06d439b328f86
Package: com.gabedeveloper.cuphead
versionName: 1.0.2
versionCode: 1
minSdk: 16
targetSdk: 29
Signature: Android Debug (V3 signer)
Debuggable: false
Native libs: arm64-v8a, armeabi-v7a
ZIP entries: 1,551
```
