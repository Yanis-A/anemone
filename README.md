<div align="center">

<img src="images/anemone-logo.png" alt="Anemone logo: a pink-violet sea anemone with floating tentacles" width="128" height="128">

# Anemone

**An audio control room for Discord and games: a clean, present voice, a rack of voice effects, sound pads and a music player.**

[![Download for Windows](https://img.shields.io/badge/download-Windows%20x64-8C7BFF?logo=windows&logoColor=white)](https://github.com/Yanis-A/anemone/releases/latest/download/Anemone-windows-x64.zip)
![Version](https://img.shields.io/github/v/release/Yanis-A/anemone?color=8C7BFF)
![Interface: English and French](https://img.shields.io/badge/interface-English%20%7C%20Fran%C3%A7ais-8C7BFF)

[What's new](CHANGELOG.md) · [Français : guide d'installation](guide-fr.md)

</div>

Anemone sits between your microphone and your voice chat. It cleans up your voice and gives it presence,
even with a modest microphone or an imperfect setup. It mixes in music and sound pads, adds voice
effects on hotkeys, and sends the result to Discord or an in-game voice chat as if it were a plain
microphone.

<p align="center">
  <img src="images/cockpit-default.png" alt="Anemone's window: Voice and FX rack on the left, the 4x4 soundboard in the middle, Music, Mix and Output on the right" width="100%">
</p>

## What it does

- **Voice**: DeepFilterNet noise removal, then a broadcast-style chain (leveling, EQ, compression, de-essing, limiting) with four characters: *Clean*, *Broadcast*, *Radio* and *Radio+*.
- **FX rack**: four slots of voice effects in series (drag a slot to move it in the chain, the others make room), on hotkeys, in Hold or Toggle mode: *Autotune* (hard, soft or max), *Space* (echo, reverb or canyon), *Lo-fi* (telephone, megaphone, or a push-to-talk walkie-talkie with its squelch) and *Demon*.
- **Soundboard**: 16 pads with their own sound, volume and hotkey, in *Layer* or *Cut* mode. Silence at the start and end of a sound is trimmed, so a pad fires at once.
- **Music**: a playlist that stays, which ducks under your voice.
- **Your own VST3 effects** in the rack's slots, next to the built-in ones, found in your plugin folders (FL Studio's folders can be imported). VST3 only; Waves plugins are skipped.
- **Windows' microphone, optionally**: while Anemone runs it can make the cable Windows' default microphone, so apps without a microphone setting (a browser tab, some games) hear your processed voice; quitting gives your microphone back.
- **Mix and output**: one limiter before the call; your headphones get their own level, with your own voice optional.
- A rearrangeable window with layout presets, global hotkeys, and a tray icon to keep it running. It can launch with Windows, and rests in standby while no app listens to the cable.
- Interface in **English and French**, following your Windows language.

<p align="center">
  <img src="images/fx-rack-panel.png" alt="The FX rack panel: Autotune in A minor, Space switched on, Lo-fi in Hold mode with its hotkey, and an empty slot" width="420">
</p>

## Download and install

1. You need **Windows 10 or 11, 64-bit**.
2. Install **VB-Cable**, free, from [vb-audio.com/Cable](https://vb-audio.com/Cable/). It is a separate product and is not bundled with Anemone. Restart if its installer asks you to.
3. **Download** [`Anemone-windows-x64.zip`](https://github.com/Yanis-A/anemone/releases/latest/download/Anemone-windows-x64.zip), unzip it anywhere and run `Anemone.exe`. There is no installer.

> **Windows protected your PC?** Anemone is not code-signed, so SmartScreen may warn you the first time. Click **More info**, then **Run anyway**.

## Set up Discord

1. **In Anemone**, open the devices panel (the sliders icon in the header) and check:
   - **Input**: your microphone (pick its channel if the input is stereo, e.g. "Analogue 1/2");
   - **Output**: your headphones or speakers;
   - **Call output**: `CABLE Input (VB-Audio Virtual Cable)`.
2. **In Discord**, open *User Settings*, then *Voice & Video*:
   - **Input device**: `CABLE Output (VB-Audio Virtual Cable)`;
   - **Output device**: your headphones, as usual;
   - **Input profile**: **Studio** (pure audio, no processing). Anemone already removes the noise and sets the level; Discord's own processing on top would degrade your voice, the music and the pads.
3. Click **Let's check** to hear yourself as others hear you.

In a game with its own voice chat, pick `CABLE Output` as the microphone, and turn the game's noise suppression off if it has one.

### Good to know

- **Mute**: the **ON AIR** button in Anemone's header (On/Off, with a global hotkey) cuts everything sent to the call.
- **Hear yourself**: turn on *Hear my own voice* in the Output panel.
- **Your PC's sound went silent after installing VB-Cable?** Windows sometimes makes the cable the default device. Press Win+R, type `mmsys.cpl`, and set your own speakers or headphones (*Playback*) and microphone (*Recording*) back as the default devices. Never set `CABLE Input` as the default output: everything your PC plays would go to the call.
- Closing the window keeps Anemone running in the notification area. Settings are kept in `%APPDATA%\Anemone\settings.json`.

## Reference

The window keeps its text short; this is the manual.

**Header**
- Click **anemone** for the version, the credits and *Check for updates*. At launch, at most once a day, Anemone asks GitHub for its latest release (one request, nothing about you or your PC is sent). A violet dot by the name means a newer version is out; *Download* opens its page.
- The **dropouts** counter counts audio that came too late since launch: *Call* (the sound missed the cable), *Music* (the player was not fed in time), *Denoiser* (a moment of voice went through without noise removal). A few per evening is normal; it turns amber at 3 or more in a minute. If it climbs: Windows' *High performance* power mode, the interface plugged straight into the PC, heavy apps closed, and as a last resort noise removal off.
- **Layouts**: *Default*, *Soundboard* and *Music*. Each keeps your changes (marked with a star); choosing it again resets them. Drag a panel by its handle; *–* hides a panel, and the layout menu shows it again.
- **ON AIR / OFF**: off, nothing goes to Discord or to your headphones.

**Signal path**: microphone → voice → FX rack → mix with music and pads → limiter → Discord and headphones. Noise removal and the FX only touch your voice.

**Voice**
- *Clean*: noise removed, level held, nothing added. *Broadcast*: a lighter radio sound, more movement. *Radio* (default): an FM host, boxy low mids and nasal edge out, air on top, very steady. *Radio+*: more compression, saturation and air, a soft clipper; the most tiring.
- **Noise removal** (on by default) takes out steady noise (fans, room) before the rest.
- Meters: *Mic* is the peak before processing, *Voice* the processed voice, *Comp* the gain reduction. The *Speaking* light is on when Anemone hears speech; the music ducks then.
- The level advice: Anemone lifts a quiet input, but the preamp's hiss rises with it, so raise the gain at the source. A clipped input cannot be repaired.

**FX rack**
- Click a slot to switch it; right-click for the effect, its variant, amount, hotkey and mode. *Toggle*: a press switches it, and a slot left on is on again at the next launch. *Hold*: on while the key or the mouse is held.
- *Autotune*: Hard (robotic), Soft (natural), Max; Chromatic or a key. *Space*: Echo, Reverb, Canyon. *Lo-fi*: Telephone, Megaphone, Walkie (its squelch on release in Hold, at the end of speech in Toggle). *Demon*: Demon (lower, darker), Possessed (an octave below added).
- VST3 slots show their CPU cost. A missing plugin keeps its settings until it is found again (search under Devices). After an abnormal exit, VST3 slots load nothing until you reload them from the message or the tray icon. The search opens each plugin in a separate process; Waves is skipped.

**Soundboard**
- Click a pad to play it, drop a file on it to replace its sound, right-click for its volume, hotkey, re-click behaviour (*Restart* or *Stop*) and *Clear*. mp3, wav or flac, 60 s at most.
- *Layer*: up to 16 sounds at once; a pad played again starts over. *Cut*: a pad cuts the others with a short fade.

**Music**
- Drop files on the top (*Play now*) or the list (*Add to playlist*), or *+ Add*. Double-click a track to play it. A missing file is skipped.
- *Continue* on: the next track follows; off, playback stops and the next one waits, like a jingle.
- Click or drag the bar to seek; ← and → jump 5 s. Double-click the volume for -12 dB.

**Mix and output**
- The presets set the three sliders (*Custom* otherwise). *Duck*: how far the music goes under your voice (the pads never duck). *Attack* and *Release*: how fast. *Limiter*: the reduction on the whole mix.
- *Discord* shows the peak sent to the call. *Headphones* goes up to 0 dB and never changes what Discord gets. *Hear my own voice* puts your processed voice in your headphones.

**Devices**
- *Input*, *Output*, *Call output* (VB-Cable's input, which Discord takes as its microphone). A stereo input offers channel 1, 2, or 1 + 2 (averaged).
- *Become Windows' microphone while Anemone runs*: for apps without a microphone setting; given back when Anemone quits.
- *Open the device log* shows what an interface really gave when one stays silent.
- *Launch with Windows*: Anemone starts at sign-in, hidden in the notification area. Turning it off in Task Manager's *Startup apps* turns the switch off too.
- **Standby**: when no app listens to the cable, the window is hidden, and no music, pad or *Hear my own voice* is playing, Anemone stops its processing after 10 s and uses almost no CPU; the tray tooltip reads *Anemone · standby*. It wakes at once when an app opens the microphone.
- Without VB-Cable, nothing goes to Discord, but your headphones still work.

**Hotkeys**: Ctrl or Alt with a letter, a digit or the numpad, or F1 to F24. Ctrl+Alt alone is AltGr, so add Shift. Right-click a command (ON AIR, Stop all, play, next) to give it a global hotkey. Escape cancels while a hotkey is being typed.

## Credits

Anemone is free to use. Made by **Yanis “Yvvid” Arenes**.

| Project | Use | Licence |
| --- | --- | --- |
| [JUCE](https://juce.com) | Application framework | JUCE licence |
| [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) by Hendrik Schröter | Voice noise removal | MIT or Apache-2.0 |
| [VB-Cable](https://vb-audio.com/Cable/) by VB-Audio | Virtual audio cable to the call app | External, installed separately |

The full third-party notices are in [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt), also inside the download.
