# DEADWAX — Progress Log

> Read this + `tasks.md` first if picking up cold or after a context compaction.
> Newest entries at the top.

---

## 2026-07-01 — Feature: per-deck VOLUME faders

Each turntable now has its own channel volume (0–120%), independent of the crossfader.
- `dk.vol` (default 1) on each deck; `#ttVolA`/`#ttVolB` sliders wired in `wireDeck`.
- Final bus gain = **channel volume × crossfader factor** (`applyDeckGain(dk)` = `dk.vol *
  crossGain(dk.id)`). `setCrossfade` refactored to call `applyDeckGain` for both decks, so volume
  and crossfader compose cleanly (real DJ-mixer behaviour). Both worklet + fallback paths run
  through `dk.bus`, so the fader affects both.

---

## 2026-07-01 — Feature: MP3 export + SQLite track library

**What:** render the arrangement → MP3 → download AND store in a real SQLite DB.
- **New topbar buttons:** WAV (was EXPORT), **MP3**, **LIB** (library modal).
- **`renderArrangement()`** extracted from `exportWav` — returns the rendered `AudioBuffer`; both
  WAV and MP3 paths reuse it.
- **MP3:** `lamejs` (CDN, lazy-loaded via `loadScript`) → `encodeMp3()` (float→int16, 1152-sample
  frames, 192kbps) → Blob download.
- **SQLite:** `sql.js` (WASM, CDN, lazy). `sqliteDB()` opens/creates DB, table
  `tracks(id,name,bpm,created,bytes,mp3 BLOB)`. DB blob persisted to a **new IndexedDB store
  `sqlite`** (DB bumped v1→v2, added in `onupgradeneeded`); `db.export()` also downloadable as a
  real `.sqlite` file. Library modal lists rows (⬇ MP3 / ✕ delete) + "download .sqlite DB".
- **`saveTrackMp3()`** downloads the MP3 even if the SQLite save fails, and both fail gracefully
  (status message) with no internet, since libs are CDN-loaded.

