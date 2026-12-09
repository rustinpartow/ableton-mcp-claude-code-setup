# AbletonMCP reference

## Note format (`add_notes_to_clip`)

`notes` = list of objects, times/durations in **beats** (0.25 = a 16th at 4/4):

```json
{ "pitch": 64, "start_time": 0, "duration": 0.18, "velocity": 108 }
```

- pitch = MIDI note. C3=60 (middle), E2=40, E3=52, E4=64.
- A chord = several notes sharing the same `start_time`.
- Keep ~<=120 notes per call to be safe; long clips can be filled with multiple appends at
  increasing `start_time` offsets (append-only, so compute offsets yourself).

## GM drum map (drum-rack kits)

36 kick · 38 snare · 42 closed hat · 46 open hat · 49 crash · 51 ride · 41/43/45 toms ·
37 rim · 39 clap. Ghost snares = low velocity (~35–45). Funk hats = 8ths/16ths with accents.

## Browser URIs (`load_instrument_or_effect` / `load_drum_kit`)

- Core synths: `query:Synths#Analog`, `query:Synths#Operator`, `query:Synths#Wavetable`,
  `query:Synths#Electric`. (Analog default = usable bass/saw; Operator default = too quiet.)
- Drum kits: browse `get_browser_items_at_path("drums")` → kits are `query:Drums#FileId_XXXX`
  (e.g. Strutter Kit funk = FileId_5545). Load via `load_instrument_or_effect` with the kit URI.
- Presets: browse `sounds/<Category>` → `query:Sounds#<Category>:FileId_XXXX`. Good ones found:
  - Lo-fi snappy keys: **Shy LoFi Keys** `query:Sounds#Synth%20Keys:FileId_5001`
  - Male vocal-ish lead: **Solo Male Fast Attack** `query:Sounds#Voices:FileId_6808`
  - Categories: Synth Keys, Synth Lead, Voices, Bass, Pad, Guitar & Plucked, etc.
- Audio effects: `query:AudioFx#<Name>` — `Saturator`, `Chorus-Ensemble`, `Reverb`,
  `Channel%20EQ`, `Utility`. (`%20` for spaces.)

## Tool cheatsheet

- Read: `get_session_info`, `get_track_info(track)`, `get_browser_tree(category)`,
  `get_browser_items_at_path(path)` (paths: `instruments`, `drums`, `sounds`, `audio_effects`,
  and subfolders like `sounds/Voices`).
- Build: `create_midi_track(-1)`, `set_track_name`, `load_instrument_or_effect(track, uri)`,
  `load_drum_kit(track, rack_uri, kit_path)`, `create_clip(track, slot, length)`,
  `add_notes_to_clip(track, slot, notes)`, `set_clip_name`, `set_tempo(bpm)`.
- Play: `fire_clip(track, slot)`, `stop_clip(track, slot)`, `start_playback`, `stop_playback`.
- Unsupported in the recorded legacy build (versions unknown): `switch_to_arrangement_view`, `duplicate_to_arrangement`.

## Default test creds / context

Tempo, key choices, and "leave space for live players" preferences live in the user's memory
(`reference_ableton_mcp`, `feedback_ableton_jam_workflow`). Lo-fi jam pocket ≈ 96 BPM; funk ≈ 108.
