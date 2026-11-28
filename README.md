# Binaural Lab

**Created:** 2026-11-27 · **v2:** 2026-11-28 · **Tool:** Claude Opus 5.5 (v2 merges ideas from a Gemini build of the same prompt) · **File:** `index.html` (single file, no dependencies, offline-first)

## Purpose
A binaural beat generator with a personal, categorised preset library and a **simulated brain view**: an experiment in turning "frequency apps" into a tool you tune, own, and can later connect to a Muse EEG headband.

## What it does
- **Two tones, one per ear:** Left = carrier − beat/2, Right = carrier + beat/2. The difference is the perceived beat.
- **Beat control:** 0.5–50 Hz at 2-decimal precision (7.83 Hz works). Use the ±0.1 / 0.5 / 1 / 5 stepper, type the value, or use the slider.
- **Sound:** carrier 80–500 Hz, volume (perceptual curve, capped), mute, pink/brown noise layer with a crossfaded loop, and a session timer with a 3 s fade-out.
- **Library:** 18 starter presets in 8 categories (Meditation, Focus, Narrow Focus, Relax, Sleep, Energize, Reduce Overthinking, Detachment), plus your own saved presets and favourites. You can filter by category, and deleting has an Undo. Data is kept in `localStorage`.
- **Backup:** download, copy, import or paste the library as JSON. This also imports Gemini "Binaural Studio" backups and Binaural Lab v1 data.
- **Brain view (SIMULATED):** five band layers (delta→gamma) plus the raw sum, band-share meters, and blink artifacts. Optional steering moves the beat toward a target band every 10 s and skips any window that contains an artifact. The simulated source is designed so a real Muse feed (Web Bluetooth, Chrome) can replace it later.
- **Other:** sticky mini-player, Space key to play/pause, and light and dark themes.

## Caveats
- Headphones are required.
- The brain view is invented data, and it assumes the beat pulls activity toward its band. That assumption is the claim a real headband would test `[contested]`.
- The band labels are conventions. Evidence for brainwave entrainment is mixed `[contested]`. Unverified strings are marked `data-verify="pending"`.
- Keep the volume low and don't use it while driving. If you have a seizure history, check with a doctor first.

## Prompts
> v1: Create a binaural 4hz frequency generator with volume control and binaural frequency stepper and save with custom name for replaying. sort of library of frequency for different purposes like mediation category, focus, narrow focus, let's experiment with this.

> v2: "lets see how it comes up." Go-ahead for the merge: Gemini's layout and presets, plus typed entry, a true-scale envelope, 44px targets, caveats, and a simulated EEG brain view with steering.
