# Copy-paste recipes (so you don't recompute MIDI)

All in **E minor / E Dorian**, 8-beat (2-bar) loops unless noted. Copy a block into
`add_notes_to_clip` and tweak pitches/velocities. Beats: 0.25 = 16th note.

## Funk drum groove (kit on drum track; GM map)

```json
[
  { "pitch": 36, "start_time": 0, "duration": 0.5, "velocity": 118 },
  { "pitch": 36, "start_time": 0.75, "duration": 0.4, "velocity": 90 },
  { "pitch": 36, "start_time": 2.5, "duration": 0.5, "velocity": 108 },
  { "pitch": 36, "start_time": 4, "duration": 0.5, "velocity": 116 },
  { "pitch": 36, "start_time": 6.5, "duration": 0.5, "velocity": 108 },
  { "pitch": 38, "start_time": 1, "duration": 0.25, "velocity": 112 },
  { "pitch": 38, "start_time": 3, "duration": 0.25, "velocity": 112 },
  { "pitch": 38, "start_time": 5, "duration": 0.25, "velocity": 112 },
  { "pitch": 38, "start_time": 7, "duration": 0.25, "velocity": 112 },
  { "pitch": 38, "start_time": 2.25, "duration": 0.2, "velocity": 40 },
  { "pitch": 38, "start_time": 6.25, "duration": 0.2, "velocity": 40 },
  { "pitch": 42, "start_time": 0, "duration": 0.25, "velocity": 92 },
  { "pitch": 42, "start_time": 1, "duration": 0.25, "velocity": 70 },
  { "pitch": 42, "start_time": 1.5, "duration": 0.25, "velocity": 95 },
  { "pitch": 42, "start_time": 2.5, "duration": 0.25, "velocity": 70 },
  { "pitch": 42, "start_time": 3, "duration": 0.25, "velocity": 92 },
  { "pitch": 42, "start_time": 4, "duration": 0.25, "velocity": 92 },
  { "pitch": 42, "start_time": 5, "duration": 0.25, "velocity": 70 },
  { "pitch": 42, "start_time": 5.5, "duration": 0.25, "velocity": 95 },
  { "pitch": 42, "start_time": 6.5, "duration": 0.25, "velocity": 70 },
  { "pitch": 42, "start_time": 7, "duration": 0.25, "velocity": 92 }
]
```

Tom fill (swap onto beats 6–8): `45@6, 45@6.5, 43@7, 41@7.25, 38@7.5, 38@7.75` (dur 0.2, vel 100→120).
Half-time break: kick 0 & 4, snare 2 & 6, hats on quarters, crash 49@0.

## Funk bass "on the one" (E)

```json
[
  { "pitch": 40, "start_time": 0, "duration": 0.25, "velocity": 114 },
  { "pitch": 40, "start_time": 0.75, "duration": 0.25, "velocity": 82 },
  { "pitch": 47, "start_time": 1.5, "duration": 0.25, "velocity": 96 },
  { "pitch": 40, "start_time": 2, "duration": 0.25, "velocity": 104 },
  { "pitch": 52, "start_time": 2.5, "duration": 0.25, "velocity": 100 },
  { "pitch": 50, "start_time": 3, "duration": 0.25, "velocity": 86 },
  { "pitch": 47, "start_time": 3.5, "duration": 0.25, "velocity": 92 },
  { "pitch": 40, "start_time": 4, "duration": 0.25, "velocity": 112 },
  { "pitch": 40, "start_time": 4.75, "duration": 0.25, "velocity": 82 },
  { "pitch": 47, "start_time": 5.5, "duration": 0.25, "velocity": 96 },
  { "pitch": 40, "start_time": 6, "duration": 0.25, "velocity": 104 },
  { "pitch": 52, "start_time": 6.5, "duration": 0.25, "velocity": 100 },
  { "pitch": 50, "start_time": 7, "duration": 0.25, "velocity": 88 },
  { "pitch": 43, "start_time": 7.5, "duration": 0.25, "velocity": 92 }
]
```

Transpose for other roots: add (targetRoot − 40) to every pitch (A=+5, C=−4, G=+3, D=−2).

## Lo-fi LOCKED groove — the crowd-pleaser (synth + bass SAME rhythm)

Hits at `[0,1.5,2,3,4,5.5,6,7]`. Synth = Em triad, bass = E root+octave.
Synth:

