---
name: claude-code-video-workflow
description: Adaptive voiceover-first AI animation studio workflow (v2.1.0) for MythVerse India (@Mythverse_india188) 9:16 Indian mythology YouTube Shorts with Relay-Hook overlapping micro-hooks and human-touch anti-slop pacing. Use when auditing MythVerse India, researching or scripting Ramayana, Mahabharata, Puranas, Vedic/Upanishadic stories, deities, avatars, or astras in Native Indian Hindi or English, or coding, rendering (WebGL/Python 2.5D), QC-ing, or packaging a MythVerse Short. Not for ChintuVerse / stickman-3d-videos episodes, comedy, what-if, money, or general science/history explainers.
version: 2.1.0
---
# claude-code-video-workflow (v2.1.0)

Voiceover-first, 100% code-generated 9:16 YouTube Shorts production system for **MythVerse India** (`https://www.youtube.com/@Mythverse_india188/shorts`, Channel ID: `UC_MZqfJxOcLqlbNcM3KB5OQ`), focused exclusively on **Indian mythology** (Ramayana, Mahabharata, Puranas, Vedic/Upanishadic narratives, deities, avatars, rishis, astras, boons/curses, sacred geography, and regional legends). Science and history appear only as source-layered supporting context inside a mythology episode.

## Core Principles & Hard Gates

- **Two-Action Voiceover-First Gate:** Action 1 runs Stages 0–2, writes `episode_plan.json`, outputs the Fact Sheet, Scene Script, and clean copy-paste VO(s), then **HARD STOPS**. Never render before the user uploads audio. Action 2 runs Stages 3–7 autonomously after audio arrives.
- **Paths vs. Presets (Strictly Separate):** Production complexity (**Path A** vs. **Path B**) is independent of rendering capability (**Preset A/B/C**). Never confuse them.
- **Environment Honesty & Manual Publishing:** Verify tools via `scripts/preflight.py` before relying on them. Disclose Preset C fallback transparently. Never auto-upload to YouTube.

## Production Paths vs. Rendering Presets

| Dimension | Option | Rule & Scope |
| :--- | :--- | :--- |
| **Path A** | Minimum Viable Episode | 6–10 scenes, `<= 2` new assets, Preset B/C acceptable. Essential QC + 3 representative frames. Same acting quality floor (never lower acting). |
| **Path B** | Full Quality Production | 10–20 scenes, full 3-layer worlds, cinematic camera/VFX, HUDs. Essential QC + 6–9 frame contact sheet required. |
| **Preset A** | Full WebGL | Hardware GPU + Three.js + Playwright (`PCFSoftShadowMap`, 2048px shadows, divine bloom, 1500 particle cap). |
| **Preset B** | Optimized WebGL | SwiftShader/constrained GPU (`1.0` DPR, contact shadow discs, additive glow sprites, 400 particle cap). |
| **Preset C** | Python 2.5D Fallback | Deterministic Python (`render_py25d.py`) when WebGL/Chromium/Three.js unavailable (150 particle cap). **Must disclose explicitly.** |

**Preset Lock:** `preflight.py` selects ONE preset per episode. On repeated scene failure (max 2 retries), downgrade the **entire episode** (`A → B → C`, re-rendering completed chunks; hard cap 3 attempts/scene) rather than mixing presets.

## End-to-End Stage Map

### Stage 0 — Conditional Channel Audit (`@Mythverse_india188`)
Run a full public audit on new series, strategy shifts, or explicit request; otherwise run a lightweight check. Prioritize user-supplied YouTube Studio CSVs/screenshots. Never invent metrics.

### Stage 1 — Three-Layer Mythology Research (`references/research_and_guardrails.md`, `references/mythology_iconography.md`)
Separate every claim into: (1) Canonical scriptures/verified archaeology (name text/tradition), (2) Regional/folk traditions (never universalize), (3) Labeled creative/speculative interpretation. Never fabricate Sanskrit verses, quotes, or citations. Enforce pseudo-science guardrails (never present "ancient vimanas = aircraft" as fact) and respectful depiction rules.

### Stage 2 — Retention Scripting, Relay-Hooks, Hindi Engine & State Handoff (**HARD STOP**)
- **Relay-Hook Chaining (Overlapping Micro-Hooks — Mandatory):** Target `40–48s` standalone episodes (avoid consecutive templated series clones unless explicitly requested). Never end a scene on a flat resolved beat (*"and then..."*). In the **final 1–2s of every scene before the cut**, launch the **next hook** (a *"but" / "except" / "lekin"* pivot, broken rule, or escalation trap) so the viewer is already pulled into the next scene:
  - `0–3s` **Hook 1 (Mid-Action Pattern Interrupt):** Frame-0 active motion + broken expectation (zero setup openers).
  - `3–13s` **Payoff 1 → Hook 2 (The "Except..." Pivot):** Pay off Hook 1 immediately, then end the scene with a twist that breaks the obvious plan.
  - `13–25s` **Payoff 2 → Hook 3 (The Escalation Trap):** Show the obvious attempt failing, cutting right as the real crisis or rule-break triggers.
  - `25–36s` **Payoff 3 → Hook 4 (The Counter-Intuitive Reveal):** Drop the sharpest canonical detail and cue the final punch.
  - `36–44s` **Final Payoff + Instant Cut (`<= 0.35s` tail):** Cut cleanly the instant the payoff lands—hard-ban outro banners, *"comment/subscribe"* cards, and trailing rhetorical questions (put the engagement prompt strictly in the Pinned Comment).
