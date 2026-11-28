# Changelog

## 1.2.0 (2026-11-28)
- New per-voice parameters: Metal (808-style inharmonic cluster for
  cymbals/hats), Noise Decay (separate noise envelope — snare wires
  ring past the shell tone), Rnd Pitch (per-hit random detune)
- Reworked acoustic kits (Acoustic Rock, Jazz Brush, Funk 70s, Pop
  Session, Country Road, Garage Rock, Metal Forge) using the new
  parameters
- 8 new acoustic/stage presets: Arena Rock Live, Vintage 70s Rock,
  Hard Rock Stage, Grunge Room, Blues Club, Motown Soul, Bossa
  Lounge, Stoner Desert (37 factory presets total)
- Old .lpdk kits load safely: missing parameters reset to defaults
- Linux build (VST3 + Standalone) via LinuxMakefile exporter

## 1.1.0 (2026-10-09)
- Renamed to StraticDrum; neon Stratic-style UI with custom look-and-feel
- 16 voices (added Shaker, Conga, Woodblock, Sub Kick)
- 29 factory presets including acoustic kits
- Master FX chain: chorus, delay, reverb, limiter + soft clip
- Per-voice click transient for acoustic feel

## 1.0.0 (2026-09-11)
Initial release.
- 12 hybrid synth+sample voices
- Per-voice oscillator / filter / envelope / LFO / FX
- Choke groups, pan, MIDI-learn
- Kit save/load (.lpdk), 4 factory presets
- VST3 + Standalone on Windows x64