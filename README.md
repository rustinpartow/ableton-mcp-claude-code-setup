# Driving Ableton Live from Claude Code via AbletonMCP

A handoff guide for setting up [`ahujasid/ableton-mcp`](https://github.com/ahujasid/ableton-mcp) as a Model Context Protocol (MCP) server inside [Claude Code](https://claude.com/claude-code), so you can build/edit/jam on MIDI in Ableton Live by talking to Claude.

Legacy setup recorded by 2026-06-14: macOS 15, Apple Silicon, Ableton Live 12.1.5 Trial. Its Remote Script and server revisions were not recorded. Current upstream source checked at [b13266a (2026-11-28)](https://github.com/ahujasid/ableton-mcp/tree/b13266a772236970ee9b8b7610cbaae58e11863f); this is source evidence, not a Live installation test.

---

## What you get

Once this is working, Claude Code can:

- Set tempo / time signature
- Create MIDI tracks and load any instrument/sound from Live's browser
- Create clips, write MIDI notes (pitch / start / duration / velocity), name them
- Fire clips, fire scenes, start/stop playback
- Inspect the browser to find specific preset URIs

Limits observed in the legacy installation (versions unknown; discover your own capabilities below):

- Set a clip's visual time signature (only `length` in beats)
- Delete notes from a clip or clear a clip (the observed `add_notes_to_clip` only appended)
- Add audio effects programmatically with rich configuration
- Save the Live project for you (`Cmd+S` is on you — see below)

---

## Prerequisites

- macOS with Ableton Live 10+ installed (this guide assumes Live 12)
- Claude Code installed (`claude` on your PATH)
- Homebrew

```bash
brew install uv
```

`uvx` is what Claude Code will use to spawn the MCP server on demand.

---

## Step 1 — Identify and install the Live Remote Script

Before changing an existing installation, locate the active User Library in Live under Preferences → Library → Location of User Library. Check both `<User Library>/Remote Scripts/AbletonMCP/__init__.py` and the app-bundle path below. If both exist, the file on disk alone does not establish which copy Live loaded: select the Control Surface and use `get_remote_script_info` as described below. For a versioned script, inspect `SCRIPT_VERSION`; compare the file with a pinned upstream copy using `shasum -a 256` or `cmp`. An unknown or modified file is not proof of a particular version. Keep a backup before replacing either copy.

At [upstream revision b13266a](https://github.com/ahujasid/ableton-mcp/blob/b13266a772236970ee9b8b7610cbaae58e11863f/README.md#installing-the-ableton-remote-script), Live 10.1.13+ supports third-party scripts in the User Library. The default macOS location is `~/Music/Ableton/User Library/Remote Scripts/AbletonMCP/`; a relocated library uses its own `Remote Scripts` folder. The installer discovers the library and backs up a differing script. Preview the targets before installing:

```bash
uvx --from 'ableton-mcp==1.5.0' ableton-mcp-install-script --list-targets
uvx --from 'ableton-mcp==1.5.0' ableton-mcp-install-script
# If auto-detection misses your library:
uvx --from 'ableton-mcp==1.5.0' ableton-mcp-install-script --target "/path/to/User Library/Remote Scripts"
```

These commands pin package 1.5.0, whose bundled script matches the pinned source revision. Install the matching script after upgrading the server and verify the loaded versions. The old `~/Library/Preferences/Ableton/Live <version>/User Remote Scripts` directory is distinct from the User Library location; upstream describes it as a legacy instant-mapping location.

### Legacy app-bundle installation (recorded by 2026-06-14)

The earlier Live 12.1.5 setup used `/Applications/Ableton Live <Version>.app/Contents/App-Resources/MIDI Remote Scripts/AbletonMCP/__init__.py`. Terminal writes to the bundle were blocked on that machine, so the operator staged the script and used Finder/AppleScript to copy it. This is historical evidence for that installation, not a requirement to modify the app bundle today. The [original Finder procedure](https://github.com/rustinpartow/ableton-mcp-claude-code-setup/blob/a0bbf515f4dd7760e862bcb01922df45abd2d416/README.md) remains in repository history. The script revision and file hash were not recorded; do not assume it matches the current server. Avoid leaving competing copies when migrating, and retain a backup of the old file.

### Activate it in Live

1. **Fully quit Live** (Cmd+Q — not just close the window). Live scans Remote Scripts only at startup.
2. Launch Live, open Preferences → **Link, Tempo & MIDI**.
3. Find any unused row in the MIDI section, set **Control Surface = AbletonMCP**, leave **Input / Output = None**.

If `AbletonMCP` doesn't appear in the dropdown, check `~/Library/Preferences/Ableton/Live <Version>/Log.txt` for Python errors. Check the actual User Library path, any competing app-bundle copy, and the Live version being launched.

---

## Step 2 — Register the MCP server with Claude Code

```bash
claude mcp add AbletonMCP -s user -- uvx 'ableton-mcp==1.5.0'
```

Verify:

```bash
claude mcp list | grep AbletonMCP
# → AbletonMCP: uvx ableton-mcp==1.5.0 - ✓ Connected
```

If it shows "Failed to connect," confirm `uvx` is on your PATH and that Live is running with `AbletonMCP` selected as a Control Surface.

---

## Step 3 — Permissions inside Claude Code

This bit will silently bite you if you don't know about it.

If your `~/.claude/settings.json` has:

```json
{ "permissions": { "defaultMode": "dontAsk" } }
```

…then every `mcp__AbletonMCP__*` tool call will be auto-denied without prompting, and Claude can't even edit `settings.json` to fix it. You have to allowlist the tools yourself.

In a Claude Code session, type `/permissions`, then add the rule:

```
mcp__AbletonMCP__*
```

Save. Done. You only need to do this once.

(If you're not in `dontAsk` mode, Claude Code will just prompt you the first time it tries to use each tool. Either way works.)

---

## Step 4 — Restart Claude Code

MCP tools are only loaded at session start. After you've registered the server and granted permissions, `/exit` and relaunch `claude`. Then try:

> _"What tracks are in my Live session right now?"_

Then call `get_remote_script_info` and inspect the loaded `script_version`, expected version, and `capabilities`; also inspect the MCP client's advertised tools. A tool must be exposed by the server and supported by the loaded script. Older scripts may lack the handshake; treat their capabilities as unknown, not as current. On a saved, isolated test set, create a MIDI clip, read it back with `get_clip_notes`, clear and read it again if advertised, then delete the test clip if advertised. The pinned script denies delete-category actions, including clear and delete, by default; respect the configured safety policy and do not change it just to run a test. Check errors and the resulting Live state before using these actions on real work. See the [pinned server](https://github.com/ahujasid/ableton-mcp/blob/b13266a772236970ee9b8b7610cbaae58e11863f/MCP_Server/server.py) and [script](https://github.com/ahujasid/ableton-mcp/blob/b13266a772236970ee9b8b7610cbaae58e11863f/AbletonMCP_Remote_Script/__init__.py) for the source-checked tool and command names.

---

## Usage tips that will save you grief

### 1. **Save the Live project immediately**, then save again after every meaningful build

The MCP server occasionally drops its socket (`Connection reset by peer`) under heavy operations like big browser queries. When that happens, **Live often snaps back to the last saved state on disk**. If your project was unsaved when the drop happened, _everything you built is gone_ — tracks, clips, notes, instrument loads.

`Cmd+S` in Live the moment you have anything you want to keep. Save again before each big addition. Treat it like committing to git.

### 2. Build in passes, not in one big plan

Add the bass, fire it, _listen_, then add the pad, then the texture, then the lead. The fast feedback loop is the whole point — write 4 notes, hear them, adjust. Don't spend a turn pre-designing 8 tracks of dense MIDI.

### 3. Use scenes for "switch sections"

Live's Session view scenes (clip rows) map perfectly to song sections. Build the main loop in clip-slot 0 of every track. For a breakdown / drop / lift, write _alternate_ clips into slot 1 on only the tracks you want playing during that section — any track with no clip in that row will **stop** when you fire the scene. You get arrangement variation without writing one giant 4-minute clip.

To fire a whole scene: hit the small triangle at the right end of the scene name in Session view, or the scene Launch column in the master track.

### 4. `add_notes_to_clip` appends, doesn't replace

`add_notes_to_clip` appends. At the pinned upstream revision, server and Remote Script 1.9.0 expose `get_clip_notes`, `clear_notes_from_clip`, and `delete_clip`. Clearing then adding can replace MIDI notes; confirm both sides advertise the commands and test on an isolated set first. In the legacy installation, clearing was unavailable, so writing to a new empty slot was the fallback.

### 5. The browser API returns massive JSON

`get_browser_items_at_path` for `sounds/Bass`, `sounds/Pad`, or `sounds/Synth Lead` is 50–60KB+ per category and exceeds Claude's per-tool-result token cap. Claude Code auto-saves the result to a file under the session's `tool-results/` directory and tells you the path. The schema is `{"result": "<stringified JSON>"}` — process it with `jq -r '.result' <file> | python3 ...` filtering by keyword (e.g. `'distort'`, `'punk'`, `'wave'`, `'glide'`). Don't try to `Read` it line-by-line; the indentation is meaningless to that approach.

### 6. Pick presets by vibe in their name

Ableton's stock library has surprisingly evocative preset names. Search them by keyword:

| Vibe                   | Try keywords                                            |
| ---------------------- | ------------------------------------------------------- |
| Punk / noise rock bass | `punk`, `distortion`, `dirt`, `grunge`, `fuzz`, `drive` |
| Shoegaze pad           | `vhs`, `dream`, `shimmer`, `vapor`, `chorus`, `glass`   |
| Post-rock strings      | `slow`, `roll`, `cello`, `feedback bow`, `mellotron`    |
| STRFKR-y synth         | `square glide`, `vintage phat`, `sparkle`, `glide`      |
| Noise drone            | `drone`, `inclement`, `noise pad`, `dark`               |

Confirmed-good preset URIs we've used:

- `query:Sounds#Bass:FileId_6771` — Machine Punk Bass
- `query:Sounds#Bass:FileId_5406` — Basic Sub Sine
- `query:Sounds#Bass:FileId_6639` — Saw Bass
- `query:Sounds#Pad:FileId_5179` — Inclement Drone Pad
- `query:Sounds#Pad:FileId_5216` — VHS Dreams
- `query:Sounds#Pad:FileId_6903` — Vintage Sampler Noise Pad
- `query:Sounds#Strings:FileId_7279` — Slow Roll Strings
- `query:Sounds#Piano%20&%20Keys:FileId_5117` — Music Box
- `query:Sounds#Piano%20&%20Keys:FileId_7242` — Vibes Soft
- `query:Sounds#Piano%20&%20Keys:FileId_7231` — E-Piano MKI Dirty
- `query:Sounds#Piano%20&%20Keys:FileId_6563` — Clav Electric
- `query:Sounds#Synth%20Lead:FileId_6933` — Square Glide Lead (STRFKR-y)
- `query:Sounds#Synth%20Lead:FileId_6934` — Sweep Rhythmic Lead (arp-y)
- `query:Sounds#Synth%20Lead:FileId_4912` — Sparkle Lead

(URLs use percent-encoded spaces: `Piano%20&%20Keys`, `Synth%20Lead`.)

### 7. No time-signature setter — fake it with `length`

`create_clip` takes `length` in beats. There's no exposed call to change the clip's _displayed_ time signature. If you want an "8/4 feel," create a clip with `length=8` and let the rhythmic phrasing carry the meter; Live's display will still say 4/4 unless you change it manually.

### 8. Leave space if there's a human player

This goes for any jam scaffold but especially relevant here: drummers will fill in everything you don't. Sparse pad, sparse chimes, sparse leads — let the loop _be_ scaffolding. Post-rock progressions (I-V-vi-IV at 80 BPM, sustained pad + sub bass + a few chime notes per bar) are the easiest to play over.

---

## Troubleshooting checklist

| Symptom                                                                  | Most likely cause                                                         | Fix                                                                  |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `AbletonMCP` not in Control Surface dropdown | Wrong User Library location or script failed to load | Check the actual User Library path, restart Live, and inspect its log |
| Script in the right place but still no dropdown entry                    | Live wasn't fully quit before being relaunched                            | `Cmd+Q` Live, relaunch                                               |
| `claude mcp list` shows `Failed to connect` for AbletonMCP               | `uvx` not on PATH, OR Live isn't running with the Control Surface enabled | `brew install uv` + check Live preferences                           |
| Every MCP call silently fails with "permission denied in don't ask mode" | `defaultMode: "dontAsk"` in settings.json                                 | `/permissions` → add `mcp__AbletonMCP__*`                            |
| MCP tools don't show up in a session                                     | Server connected after session start                                      | `/exit` and relaunch Claude Code                                     |
| Session keeps reverting to a blank project                               | Connection drop + project was unsaved                                     | Save in Live (`Cmd+S`) — save before AND after every meaningful step |
| `Operation not permitted` writing into the app bundle | macOS app-bundle protection | Use the supported User Library installer above |
| `get_browser_items_at_path` "exceeds maximum allowed tokens"             | Big category folder                                                       | Output was auto-saved to a file — process with `jq` + python filter  |
| Notes you wrote "got added on top of" the old ones                       | `add_notes_to_clip` appends                                               | Write the new version into the next clip slot and fire that          |

---

## Quick reference: starting a fresh jam

```text
You: set the tempo to 100, make me a punk bass loop in E with math-rock chromatic accents, 8 beats long
You: now add a drone pad in E with a tritone swell — Inclement Drone Pad
You: add a shoegaze chord wash on top, VHS Dreams, Em → G shift
You: now make me a Scene 2 breakdown — same bass but stripped down, kill everything else
```

Save (`Cmd+S` in Live) after each one. Fire scenes from Session view to switch sections.

---

## Credits

- Original MCP server: [ahujasid/ableton-mcp](https://github.com/ahujasid/ableton-mcp)
- Claude Code: [claude.com/claude-code](https://claude.com/claude-code)
- Workaround for the bundle-write issue documented here after losing two full sessions to it.
