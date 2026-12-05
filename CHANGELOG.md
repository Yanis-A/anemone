# Changelog

Every version of Anemone, newest first. Each one is on the [releases page](https://github.com/Yanis-A/anemone/releases), with a summary in French.

To update, download the [latest zip](https://github.com/Yanis-A/anemone/releases/latest/download/Anemone-windows-x64.zip) and replace `Anemone.exe`. Your settings, pads and playlist are kept.

## [1.4.1] - 2026-12-04

### Added
- **Launch with Windows**: a switch in the devices panel, off by default. Anemone starts at sign-in, hidden in the notification area, so the cable is never a silent microphone. Turning it off in Task Manager's *Startup apps* turns the switch off too.
- **Standby while nobody listens**: when no app listens to the cable, the window is hidden, and no music, pad or *Hear my own voice* is playing, Anemone goes to standby after 10 seconds. Noise removal and effects stop, and it uses almost no CPU. It wakes at once when an app opens the microphone. The tray tooltip reads *Anemone · standby*.

## [1.4.0] - 2026-11-27

### Added
- **About**: click *anemone* at the top left for the version, the credits, the GitHub page and *Check for updates*.
- **Update check**: at launch, at most once a day, Anemone asks GitHub for the latest release, and sends nothing else. A violet dot by *anemone* means a newer one is out.

### Changed
- A quieter window: no panel subtitles, no signal path in the header, no preset description, one-line tooltips only where a control is not obvious. The README is the manual.
- French without *tu* or *vous*.

## [1.3.6] - 2026-11-20

### Changed
- **FX rack**: drag a slot to move it anywhere in the chain; the other slots slide aside to make room. Escape, or a drop outside the rack, puts everything back.
- In two rows, the slots read like text: 1 and 2 on top, 3 and 4 below, with a diagonal chevron from 2 to 3.

## [1.3.5] - 2026-11-20

### Added
- Chevrons show the order the voice goes through the four FX slots.
- Drag a slot onto another to swap them, with everything they hold.

### Changed
- A *Toggle* slot left on stays on at the next launch; *Hold* slots always start off.
- In *Layer*, a pad played again starts over instead of stacking over itself.

## [1.3.4] - 2026-11-20

### Added
- **Seek in the music player**: click or drag the track's bar; ← and → step 5 s. Seeks fade without a click.

## [1.3.3] - 2026-11-20

### Fixed
- A very quiet microphone is heard within seconds of launch, instead of being taken for noise by the noise removal.

### Changed
- The level advice sits beside *Speaking* in short, and no longer moves the meters.

## [1.3.2] - 2026-11-19

### Added
- **Level advice** in the Voice panel, only when the input is too low or clipping.
- The dropouts counter tells where they went (call, music, noise removal) and turns amber only when they become frequent.

### Fixed
- Long tooltips are no longer cut at the bottom.

## [1.3.1] - 2026-11-19

### Fixed
- *Input channel* has a row of its own, and the input list is full width again.
- Long device names end with an ellipsis instead of being squeezed.

## [1.3.0] - 2026-11-19

### Added
- **Your VST3 effects in the rack**, next to the built-in ones, with the same hotkeys and modes. Plugin folders can be imported from FL Studio; plugins are searched in a separate process. VST3 only; Waves plugins are skipped.
- A safe mode that starts with plugins unloaded after an abnormal exit.
- **Become Windows' microphone while Anemone runs**, for apps without a microphone setting; quitting gives your microphone back.
- An *Input channel* choice for stereo inputs (1, 2 or 1 + 2), and a device log.

### Fixed
- Unplugging the audio interface no longer freezes the window.

## [1.2.0] - 2026-11-14

### Changed
- A new logo drawn after a real sea anemone, in violet across the window, the app icon and the notification area.

## [1.1.0] - 2026-11-14

### Added
- New effects: *Space, Canyon*, *Autotune, Max* and *Lo-fi, Walkie* with its push-to-talk squelch.

### Changed
- Silence at the start and end of a pad's sound is trimmed, so it fires at once.
- A long pad stops when clicked again; a short one restarts.
- A new logo, plainer labels and a red ON AIR light.

## [1.0.0] - 2026-11-14

The first public version: DeepFilterNet noise removal and a broadcast-style voice chain (Clean, Broadcast, Radio, Radio+), a four-slot FX rack on hotkeys, a 16-pad soundboard, a music player that ducks under your voice, and an interface in English and French.

[1.4.1]: https://github.com/Yanis-A/anemone/releases/tag/v1.4.1
[1.4.0]: https://github.com/Yanis-A/anemone/releases/tag/v1.4.0
[1.3.6]: https://github.com/Yanis-A/anemone/releases/tag/v1.3.6
[1.3.5]: https://github.com/Yanis-A/anemone/releases/tag/v1.3.5
[1.3.4]: https://github.com/Yanis-A/anemone/releases/tag/v1.3.4
[1.3.3]: https://github.com/Yanis-A/anemone/releases/tag/v1.3.3
[1.3.2]: https://github.com/Yanis-A/anemone/releases/tag/v1.3.2
[1.3.1]: https://github.com/Yanis-A/anemone/releases/tag/v1.3.1
[1.3.0]: https://github.com/Yanis-A/anemone/releases/tag/v1.3.0
[1.2.0]: https://github.com/Yanis-A/anemone/releases/tag/v1.2.0
[1.1.0]: https://github.com/Yanis-A/anemone/releases/tag/v1.1.0
[1.0.0]: https://github.com/Yanis-A/anemone/releases/tag/v1.0.0