- **Human-Touch & Anti-Slop Cadence:** Write like an opinionated storyteller reacting to the irony or stakes, not a Wikipedia summary. Vary sentence lengths sharply (3-word punch after a 10-word build), anchor every episode in one specific canonical detail, and vary Frame-0 framing and act palettes across consecutive uploads so Shorts never look interchangeable.
- **Hindi Engine (`references/hindi_engine.md`):** Compose directly in natural spoken Indian Hindi (never translate line by line); conversational vocabulary, ~70–80% Hindi / 20–30% Hinglish, spoken rhythm, internal-only 6-point check.
- **Gate C (Internal, Enforced):** Hook `<= 12` words EN / `<= 14` HI spoken within 3s; speaking rate EN 150–170 wpm, HI 130–155 wpm; visual change every 2–4s; every scene exit carries an active Relay-Hook bridge into the next scene; every factual line source-tagged; zero banned English filler (*"In this video"*, *"Let's dive in"*, *"Did you know"* opener, generic like/subscribe); every open loop has a scene-referenced payoff.
- **Archetypes (Standalone Default):** Cosmic Loophole (Boon-and-Curse Chain), Forbidden Astra Lore, Split-Second Moral Choice, Missing Canonical Detail / Regional Versions Compared, Untold Story, Why-Origin, Leela Micro-film.
- **State Handoff (`references/episode_plan_schema.md`):** Write `episode_plan.json` (with `approved_vo` SHA-256, `deity_safe` flags, `iconography_refs[]`, `sfx_cues[]`, `palette`, `caption_mode`). Output: (1) Brief Audit Note, (2) Concise Fact Sheet, (3) Scene-by-Scene Script, (4) Clean copy-paste VO(s) with zero timestamps/cues. **STOP and wait for uploaded audio.**

### Stage 3 — Audio Analysis, Forced Alignment & Mix (`references/audio_spec.md`, `references/alignment_and_captions.md`)
1. Validate `episode_plan.json` and check uploaded VO against `approved_vo` via ASR (`WER <= 15%` EN, `<= 25%` HI; warn and ask if exceeded) using `scripts/state.py` + `scripts/audio_analyze.py`.
2. Forced alignment hierarchy via `scripts/align.py`: (1) WhisperX/wav2vec2, (2) aeneas/MFA, (3) Whisper word timestamps, (4) RMS/silence phrase segmentation. Disclose level used. Keep Devanagari matras/conjuncts attached.
3. Resample to 48 kHz stereo; VO chain (`highpass=f=80`, `acompressor`, de-ess); 2-pass `loudnorm=I=-14:TP=-1.0:LRA=11`; BGM `sidechaincompress` ducking (-16 to -20 dB) with a brief `0.25–0.35s` near-silence drop before the biggest twist for human-paced impact; trim ending tail to `<= 0.35s`; procedural numpy SFX + mythology instruments (shankha, ghanta, damaru, tanpura, bow twang, astra launch) via `scripts/sfx.py` + `scripts/mix.py`. Log every audio source in `audio_licenses.json`.

### Stage 4 — ChintuVerse-Grade Mythology Animation & Captions (`references/animation_style.md`, `references/visual_bible.md`)
- **Look:** 3-band stepped toon shading (`0.30` / `0.65`), inverted-hull ink outlines `#141418` (6px chars / 4px midground / 2px bg at 1080p), `sRGB` + `NoToneMapping`, key/fill/rim rig, 12–18f climax palette lerp, grounded contact shadows (`0.35` opacity), prabhamandala halo on deities.
- **Hero Rig & Acting:** Ratios 1:2.8 adults / 1:2.2 child forms / 1:3.2 asuras (1.4–2.5× scale) / 1:2.7 rishis; 2-bone IK limbs; multi-arm 8–12° fan with 1–2f phase offset; pose-to-pose holds (`>= 8f`, darshan `18–30f`), 3–6f anticipation, damped-spring secondary motion (`k=120, c=14`, 4 sub-steps), seeded 4f blinks in VO gaps, purposeful stillness, audio-driven visemes (`REST/MBP/AI/E/O/FV`) for on-screen speakers only.
- **Deity-Safe Gate:** Deities/avatars/rishis strictly limited to `neutral, serene, compassionate, smile_gentle, wonder, determined, fierce, sorrow`. Zero `smug/deadpan/sweat/laugh_crescent/purple_rage/panicked`, zero body squash-stretch, zero slapstick/meme freezes.
- **Camera & Worlds:** Push-in, orbital (`<=30°`), crane dive, cutaway, punch-in, whip-pan, steady hold, overscanned shake (`>= 1.07x`), 10–20° low-angle majesty framing for deities; 12 reusable 3-layer mythology set templates with procedural ground. Vary Frame-0 camera framing and act palette per episode.
- **Captions & Safe Zones (`1080x1920`):** Safe zone `top>=220, bottom>=380, left>=90, right>=180`. Adaptive EN (64–72px), HI (68–76px Noto Sans Devanagari Bold, shaped via raqm or browser/HarfBuzz—never unshaped), 1–3 words/chunk at `y≈1320–1440`, `#FACC15` active highlight (+8px pad), or Zero-Caption Cinematic Mode.

