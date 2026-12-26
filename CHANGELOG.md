# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.0] - 2026-12-25

### Added

- Added a "Right-Align Toast Text" option to align the music toast text to the right instead of the left (1.20.1 and
  1.21.1).

## [2.1.1] - 2026-11-02

### Changed

- Tweaked music fade out/in speed.

## [2.1.0] - 2026-11-02

### Added

- Added a "Music Fade Sounds" option.
    - Background music fades out while any of the listed sound events play, then fades back in.
    - By default it covers advancement toast sounds.

## [2.0.0] - 2026-10-25

### Added

- Added support for Minecraft 26.3 (Fabric/ NeoForge).
- 1.20.1 now has every 1.21.1 feature: the `/music_tweaks dump` command, the reworked music toast and its options,
  missing-artist logging, and playing music while paused.
- 26.x now has the optional server-side jukebox sync, the `does_not_trigger_combat_music` damage type tag, and the
  1.21.1 fixes for combat music overlap and music stopping after switching dimensions.

### Changed

- All versions are now built from a single codebase.
- Switched from Cloth Config and Kaleido to YACL. The config is now `config/music_tweaks.json` on every version, so 26.x
  settings need to be set again.
- The jukebox option is now split into "Mono Jukeboxes" and "Jukebox Music Fade Out" on every version.

### Fixed

- Fixed jukeboxes on 1.20.1 always resuming from the start of the song when synchronising.
- Fixed duplicate Music Frequency and music toast buttons with Vanilla Backport installed. Its Music Frequency option
  now takes over.
- Invalid combat music sound IDs in the config are now logged instead of crashing the game.

## [1.8.0] - 2026-09-16

### Fixed

- Fixed combat music overlapping with regular music when changing music volume.
- Fixed MC-103511.

## [1.7.2] - 2026-09-12

### Fixed

- Fixed vanilla bug causing music to stop playing after switching dimensions.

## [1.7.1] - 2026-08-26

### Added

- Added many more default music toast entries for various mods (@vercte):
    - Vanilla Backport
    - Create Aeronautics
    - Create Connected
    - No Man's Land
    - Quark
    - Supplementaries

## [1.7.0] - 2026-08-19

### Added

- Added `/music_tweaks dump` (and `/musictweaks dump`) client command to export all music IDs and missing artist tracks
  into JSON templates.
- Added a config option to log music IDs to the console whenever a song plays without an artist.
- Added a config option to display the music ID directly on toasts (also enabled automatically when `F3+H` is on).

## [1.6.1] - 2026-08-16

### Added

- Added a tag for damage sources that don't trigger combat music.

## [1.6.0] - 2026-08-15

### Added

- Added a config option to continue playing music in the pause menu.

## [1.5.2] - 2026-07-01

### Added

- Added a config option to silence music toasts.

## [1.5.1] - 2026-06-01

### Fixed

- Fixed NeoForge handshake for servers without the mod installed.

## [1.5.0] - 2026-05-21

### Fixed

- Add support for Etched audio sources.

## [1.4.3] - 2026-05-07

### Fixed

- Fixed issues with GeckoLib.

## [1.4.2] - 2026-05-04

### Fixed

- Fixed issues with Noteblocks.

## [1.4.1] - 2026-05-02

### Fixed

- Fixed further issues with Additional Additions.

## [1.4.0] - 2026-05-02

### Fixed

- Fixed incompatibility with Create: Sounds of Steam and Additional Additions.
- Small fixes to the pause menu music toast.

### [1.3.0] - 2026-04-22

### Added

- Added option to keep the music toast displayed in the options menu.

### Fixed

- Added optional server-side integration to fix permissions issues with Jukeboxes.

## [1.2.1] - 2026-04-17

### Fixed

- Fixed issues with Quark Ambience discs.

## [1.2.0] - 2026-04-17

### Added

- Added a fix for MC-10436 (Jukeboxes stop playing after relogging/reloading world).

## [1.1.1] - 2026-04-14

### Fixed

- Fixed crash with Caverns and Chasms discs.
- Fixed Polyppies from End's Phantasm not playing music.

## [1.1.0] - 2026-03-26

### Changed

- The music toast will now resize dynamically depending on the length of song titles.
- Added support for mods that use the 1.21.6+ localization format.

## [1.0.1] - 2026-03-26

### Fixed

- Fixed music frequency config option doing nothing.

## [1.0.0] - 2026-03-26

- Initial release.