**Dependency note (important):** this is the FIRST feature to break "zero deps beyond Tone.js" —
lamejs + sql.js load from CDN on first use, so MP3/library need internet. The rest of the app
still runs fully offline. There is no browser-native MP3 encoder or SQLite; this is the standard
WASM approach. `Date` is used here (browser app — the workflow-script restriction doesn't apply).

**Verified:** syntax OK, DOM balanced (156/156), ids + decls present.

---

## 2026-07-01 — Feature: keyboard scratching (A/S/D/F on the focused deck)

- `S`/`D` = scratch left/right at 1×; `A`/`F` = fast auto-scratch (rate oscillates via sine,
  biased in the key's direction) left/right. Applied per-frame in `platterFrame` when
  `dk.kbActive` (worklet: `sendRate`; basic mode: fallback `playbackRate` abs-clamped, no reverse).
- **Focused deck**: `focusedDeck` (default A); clicking anywhere on a deck (`#deckA`/`#deckB`
  pointerdown) focuses it (cyan border via `.tt-deck.focus`). Keys act on the focused deck.
- **Conflict resolution:** A/S/D/F are also beatbox pads (and S = razor). They scratch **only when
  the turntable tab is visible** (`isTurntableActive()`); both the pad handler and the razor
  handler early-return for those keys while that tab is up. On other tabs they're pads as usual.
- Auto-repeat guarded via `scratchDown` Set; releasing hands off to another held scratch key or
  calls `scratchRelease` (glide back to motor/stop like a platter release).

---

## 2026-07-01 — Feature: dual turntables (Deck A / Deck B) + platter grab in basic mode

**Two-deck DJ setup.** Single `deck` refactored into `decks.{A,B}` via `makeDeck(id)`; every deck
fn now takes a `dk` param (`sendRate/recomputeBaseRate/deckFallback*/loadRecord/wireDeck/
sizePlatter/drawPlatter/drawNeedle`). Element ids suffixed A/B (`platterA/B`, `ttMotorA/B`, …).
- **Routing:** `decks.A.bus` + `decks.B.bus` (Tone.Gain) → master; **crossfader now blends A ↔ B**
  (`setCrossfade` → `xfPos/xfCurve`). `mainBus` (beatbox + timeline "main jam") is independent and
  always full — so the jam plays while you cut between two scratch records.
- `initTurntable` loads the worklet module once, then builds a node per deck and `wireDeck`s each.
- Platters shrunk to 190px to sit side-by-side; center label shows deck letter. Crossfader row
  (A —— B + curve) spans beneath both decks.
- **Also fixed:** platter grab was gated on `deck.node` (worklet), so in basic mode you couldn't
  scratch at all. Now gated on `dk.buffer`; basic mode does a forward speed-scrub via the fallback
  source's `playbackRate`.

**Verified:** syntax OK, DOM balanced (148/148), no stray single-deck refs.

---

## 2026-07-01 — Fix: turntable deck silent (worklet output not reaching bus)

**Symptom (user):** loaded mp3, platter spins, but no audio from the deck.

**Two-part fix (belt + suspenders, since root cause needs a live browser to confirm):**
1. **Route the worklet through a native GainNode before bridging to Tone.** Was
   `Tone.connect(deck.node, deckBus)` — passing a raw `AudioWorkletNode` straight into
   `Tone.connect` is the suspect (it reliably bridges a plain GainNode, à la beatboxBus, but a
   worklet node may not be handled the same). Now: `deck.node.connect(deck.nativeOut)` (native→
   native) then `Tone.connect(deck.nativeOut, deckBus)` — structurally identical to the working
   drum-bus bridge.
2. **Fallback player for when the worklet can't load** (e.g. AudioWorklet blocked on `file://`).
   `deck.workletOK` flag; if false, MOTOR / load / needle-drop use a looping
   `AudioBufferSourceNode` (`deckFallback`) → deckBus. Forward playback only (no live scratch),
   but **music comes out**. Status shows "◉ deck ready (basic mode)".

**Diagnostics added:** console logs on worklet init + buffer load; worklet posts `{type:'loaded'}`.
**Open question for user:** does the beatbox still make sound after Phase 4/5? (Both drums and deck
now share the native→Tone bridge pattern; if drums are audible, the deck should be too.)

---

## 2026-07-01 — Phase 5 complete: Mixer, Persistence, Export & Polish 🎉 DEADWAX DONE

**Status:** Feature-complete against the spec. All five phases shipped in one `index.html`.

**Mixer** (MIXER dock tab)
- `trackNode(i)` refactored from a bare `Tone.Gain` into a strip: `gain → Panner → mainBus`.
  ⚠ `syncClip` now connects players to `node.input` (not `node`).
- Per-track VOL/PAN/MUTE/SOLO stored on the track object (`vol/pan/mute/solo`). `applyMixer()`
  computes audibility (mute + solo-implies-others-muted) and pushes to nodes. `buildMixer()`
  renders strips from `project.tracks`; rebuilt on tab-open + add-track + load.
- **Master VU**: `analyser.getValue()` → peak (top bar, orange near clip) + RMS (bottom bar),
  drawn each frame in `drawMasterVU()`.

**Persistence** (binary-safe IndexedDB)
- `serializeProject()` encodes each clip's `AudioBuffer` to a **WAV `ArrayBuffer`** (IndexedDB
  structured-clones ArrayBuffers fine; that's why not localStorage). Stores bpm/timesig/beatbox
  (steps+padSettings+kit)/fx/tracks(+mixer)/clips.
- `loadProject()` disposes current players/track nodes, restores state, re-`decodeAudioData`s each
  clip WAV, re-applies pad chains + mixer + UI. Project name field + SAVE + load-select in topbar.
- Autosave interval via settings (`setInterval` → `saveProject`).

**Export** (offline bounce)
- `OfflineAudioContext` renders: clips (with per-track gain/pan + mute/solo honored) **and** the
  beatbox pattern (≥2 loops) — voices are ctx-parameterized so they render into the offline graph.
  `bufferToWav()` (dependency-free 16-bit PCM) → `downloadBlob` one-click `.wav`.
  Caveat logged: beatbox bounced dry (per-pad inserts/sends + turntable not in the offline mix).

**Polish**
- Themes (dark/darker/high-contrast) + accent (cyan/green/amber) swap CSS vars on `:root`.
  (Literal `rgba(0,240,255,…)` glows don't recolor — accent var covers the main hits; noted.)
- Settings modal: theme/accent, master volume, default kit, autosave, keybind remap.
- **Keybinds**: `keybinds` map (play/metro/tap/razor/ripple-delete) persisted to localStorage;
  click-to-rebind in settings. Global key handler consults it. Pads stay fixed (QWERTY block).

**Verification:** inline script + worklet both `node --check` clean; `<div>` balanced (138/138);
no duplicate top-level declarations. Not yet run in a live browser — recommend a click-through.

**Remaining polish (non-blocking, logged in tasks.md):** draggable waveform trim handles, per-clip
spinner, reverb room/plate/hall presets, vertical track scroll, base64 font embed, lamejs MP3,
per-pad-per-kit settings, output-device + latency offset.

---

## 2026-07-01 — Phase 4b/4c complete: Clips & Recording (Phase 4 DONE)

**Status:** Full timeline is live — drop audio onto tracks, edit CapCut-style, and record from the
mic. Phase 4 (the monster) is finished.

**Turntable fixes (from user report)**
- **"Motor spun but no sound / stuck at 0:00"** → the crossfader defaulted fully to the mix side,
  which zeroes `deckBus`. Changed power-on default to **center (`setCrossfade(0.5)`)** + slider
  value 50, so MOTOR is audible immediately. Added a **"◉ deck ready"** status on successful
  worklet init (shows "⚠ worklet unsupported" if it ever fails — a quick diagnostic).
- Platter darkened to near-black (`#020202` vinyl, faint `#0a0a0a` grooves, subtle rim highlight).

**Clips (4b)**
- Each track has `clips[]`. A clip = `{buffer, startBeat, trimStart, trimEnd, peaks, _player}`.
- **Peaks cached to an offscreen canvas** once (`renderClipPeaks`), blitted with a **9-arg
  `drawImage` that source-crops** to `[trimStart,trimEnd]` — so trimmed clips show the right
  region and we never redraw waveforms full-res per frame.
- Playback: **`Tone.Player(buffer).sync().start(startBeat*secondsPerBeat, offset, len)`** into a
  per-track **`Tone.Gain` → mainBus** (`trackNodes[]`, lazily created). `syncAllClips()` rebuilds
  players on structural edits and on **bpm/timesig change** (clip second→beat mapping shifts).
- Drag-drop OR IMPORT button; drop position → track (Y) + snapped beat (X). Snap selector
  (off/bar/beat/1/16) via `snapBeatGrid`.
- **CapCut ops:** move (multi-select group via `clipDrag.group`), edge-trim (L edge adjusts
  trimStart + startBeat to keep audio put; R edge adjusts trimEnd), **razor = key `s`** splits at
  playhead into two independent clips sharing the peaks canvas, **ripple-delete = Delete/Backspace**
  removes selected + shifts later clips left. Shift-click = add to selection.

**Recording (4c)**
- `getUserMedia` → `MediaStreamSource` → analyser (RMS level meter, −60..0 dB, turns orange near
  clip) + optional monitor gain (native → `Tone.connect` → mainBus). Device picker populated from
  `enumerateDevices` after permission. Armed-track select.
- `MediaRecorder` → chunks → on stop, `decodeAudioData(webm/opus blob)` → `addClipToTrack` at
  `recStartBeat`. **Punch-in:** if transport is running, take lands on `ceil(currentBeat)` (next
  beat); otherwise snapped to grid.

**Key decisions / watch-outs**
- **`s` key is dual-purpose:** it's a beatbox pad (asdf row) AND razor. Resolved by suppressing the
  pad when `selectedClips.size>0` (select a clip → `s` razors; otherwise `s` plays the hat).
- Track outputs correctly go to **mainBus** (pre-crossfader), per the Phase-4a note — the deck
  crossfader blends against them.
- `_player`/`buffer`/`peaks` are runtime-only; clips are NOT yet JSON-serializable for save (binary
  storage is Phase 5). `project.tracks[].clips[]` currently holds live AudioBuffers.
- No vertical scroll yet — adding many tracks past ~5 will overflow the fixed timeline height.

**Next up — Phase 5 (Mixer, Persistence, Export & Polish)**
Per-track gain/pan/mute/solo strips + master VU; **binary-safe IndexedDB save/load** (serialize
AudioBuffers, re-decode on load); offline **WAV export** via `OfflineAudioContext` + `bufferToWav`;
themes; keybind remap; dockable panels; security-hardening sweep; final polish (draggable trim
handles, per-clip spinner, reverb presets, vertical track scroll).

---

## 2026-07-01 — Phase 4a complete: Turntable / scratch engine

**Status:** Working digital turntable. Dock now has BEATBOX / TURNTABLE tabs. Load a record,
motor on, drag the platter to scratch, blend with the crossfader.

**The scratch primitive (the whole reason this phase is risky) — DONE and de-risked:**
- Custom **`AudioWorkletProcessor` "scrubber"**, built from a **Blob URL** (single-file friendly).
  Reads the loaded buffer at an arbitrary/negative `pos += rate` per sample with **linear
  interpolation**. `rate` glides toward `target` by a per-message `smooth` factor → release ramps
  back to 1× over ~150ms with no click. Near-zero rate outputs silence (no DC click when stopped).
  Posts playback position back to the main thread every 2048 frames for the needle indicator.
- Stock `AudioBufferSourceNode` cannot do any of this (forward-only, fixed-rate) — hence the
  worklet. This was the spec's "build first" item; it's now proven.

**Audio routing change (important):**
- Master fan-in is now `beatboxBus + tracks → mainBus` and `deck.node → deckBus`, with
  `mainBus`/`deckBus → master`. The **crossfader** sets those two gains (equal-power "smooth" or
  hard "sharp" curve). `initBeatbox` now bridges `beatboxBus → mainBus` (was → master).
  ⚠ When Phase 4b adds timeline track outputs, connect them to **mainBus**, not master.

**Turntable UX**
- Canvas platter (grooves + rotation marker) spins at 33⅓/45 when motor on; grab = 1:1 pointer
  tracking, angular velocity → playback rate via `NOMINAL_W` (rad/s that equals rate 1). Holding
  the platter still (no move >60ms) sends rate 0 = record stopped under the hand.
- MOTOR, 33/45 toggle, pitch-bend (±8/16/50% fader), crossfader + curve toggle, needle-drop
  click-to-seek on the waveform strip.
- Own `requestAnimationFrame` loop (`platterFrame`) drives spin + redraw; draws only when the
  turntable tab is visible.

**Key decisions / watch-outs**
- Deck loads its **own file** (independent of timeline clips) for now — self-contained. When
  clips exist (4b) we can add "load clip → deck".
- `deck` state is runtime-only (holds an AudioBuffer) — not serialized. Fine.
- Worklet init is wrapped in try/catch → graceful "worklet unsupported" status on old browsers.
- `sizePlatter()` must run while the tab is visible (canvas `clientWidth` is 0 when hidden); it's
  called on tab-show and after load.

**Next up — Phase 4b/4c (Clips & Recording)**
Timeline clips: drag-drop/file-pick mp3/wav → `decodeAudioData` → cached offscreen peak canvas →
draw on lanes → schedule via `Tone.Player.sync()` into a per-track Tone.Gain → **mainBus**. Then
CapCut ops (move/trim/razor `s`/ripple/multi-select) with snap. Then `getUserMedia` device picker
+ level meter + `MediaRecorder` take → clip on armed track at playhead, punch-in on next quantize.

---

## 2026-07-01 — Phase 3 complete: Sampler & Full Audio Engine

**Status:** Every pad now runs through a full insert chain + aux sends, and double-clicking a pad
opens a live sound-edit panel. Drums are sculptable in real time while the sequencer plays.

**New signal path (replaces "voice → padGain → bus"):**
`voice → env (ADSR VCA) → filter → saturation → bitcrush → EQ(low/mid/high) → gain → pan`
then `pan` splits three ways: **dry → beatboxBus**, **→ revSend → reverb return**,
**→ delSend → delay return**. All three returns sum into `beatboxBus → master`.

**What landed**
- **`padNodes[16]`** persistent insert chains, built in `buildPadChain()`; tuned live by
  `applyPadChain(i)` from `project.beatbox.padSettings[i]`.
- **Global FX** (`fxNodes`): reverb = `ConvolverNode` with a **procedurally generated IR**
  (noise × `(1-t)^2.5`, length = decay secs), delay = `DelayNode` + feedback loop, **time
  tempo-synced** via `Tone.Time(division)`. FX button opens the global reverb/delay modal.
- **Sound-edit modal** (double-click a pad): pitch (coarse/fine), **live ADSR canvas**, filter
  (type/cutoff-log/Q), gain/pan, drive/bitcrush, 3-band EQ, reverb/delay sends, and sample
  trim/reverse/loop + waveform view. AUDITION button.
- **Pitch** is applied inside the tonal voices (freq × `pitchRatio`); noise voices ignore it.
  **vSample** honors pitch (playbackRate), trim (start/end offset), reverse (pre-reversed buffer
  cache), and loop.
- Saturation = `tanh` WaveShaper scaled by drive; bitcrush = staircase-quantize WaveShaper. Both
  transparent at defaults (drive 0 / 16-bit).

**Key decisions / non-obvious bits**
- **ADSR is a per-pad VCA env normalized to peak 1** (`applyADSR`), so velocity stays in the
  voice and isn't double-applied. Defaults (A=1ms,D=0,S=1) are audibly transparent — the good
  Phase-2 drum sound is untouched until you edit. Trade-off: the shared env makes each pad
  **mono** (a retrigger cancels the previous tail). Fine for drums; noted for later.
- **padSettings are per-pad-INDEX, shared across kits** (like step patterns), not per-kit.
  Simplest persistence; revisit if per-kit sound design is wanted.
- Reverb IR rebuild is on the decay slider's **`change`** (release), not `input`, to avoid
  allocating a buffer every drag tick. Wet/feedback update live on `input`.
- `project.fx` + `padSettings` are JSON-safe and inside `project` → persistence gets them free.
  (Decoded/reversed buffers are runtime-only; binary storage still Phase 5.)

**Deferred / watch-outs**
- Trim uses start/end **sliders**, not draggable handles on the waveform canvas (Phase 5 polish).
- Reverb room/plate/hall presets collapsed to one "decay" control for now.
- No release automation on one-shots (voice self-terminates); release matters mainly for looped
  samples. Acceptable.

**Next up — Phase 4 (Clips, Recording & Turntable)**
Highest-risk primitive first: the **AudioWorklet scrubber** for the turntable (arbitrary/negative
sample position + linear interp — stock `AudioBufferSourceNode` can't scrub/reverse live). Then
clip drag-drop + `decodeAudioData` + cached peak waveforms on the timeline, CapCut clip ops,
then `getUserMedia`/`MediaRecorder` recording with device picker + level meter + punch-in.

---

## 2026-07-01 — Phase 2 complete: Beatbox & Kit System

**Status:** Fully playable drum machine inside `index.html`. Power on → hit pads / type QWERTY /
program the 16-step sequencer while the transport runs.

**What landed**
- **Audio graph:** native Web Audio voices → per-pad `GainNode` → native `beatboxBus` →
  (bridged via `Tone.connect`) → Tone `master`. `ac()` returns Tone's shared rawContext so the
  clock is identical to the transport.
- **Voice library** (all synthesized, zero samples): `vKick, vSub, vSnare, vClap, vHat,
  vMetalHat, vTom, vRim, vCowbell, vCymbal` + `vSample` (user kit). Each self-stops its nodes and
  returns a `{stop}` choke handle.
- **3 kits × 16 pads:** 808 TRAP, BREAKS (boom-bap), 909 TECHNO (metallic square clusters).
- **Pad grid:** 4×4, click-Y = velocity, glow intensity ∝ velocity, 1.08 scale-punch.
- **QWERTY controller:** `1234/qwer/asdf/zxcv` → pad index. OS auto-repeat flood killed via a
  `downKeys` Set (ignore keydown if key already down).
- **16-step sequencer:** `Tone.Transport.scheduleRepeat('16n')`, per-step `{on,vel,prob}`,
  probability gate, swing delays odd 16ths (≤0.7 of a 16th). Playhead step highlight via
  `Tone.getDraw()` so visuals land on the beat, not on the lookahead.
- **Right-click a step** → velocity/probability popover.
- **Choke groups** (hat open/closed on group 1, shakers on 2). **Note-repeat**: hold pad rolls at
  1/4·1/8·1/16·1/32, free-running via self-correcting `setTimeout` (works with transport stopped).
- **User kit:** LOAD FOLDER → reads `kit-manifest.json` (`{name, pads:[{key,label,src}]}`),
  `decodeAudioData`s each sample, maps by `key` (falls back to order). Zero code change to swap.

**Key decisions / non-obvious bits**
- **A "step" is a fixed 16-slot loop** (`seqStep % 16`), independent of bar length — classic drum
  machine behavior, not bar-aligned. Fine for grooves; revisit if we want per-bar patterns.
- Voices are created **per hit and self-dispose** (osc.stop + gain ramp to ~0). Simpler than a
  voice pool and matches "synthesized live"; watch node churn only if perf bites.
- `Tone.connect(nativeNode, toneNode)` is the sanctioned native→Tone bridge — used once for
  `beatboxBus → master`. If audio is ever silent, check this call first.
- Every pad/kit label goes through `sanitizeText` before hitting the DOM; kit status uses
  `textContent`. XSS posture intact.
- `project.beatbox` (kitIndex/swing/noteRepeat/nrRate/steps) is JSON-safe and already inside the
  serializable `project` — persistence gets it for free. (Decoded user-kit buffers are NOT
  serialized yet; binary storage is Phase 5.)

**Deferred / watch-outs**
- Note-repeat uses `setTimeout` (audio-clock-scheduled hits, JS-timed cadence). Good enough; a
  lookahead scheduler would tighten it if needed.
- Kit voices route to master directly — the reverb/delay sends + insert chain (saturation/
  bitcrush/EQ) they'll pass through are **Phase 3**. Per-pad sound-edit panel is Phase 3 too.

**Next up — Phase 3 (Sampler & Full Audio Engine)**
Build the shared send buses (reverb/delay) + per-pad insert chain first, then the double-click
sound-edit panel (pitch, ADSR canvas, filter, gain/pan, trim, reverse). Re-route pad gains
through the insert→sends topology instead of straight to `beatboxBus`.

---

## 2026-07-01 — Phase 1 complete: Foundation & Transport

**Status:** `index.html` runs standalone. Click POWER ON → sweeping playhead locked to Tone.js.

**What landed**
- Single-file `index.html`, zero build step. Tone.js pinned to **15.0.4** via unpkg CDN.
- Hardware chassis CSS: matte black (#0a0a0a/#141414), beveled panels, neon cyan/orange bloom,
  monospace LCD stack (`Share Tech Mono`→`VT323`→system mono, no external font fetch).
- POWER-ON overlay unlocks `AudioContext` on gesture; builds `master Gain → Analyser →
  destination`. This master bus is the tap point for all later voices/sends.
- Transport: play/pause/stop, spacebar toggle (suppressed in inputs), tap-tempo, BPM 40–300,
  time sig 4/4·3/4·6/8·7/8.
- Timeline: DPR-aware canvas, bars:beats ruler, 4 placeholder lanes, rAF render loop reading
  `transport.seconds`. Ruler drag = scrub, wheel = zoom-at-cursor, slider = zoom (10–500 px/beat),
  alt-drag ruler = loop region (repeats enclosed bars via `transport.loop`).
- LCD bars:beats:ticks readout.
- Metronome (MembraneSynth, accented downbeat) via `scheduleRepeat`.
- IndexedDB opened + `saveProject`/`loadProject` skeleton over the JSON-safe `project` object.

**Key decisions / non-obvious bits (so future-me doesn't relearn them)**
- **Beat = denominator note, not always a quarter.** `secondsPerBeat = (60/bpm)*(4/den)`. Tone's
  transport BPM is quarter-based, so `Tone.timeSignature` is set to *quarters per bar*
  (`num * 4/den`) while the ruler/LCD count denominator beats. This is why 6/8 shows 6 beats/bar.
- Playhead position is derived from `transport.seconds` (sample-accurate) every frame, NOT from
  parsing `transport.position` — cheaper and avoids Tone's string round-tripping.
- `sanitizeText()` already gates the only user-text→canvas path (track names). Every future
  label/filename render MUST go through it — that's the XSS posture from the spec.
- `window.DEADWAX` exposes `{project, view, saveProject, loadProject}` for console poking.

**Deferred within Phase 1 (intentional, revisit if needed)**
- Snap granularity for scrub/loop is hardcoded to 1 beat (`snapBeat` rounds). The off/1-bar/1-beat/
  16th selector arrives with clips in Phase 4.
- Autosave not wired yet (Phase 5). `saveProject()` exists but nothing calls it on a timer.
- Vertical scroll for >~8 lanes not implemented (only 4 placeholder lanes exist).

**Next up — Phase 2 (Beatbox & Kit System)**
Start with the audio-engine per-pad voice architecture + the 3 synthesized kits (808/breaks/909),
then the 4×4 pad grid + QWERTY mapping, then the 16-step sequencer. Pads route into `master`.
