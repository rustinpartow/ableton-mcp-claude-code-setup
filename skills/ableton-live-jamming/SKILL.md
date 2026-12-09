---
name: ableton-live-jamming
description: Compose, arrange, and build live-jammable loop sets in Ableton Live via the AbletonMCP server. Use when the user asks to make a song, beat, groove, loop, or live jam rig in Ableton, add/edit MIDI clips, load instruments/drum kits, or wire up scene-based "trigger" switching. Covers the MCP's hard limits and the workflow that avoids them.
---

# Ableton Live Jamming (via AbletonMCP)

Drives Ableton Live through the `mcp__AbletonMCP__*` tools. Read this FIRST — the installed
server and loaded Remote Script may have different capabilities. Before editing, inspect the client tool list and call `get_remote_script_info` when available; check its version and capabilities. See the repository README for installation paths, source links, and an isolated test procedure. Unknown or mismatched versions require conservative handling.

## Legacy observations (recorded by 2026-06-14; versions unknown)

These observations describe one installation, not every current build. At pinned upstream revision `b13266a772236970ee9b8b7610cbaae58e11863f`, Remote Script 1.9.0 and the server expose `get_clip_notes`, `clear_notes_from_clip`, and `delete_clip`. Use them only when the server exposes the tool and the loaded script advertises the corresponding capability. Clear followed by add replaces MIDI notes; verify the result in an isolated test project. The pinned script denies clear and delete by default under its safety policy. `add_notes_to_clip` still appends.

- **SAVE OFTEN — tell the user to hit ⌘S.** Under heavy ops (big browser queries, rapid calls)
  the socket drops with `Connection reset by peer` and **Live snaps back to the last saved state
  on disk**, destroying unsaved tracks/clips. This dropped a whole track twice in one session.
- **`add_notes_to_clip` is APPEND-only.** It never replaces. In the legacy build, a new clip in another slot was the fallback for a rewrite. Plan note data before writing.
- **Legacy build: no delete / no mixer control.** There was no delete-clip, delete-track, set-volume, set-mute,
  set-loop, or create-scene tool. If unavailable in the installed versions, use Live for those actions.
- **The observed session had 8 scene slots** (`clip_index` 0–7). Creating a clip at slot 8+ errors
  `Clip index out of range`. Do not assume that limit applies to other sessions.
- **Arrangement view is unavailable** in this build: `switch_to_arrangement_view` and
  `duplicate_to_arrangement` both return `Unknown command`. For a non-looping / through-composed
  song, write ONE long Session clip per track (e.g. 96 beats) instead of timeline arranging.
- **Loading an instrument REPLACES** the track's instrument device (clean). Loading an audio
  effect APPENDS to the chain (order = load order), so load effects in signal-flow order.

## Core workflow

1. `get_session_info` then `get_track_info` on a couple tracks — see tempo, track count, and
   what already has clips. **Build on fresh tracks** (`create_midi_track`, index -1) to avoid
   clobbering existing work. New track lands at the next index; its log name is 1-based
   (`"21-MIDI"` = index 20).
2. Name tracks/clips (`set_track_name`, `set_clip_name`) — names are the only labels you get
   (if scenes cannot be renamed, name clips like `"1 - Em clave"`).
3. Load sounds (see `reference.md` for URI forms and good presets).
4. `create_clip` (length in beats) → `add_notes_to_clip` → optionally `set_clip_name`.
   Clips on different tracks/slots are independent → batch their calls in parallel.
5. Audition: `fire_clip(track, slot)`. Firing a clip stops whatever else played on that track.

## Scene-based live "triggers" (what the user usually wants for a studio jam)

- A **scene = a row** (same `clip_index` across tracks). The far-right **Scene Launch ▶** column
  fires the whole row at once → all instruments switch together, quantized to the bar.
- To make N triggers for a 2-instrument rig: put a clip for each instrument in slots 0..N-1.
  Trigger 1 = row 0, etc. Keep all tracks' clips for one trigger in the SAME slot.
- **Watch for leftover clips:** a scene launch fires EVERY clip in that row across ALL tracks.
  Old-song clips sitting in the same row will fire too. For a clean rig, build the jam on its
  own fresh tracks and tell the user to delete all other tracks in Live.

## Musical moves that landed well

- **"Locked" groove**: synth chord stabs and bass play the _exact same rhythm_ (same start_times).
  Reads as one tight rhythmic voice, leaves space for live guitar/drums. Big hit with the user.
- **E minor / E Dorian** = guitar-friendly home base; keeps live guitar in one position across
  all variations. Funk = "stay on the one" + ghost notes + octave pops + 16th syncopation.
  Math-rock flavor = 3+3+2 accent groupings. Lo-fi = snappy short stabs (dur ~0.16–0.18) + space.
- **Make variations actually differ**: change the chord movement AND the rhythm between scenes,
  not just one. (e.g. 1: locked Em clave, 2: driving Em→C, 3: spacious Em→G, 4: Em→C→G→D drift.)
- **Audibility**: default Operator = near-silent sine; pick a named preset instead. Add a
  **Saturator** for presence if the installed tools cannot raise the fader. Sustained bass on Analog
  decays fast and hides under big chords — add a short punchy root pulse on the beats to make it cut.
- **No real lyrics**: synth "vocal" patches sing vowels, they do NOT pronounce words. For
  intelligible lyrics the user needs a real vocal-synth tool, a recorded take, or Live's Vocoder.

See `reference.md` for note format, drum map, and browser URI cheatsheet.
