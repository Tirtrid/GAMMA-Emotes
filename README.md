# GAMMA Emotes

**Fortnite-style emotes for S.T.A.L.K.E.R. GAMMA with RayLink co-op.**

An add-on for the original player character, using native X-Ray animations rather than a spawned substitute. No executable patches, DLL injection or separate launcher are required.

## Features
- 157 emotes, an illustrated 20-page wheel, music and selected animated props.
- 209 supported stock armor visuals using five shared animation families. The player's existing armor geometry is read locally at runtime.
- 27 authored movement animations and 130 other dances that retain the full-body animation during movement.
- Automatic third-person chase camera and return to the previous view on cancellation.
- Co-op visual, audio and prop synchronization; all players must use the same release.
- Compact on-demand animation reconstruction with a bounded local cache.

## Installation
1. Download the .7z package from [Releases](../../releases/latest).
2. In Mod Organizer 2, select **Install mod from archive**, and choose the downloaded file.
3. Enable **GAMMA Emotes 1.0.0** and disable any older RayLink Native Emotes version.
4. In RayLink, run **Build Stand** and launch your session. Repeat on every player's machine.

Use matching GAMMA and RayLink versions and the same mod list. This build targets the GAMMA/RayLink asset set used for development; edited or different armor files may be rejected rather than animated with an incompatible skeleton.

## Controls
- **Num 8**: open the wheel; mouse wheel: change pages; mouse click: select an emote.
- **Space / Jump**: stop the emote and music.
- **W/A/S/D**: move during ordinary dances; authored traversal emotes are intended for forward movement.
- Holster your weapon and detector first.

## Status
The preceding 0.7.4 build was played in co-op. Release 1.0.0 incorporates the later 0.7.5 improvements and has passed offline asset and Lua-controller tests. The new props, movement and camera behavior need further live testing. Group choreography, party mode and gamepad support are not implemented. Report reproducible issues with the emote name, armor and game version.

## Credits and notices
- [VI Emotes](https://github.com/skicarver522/VI-Emotes) by skicarver522 and contributors: the original emote catalog and asset/conversion base. The upstream MIT notice is included in LICENSES/.
- [Emote Wheel and HUD](https://www.nexusmods.com/reddeadredemption2/mods/11628) is credited by VI Emotes as its original catalog and assets/conversion base.
- [GAMMA](https://github.com/Grokitach/Stalker_GAMMA) and [RayLink](https://github.com/stormie-labs/RayLink-Launcher): the target modpack and co-op integration.

This is an unofficial fan adaptation. All game names, music, and third-party assets remain the property of their respective rights holders. The upstream software license does not imply a separate license for third-party media. No stock armor meshes, executables, save files, credentials, or game installation are distributed by this release. The mod assembles temporary copies of supported existing armor models on the player's own machine.

---

## Установка на русском
Скачай архив из Releases, установи через MO2, включи мод, выключи старые RayLink Native Emotes и нажми **Build Stand** в RayLink. У всех участников должна стоять одинаковая версия. Num 8 открывает колесо, колесико листает страницы, мышь выбирает, пробел отменяет эмоцию.