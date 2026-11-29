# Changelog

## 1.3.1 (2026-11-29)
- Kit recipes rewritten for real per-kit character: filter envelope
  (bright beater/snap vs muffled thud), snare shell resonance, attack
  times, kick waveform, per-kit cymbal pitch (dark 180-200 Hz vintage
  vs bright 340-360 Hz modern) with matching HP cutoffs
- Vintage 70s: damped dark kit; Hard Rock: clicky kick + ping snare;
  Stoner: wooden tri-wave kick, trashy dark cymbals; Metal: clicky
  short kick, ringing snare; Jazz: brush-style noise snare

## 1.3.0 (2026-11-28)
- New per-voice parameters: Noise Color (white -> dark noise, one-pole
  LP) and Membrane (inharmonic drumhead overtones 1.59/2.14/2.65 for
  realistic tom/snare body)
- Snares differentiated across kits: shell resonance via OSC2, dark/bright
  noise, wire decay; toms retuned per kit with Membrane amount
- 8 new horror presets: Horror Tension, Haunted Attic, Slasher Chase,
  Witch Ritual, Abandoned Factory, Ghost Creaks, Jump Scare,
  Dementia Parade (45 factory presets total)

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