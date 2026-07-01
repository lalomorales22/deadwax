<div align="center">

# DEADWAX

### A dark, hardware-styled browser DAW — part CapCut timeline, part MPC, part digital turntable.

**Single `index.html` · Zero build step · Zero install**
Tone.js for transport/scheduling, raw Web Audio + Canvas2D for everything else.

[**github.com/lalomorales22/deadwax**](https://github.com/lalomorales22/deadwax)

`beatbox` · `sampler` · `dual turntables` · `live scratching` · `timeline` · `mic recording` · `mixer` · `WAV/MP3 export`

</div>

---

## What it is

DEADWAX is a complete music-making workstation that runs entirely in your browser from one HTML
file. Synthesize drum kits, program beats, chop samples, drag audio onto a timeline, record from
your mic, and cut it all up on **two real digital turntables** you can scratch with the mouse
*or* the keyboard. No external sample packs, no accounts, no build tooling.

---

## Quick start

```bash
git clone https://github.com/lalomorales22/deadwax.git
cd deadwax
```

Then serve it over http (needed for live scratching — see the note below):

```bash
python3 -m http.server 8777
# open http://localhost:8777
```

Click **POWER ON** to unlock audio, and you're in.

> **Why a server instead of double-clicking the file?**
> Opening `index.html` as a `file://` page works for everything *except* the turntable's live
> scratch engine (browsers block `AudioWorklet` on `file://`). Served over `http://localhost`,
> the worklet loads and you get real reverse/chirp scratching. Without it, the decks fall back to
> forward-only "basic mode" — still plays, just no reverse scratch.

---

## Features

### 🎛 Transport & timeline
- Tone.js-driven playhead, **bars : beats : ticks** LCD readout
- Editable **BPM (40–300)** + tap tempo, time signatures **4/4 · 3/4 · 6/8 · 7/8**
- Draggable loop region, ruler scrubbing, scroll-to-zoom (10–500 px/beat), metronome

### 🥁 Beatbox & kits
- **4×4 velocity pads** with glow + scale-punch, mapped to `1234 / qwer / asdf / zxcv`
- **3 live-synthesized kits** — 808 Trap, Breaks (boom-bap), 909 Techno (zero samples)
- **16-step sequencer** per pad with per-step velocity + probability, swing, choke groups,
  note-repeat
- **User kits** — drop a folder with a `kit-manifest.json` and your own samples

### 🎚 Sampler & audio engine
- Double-click a pad → full sound-edit panel: **pitch, live ADSR canvas, resonant filter,
  gain/pan, saturation, bitcrush, 3-band EQ**
- Shared **reverb** + tempo-synced **delay** send buses, live-automatable

### 💿 Dual turntables + scratching
- **Deck A / Deck B**, each with load, motor, 33⅓/45, needle-drop, **pitch bend**, and its own
  **volume fader**
- **Crossfader** (smooth/sharp curve) blends A ↔ B while the main jam plays underneath
- Custom **`AudioWorkletProcessor`** reads the buffer at arbitrary/negative sample positions for
  true live scratching — the one thing stock Web Audio can't do
- **Scratch with the keyboard** on the focused deck (click a deck to focus)

### ✂️ Clips & recording
- Drag-drop or import **mp3/wav** onto unlimited tracks, cached peak waveforms
- CapCut-style **move / trim / razor / ripple-delete / multi-select**, snap-to-grid
- **Mic recording** with device picker, live level meter, monitoring, and punch-in

### 🎚 Mixer & output
- Per-track **gain / pan / mute / solo** strips + master **VU meter**
- **Save/Load** projects to IndexedDB (binary-safe — audio survives reloads)
- **Export WAV** (offline render) and **MP3**
- **SQLite track library** — MP3s stored as BLOBs in a real database you can download as a
  `.sqlite` file

### 🎨 Polish
- Matte-black hardware chassis, neon accent bloom, LCD monospace readouts
- Theme presets (dark / darker / high-contrast), accent colors, remappable keybinds, settings

---

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `1234 / qwer / asdf / zxcv` | Beatbox pads |
| `m` · `t` | Metronome · tap tempo |
| `s` (with a clip selected) | Razor — split at playhead |
| `Delete` / `Backspace` | Ripple-delete selected clip |
| `S` / `D` *(on Turntable tab)* | Scratch focused deck left / right (normal) |
| `A` / `F` *(on Turntable tab)* | Fast auto-scratch left / right |

> On the Turntable tab, `A/S/D/F` scratch the focused deck instead of triggering pads. All
> hotkeys are remappable in **Settings**.

---

## Tech & architecture

- **One `AudioContext`, one master bus.** Signal flows
  `voice → per-pad insert chain → sends → mainBus/deckBus → master → analyser → destination`.
- **Canvas is never redrawn full-res per frame** — waveforms are downsampled to offscreen
  canvases and blitted.
- **Turntable = custom AudioWorklet** built from a Blob URL to stay single-file.
- **Persistence = IndexedDB** (binary audio blows past localStorage's ~5 MB quota).
- **Export = OfflineAudioContext** + a dependency-free WAV encoder.
- **All user text is sanitized** before it touches the DOM; mic/audio is gated behind a user
  gesture.

### Dependencies
| Library | Purpose | Loaded |
|---|---|---|
| [Tone.js](https://tonejs.github.io/) | Transport, scheduling, synthesis routing | CDN (always) |
| [lamejs](https://github.com/zhuker/lamejs) | MP3 encoding | CDN (lazy, only for MP3 export) |
| [sql.js](https://sql.js.org/) | SQLite (WASM) track library | CDN (lazy, only for the library) |

Everything except MP3 export and the SQLite library runs **fully offline**.

---

## Project structure

```
deadwax/
├── index.html      # the entire app — chassis, engine, UI (single file)
├── README.md       # this file
├── tasks.md        # the 5-phase build plan (all phases complete)
└── PROGRESS.md     # running log of decisions + what shipped
```

---

## Status

All five phases are complete: **Foundation → Beatbox → Sampler → Clips/Recording/Turntable →
Mixer/Persistence/Export/Polish**, plus dual decks, keyboard scratching, per-deck volume, and the
MP3/SQLite library. See `tasks.md` for the full checklist and `PROGRESS.md` for the build history.

Nice-to-haves still on the list: draggable waveform trim handles, reverb room/plate/hall presets,
vertical track scroll, and output-device / latency settings.

---

<div align="center">

Built with [Claude Code](https://claude.com/claude-code) · made to be loud 🔊

</div>
