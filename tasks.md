# DEADWAX — Build Plan (5 Phases)

**How to use this file:** This is the source of truth. Check off items as they land. Each phase
ends at a clean seam — finish it, update `PROGRESS.md`, then compact/checkpoint. Nothing
important should live only in conversation context; if it matters, it's written here or in the
code.

Legend: `[ ]` todo · `[~]` in progress · `[x]` done

---

## Phase 1 — Foundation & Transport  ← (built first)
The skeleton that runs. Chassis aesthetic + a sweeping playhead locked to Tone.js.

- [x] Single `index.html`, zero build step, Tone.js via CDN, monospace LCD font stack
- [x] Matte-black hardware chassis CSS (#0a0a0a body / #141414 panels, bevel highlight+shadow)
- [x] Neon accent system (#00f0ff active/playing, #ff5500 record/selected) as soft bloom
- [x] POWER-ON overlay → unlock `AudioContext` on user gesture, init master bus + analyser
- [x] `Tone.getTransport()` wired: play/pause, stop-to-zero
- [x] Spacebar = global play/pause toggle (ignored while typing in inputs)
- [x] LCD transport readout: bars:beats:ticks, monospace
- [x] Editable BPM (40–300) + tap-tempo button
- [x] Time signature selector (4/4, 3/4, 6/8, 7/8) feeding ruler + scheduling
- [x] Timeline canvas: bars:beats ruler, DPR-aware, multi-track lanes
- [x] Sweeping playhead (rAF loop, reads `transport.seconds`)
- [x] Click-drag ruler to scrub
- [x] Timeline zoom (10–500 px/beat) via slider + scroll-wheel
- [x] Metronome / click-track toggle (accented downbeat)
- [x] Draggable loop-region bracket (in/out markers) repeating enclosed bars
- [x] IndexedDB open + project-state serialize/deserialize skeleton

## Phase 2 — Beatbox & Kit System  ← DONE
- [x] 4×4 backlit pad grid, velocity-reactive glow, 108% scale-punch on hit
- [x] QWERTY controller map (1234/qwer/asdf/zxcv) with OS auto-repeat throttling
- [x] 3 synthesized kits: 808-trap, breaks (boom-bap), 909-techno (all live osc/noise)
- [x] Per-pad voice architecture routed into the audio engine
- [x] Step-mode: 16-step sequencer per pad, transport-scheduled
- [x] Per-step velocity (0–127) + probability (0–100%) via right-click popover
- [x] Swing slider (0–75%) delays even 16ths
- [x] Choke groups (up to 4) for open/closed hat exclusivity
- [x] Note-repeat: hold-pad + rate knob (1/4, 1/8, 1/16, 1/32)
- [x] 4th user-loadable kit slot reads `kit-manifest.json` (name + pads[]{key,label,src})

## Phase 3 — Sampler & Full Audio Engine  ← DONE
- [x] Per-pad sound-edit panel on double-click
- [x] Pitch: coarse (±24 semi) + fine (±50 cent) dual slider
- [x] ADSR (0–2000ms A/D/R, 0–1 S) rendered as a live-redrawing canvas curve
- [x] Resonant filter: LP/HP/BP/notch, cutoff 20Hz–20kHz log knob, Q 0.1–20
- [x] Gain (−inf..+6dB) + pan (−100..+100) faders
- [x] Start/end trim handles on cached waveform thumbnail, reverse, one-shot/loop
- [x] Reverb send bus (procedural IR, decay 0.1–10s, wet 0–100%)
- [x] Delay send bus (time quantized to note divisions, feedback 0–95%, wet 0–100%)
- [x] Per-pad insert chain: saturation/bitcrush (drive, 4–16 bit) + 3-band EQ
- [x] All sends live-automatable while transport runs
- [~] Trim handles are sliders (not draggable on the canvas yet); reverb "type"
      preset (room/plate/hall) collapsed to a single decay control — revisit in polish

## Phase 4 — Clips, Recording & Turntable  ← DONE
### 4a — Turntable / scratch engine  ← DONE
- [x] **AudioWorklet scrubber processor built FIRST** (arbitrary/negative sample pos, lerp)
- [x] Turntable platter (canvas, concentric grooves) spinning 33.3/45rpm synced to playback
- [x] Grab platter → 1:1 pointer tracking, angular-delta → playback rate/direction
- [x] Release ramps back to 1× forward over ~150ms (kill click-pop)
- [x] Crossfader (sharp/smooth curve) platter vs main bus; pitch-bend (±8/16/50%)
- [x] Needle-drop click-to-seek on waveform ring
### 4b — Clips & timeline  ← DONE
- [x] Clip editor: mp3/wav drag-drop + file-picker onto unlimited tracks
- [x] `decodeAudioData` async + status line ("decoding…") per file
- [x] Downsampled peak-waveform cached to offscreen canvas per clip (source-cropped on trim)
- [x] Snap-to-grid (off/1-bar/1-beat/16th) on drop + drag
- [x] CapCut clip ops: move, edge-trim, razor (key `s`), ripple-delete, multi-select group-drag
### 4c — Recording  ← DONE
- [x] Recording: `getUserMedia` + device-picker from `enumerateDevices`
- [x] Live input-level meter (analyser RMS, −60..0 dB), monitor/mute-while-recording
- [x] `MediaRecorder` take → new clip on armed track at playhead; punch-in on next beat boundary
- [~] Loading indicator is a text status, not a per-clip spinner; punch-in quantizes to beat (not
      the finer division set) — fine for now, revisit in polish

## Phase 5 — Mixer, Persistence, Export & Polish  ← DONE
- [x] Mixer: per-track gain/pan/mute/solo strips, color tags (MIXER dock tab)
- [x] Master VU meter (peak + RMS bars off analyser)
- [x] IndexedDB save/load — binary-safe (clip buffers → WAV ArrayBuffers), restores
      bpm/timesig/beatbox/fx/tracks+clips/mixer
- [x] Autosave interval (settings: off/30s/60s/2m)
- [x] Offline WAV export via `OfflineAudioContext` + `bufferToWav()` (clips + beatbox pattern)
- [x] Theme presets (dark/darker/high-contrast) + accent presets (cyan/green/amber)
- [x] Keybind remap panel (transport/edit hotkeys); settings (master vol, default kit, autosave)
- [x] Dockable panels via tabs (beatbox/turntable/mixer)
- [x] Security: all user-text→DOM via `sanitizeText`/`textContent`; mic/audio behind user gesture
- [x] MP3 export (lamejs) + SQLite track library (sql.js/WASM): render→MP3→download + store as
      BLOB in a `tracks` table, persisted in IndexedDB, downloadable as a real `.sqlite` file.
      NOTE: first feature needing CDN libs → MP3/library require internet (rest stays offline).
- [~] Remaining polish (non-blocking): draggable trim handles on the waveform, per-clip spinner,
      reverb room/plate/hall presets, vertical track scroll, base64 font embed,
      per-pad-per-KIT sound settings, output-device selection + latency offset. Logged for later.

---

## ✅ DEADWAX is feature-complete against the spec (all 5 phases).

---

### Recommended build order note
The turntable's `AudioWorkletProcessor` (Phase 4) is the highest-risk primitive. Per the spec it
is built **first within its phase**. If it proves shaky, pull it forward — everything else has
conventional fallbacks; the live scrubber does not.