```json
[
  { "pitch": 64, "start_time": 0, "duration": 0.18, "velocity": 108 },
  { "pitch": 67, "start_time": 0, "duration": 0.18, "velocity": 108 },
  { "pitch": 71, "start_time": 0, "duration": 0.18, "velocity": 108 },
  { "pitch": 64, "start_time": 1.5, "duration": 0.18, "velocity": 88 },
  { "pitch": 67, "start_time": 1.5, "duration": 0.18, "velocity": 88 },
  { "pitch": 71, "start_time": 1.5, "duration": 0.18, "velocity": 88 },
  { "pitch": 64, "start_time": 2, "duration": 0.18, "velocity": 84 },
  { "pitch": 67, "start_time": 2, "duration": 0.18, "velocity": 84 },
  { "pitch": 71, "start_time": 2, "duration": 0.18, "velocity": 84 },
  { "pitch": 64, "start_time": 3, "duration": 0.18, "velocity": 95 },
  { "pitch": 67, "start_time": 3, "duration": 0.18, "velocity": 95 },
  { "pitch": 71, "start_time": 3, "duration": 0.18, "velocity": 95 },
  { "pitch": 64, "start_time": 4, "duration": 0.18, "velocity": 108 },
  { "pitch": 67, "start_time": 4, "duration": 0.18, "velocity": 108 },
  { "pitch": 71, "start_time": 4, "duration": 0.18, "velocity": 108 },
  { "pitch": 64, "start_time": 5.5, "duration": 0.18, "velocity": 88 },
  { "pitch": 67, "start_time": 5.5, "duration": 0.18, "velocity": 88 },
  { "pitch": 71, "start_time": 5.5, "duration": 0.18, "velocity": 88 },
  { "pitch": 64, "start_time": 6, "duration": 0.18, "velocity": 84 },
  { "pitch": 67, "start_time": 6, "duration": 0.18, "velocity": 84 },
  { "pitch": 71, "start_time": 6, "duration": 0.18, "velocity": 84 },
  { "pitch": 64, "start_time": 7, "duration": 0.18, "velocity": 95 },
  { "pitch": 67, "start_time": 7, "duration": 0.18, "velocity": 95 },
  { "pitch": 71, "start_time": 7, "duration": 0.18, "velocity": 95 }
]
```

Bass:

```json
[
  { "pitch": 40, "start_time": 0, "duration": 0.3, "velocity": 114 },
  { "pitch": 40, "start_time": 1.5, "duration": 0.3, "velocity": 92 },
  { "pitch": 52, "start_time": 2, "duration": 0.3, "velocity": 90 },
  { "pitch": 40, "start_time": 3, "duration": 0.3, "velocity": 100 },
  { "pitch": 40, "start_time": 4, "duration": 0.3, "velocity": 114 },
  { "pitch": 40, "start_time": 5.5, "duration": 0.3, "velocity": 92 },
  { "pitch": 52, "start_time": 6, "duration": 0.3, "velocity": 90 },
  { "pitch": 40, "start_time": 7, "duration": 0.3, "velocity": 100 }
]
```

## Chord voicings (top-register triads for snappy stabs)

Em=`64,67,71` · C=`60,64,67` · G=`62,67,71` · D=`62,66,69` · Am=`57,60,64` ·
Fmaj=`53,57,60` · Cmaj7=`64,67,72`. For a 4-chord loop, give each chord 2 or 4 beats.

## Spacious sustained variation (dreamy)

Long chord (dur ~1.8) on each downbeat + a shimmer ping an octave up on the "and" of beat 2,

- a SHORT punchy bass root pulse on the beats so bass still cuts (sustained bass alone gets buried).

## Scene-trigger rig recipe (the live-jam ask)

1. `create_midi_track(-1)` × N instruments (fresh tracks = clean scene grid). Name them.
2. Load sounds (see reference.md URIs).
3. For each trigger k (0..7): `create_clip(track, k, len)` + `add_notes_to_clip` on EVERY track,
   keeping all of trigger k's clips in the SAME slot k. Name clips `"k+1 - <vibe>"`.
4. `fire_clip` a whole column to audition. User hits the far-right **Scene ▶** to switch all at once.
5. Remind: ⌘S to save; delete unused tracks in Live for a clean grid if deletion is not advertised by the installed server and script.
   Make variations differ in BOTH chords and rhythm, all in one key so live guitar stays put.