### Stage 5 — Modular Studio, Deterministic Render & Recovery (`references/webgl_capture.md`)
- Identical motion math in `scripts/motion.py` and `scripts/webgl/motion.js` (`t = frame_idx / 30.0`, seeded by `episode_slug`).
- Silent per-scene chunks (`render_state.json`), streamed to FFmpeg (`libx264 -preset slow -crf 18 -pix_fmt yuv420p -profile:v high -r 30 -g 60`, bt709), clean shutdown (`stdin.close()` → `stderr.read()` → `wait()==0`), concat via `-c copy`, then single AAC `192k 48kHz` mux (`-movflags +faststart`) via `scripts/concat_mux.py`. Protect `last_known_good.mp4` until Stage 6 passes.

### Stage 6 — Automated Technical & Animation QC (`references/qc_spec.md`)
Run `scripts/qc.py` against final MP4 + `animation_log.json` + `episode_plan.json`: stream/color/frame-count (`±1`), A/V diff `<= 0.10s`, `blackdetect`, `freezedetect`, `ebur128` (`-14 ±1 LU`, `TP <= -1.0`), dead air `<= 0.6s`, safe-zone bounding boxes, deity-safe compliance, overscan `>= 1.07`, contact shadows, SFX offset `<= 0.05s`, cut interval `>= 1.2s`, lip-sync `r >= 0.5`, plus Path A (3 frames) / Path B (6–9 frame contact sheet) inspection. Report strictly under: **Passed / Failed / Not performed / Manually inspected**.

### Stage 7 — MP4-First Delivery (`references/delivery_and_publishing.md`)
Deliver only: (1) QC-verified MP4 (default: one MP4 per language for bilingual, or optional master + companion AAC with YouTube multi-audio caveat), (2) Title (`<= 65` chars, hook in first ~40), (3) Description (2–3 sentences with source citation), (4) `#Shorts` + 5–8 tags, (5) Pinned comment, (6) Honest QC report + YouTube synthetic-content disclosure note. No ZIPs/source unless requested. Optional analytics and asset persistence remain non-blocking.

## Reference & Script Index

| Read / Run When | File |
| :--- | :--- |
| Stage 1 (research, ethics, BGM copyright) | `references/research_and_guardrails.md` |
| Stage 1 & 4 (deity/hero/asura iconography) | `references/mythology_iconography.md` |
| Stage 2 (Hindi/English scripting) | `references/hindi_engine.md` |
| Stage 2 & 3 (plan/state JSON schemas) | `references/episode_plan_schema.md`, `scripts/state.py` |
| Stage 3 (audio, alignment, SFX, mix) | `references/audio_spec.md`, `references/alignment_and_captions.md`, `scripts/audio_analyze.py`, `scripts/align.py`, `scripts/sfx.py`, `scripts/mix.py` |
| Stage 4 (animation bible, rig, palettes, captions) | `references/animation_style.md`, `references/visual_bible.md`, `scripts/captions.py`, `scripts/motion.py` |
| Stage 5 (preflight, WebGL/2.5D render, mux) | `references/webgl_capture.md`, `scripts/preflight.py`, `scripts/render_py25d.py`, `scripts/concat_mux.py`, `scripts/webgl/*` |
| Stage 6 (automated + visual QC) | `references/qc_spec.md`, `scripts/qc.py` |
| Stage 7 (metadata, disclosure, delivery) | `references/delivery_and_publishing.md` |

## Changelog (v2.0.0 → v2.1.0)

- **Added Relay-Hook Chaining (Stage 2):** Mandatory overlapping micro-hooks in the final 1–2s of every scene before the cut (`0–3s` → `3–13s` → `13–25s` → `25–36s` → `36–44s` with `<= 0.35s` hard-cut tail), `40–48s` standalone default, and expanded standalone archetypes.
- **Added Human-Touch & Anti-Slop Cadence (Stages 2–4):** Opinionated storyteller voice (not Wikipedia tone), varied sentence lengths, `0.25–0.35s` pre-twist BGM near-silence drop, and varied Frame-0 framing/palettes across consecutive uploads.
- **Preserved (All v2.0.0 Hard Constraints & 33 Bundled Files):** Voiceover-first hard STOP after Stage 2, Path A/B vs. Preset A/B/C separation, Native Indian Hindi Engine, 3-layer source research, deity-safe gate, deterministic WebGL/Python 2.5D pipeline, 4-status honest QC, and MP4-first delivery.
