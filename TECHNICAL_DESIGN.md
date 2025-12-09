# Rhythm Tennis — Technical Design Sheet (Working Title)

## 1. Overview
Rhythm Tennis is a mobile rhythm-sports game that blends camera-based motion tracking with beat-synced gameplay. Players perform tennis-swing gestures to strike incoming virtual balls in time with music. Gameplay patterns are generated from imported `.mp3` tracks so each song yields a unique level.

- **Platforms:** Android / iOS
- **Core tech:** On-device camera motion recognition + audio beat analysis
- **Privacy:** Offline-first; no motion data leaves the device

## 2. Core Gameplay
- **Primary action:** Player executes a tennis-swing gesture to hit virtual balls.
- **Timing window:** Hit judgments — Perfect / Good / Early / Late / Miss.
- **Ball types:** Drive, slice (directional), lob (high arc), smash (fast).
- **Pattern generation:** Beat-aligned ball spawns derived from BPM and song structure.
- **Difficulty scaling:** Higher ball frequency, shorter reaction windows, and broader gesture variety at higher levels.

### Difficulty presets
| Mode   | Ball Count | Timing Window | Gesture Variety                  |
|--------|------------|---------------|----------------------------------|
| Easy   | Low        | Large         | Drive only                       |
| Medium | Medium     | Medium        | Drive + Slice                    |
| Hard   | High       | Small         | Drive + Slice + Lob              |
| Expert | Very High  | Very Small    | Drive + Slice + Lob + Smash      |

### Gameplay rules
- **Hit window targets:** `Perfect ±40ms`, `Good ±80ms`, `Early/Late ±130ms`, beyond is `Miss`.
- **Ball spawn cadence:** 1–2 beats apart on Easy/Medium; 0.5–1 beat on Hard/Expert.
- **Fail conditions:** No hard fail; missed streaks reduce combo and trigger visible coaching tips.
- **Accessibility:** Optional auto-calibration reduces difficulty if the user repeatedly misses within ±150ms.

## 3. Input & Motion Detection
- **Pose estimation:** MediaPipe, BlazePose, or MoveNet to detect skeletal landmarks.
- **Gesture classification:** ML model trained on labeled tennis-swing samples (drive, slice angles, lob, smash). Temporal smoothing reduces jitter and false positives.
- **Hit validation:**
  - Arm velocity vector and directionality vs. expected gesture.
  - Timing alignment of the swing peak with the ball contact point.
  - Optional distance calibration using estimated body size.
- **Camera options:** Front or rear camera; tripod/stand mode supported.

### Pose pipeline details
1. Capture at 30–60 FPS; resize to 256–320px longest edge for efficiency.
2. Run pose estimation; drop detections below a confidence floor (e.g., 0.4) and request user recentering.
3. Smooth keypoints with a short moving window (3–5 frames) before feeding the classifier.
4. Gesture classifier outputs probabilities per class; accept highest class when `p > 0.6` and rising velocity.
5. Apply a 150–200ms debounce so a single swing is not counted twice.

### Device safety and comfort
- Warn when head or hips leave a central bounding box; fade gameplay when visibility is poor.
- Tripod mode assumes a fixed camera; auto-disables stabilization filters.
- Night/low-light hint suggests higher ISO or flashlight when detection confidence is low.

## 4. Audio Processing & Beat Mapping
- **Input:** User-imported local `.mp3` file.
- **Beat analysis pipeline:**
  1. BPM extraction (FFT peak detection or established audio BPM library).
  2. Beat grid and downbeat detection.
  3. Event clustering using volume envelope and transients.
  4. Convert beat positions to ball spawn timestamps.
- **Level generation:** Difficulty rules map beat density to ball frequency and gesture mix.

### Audio implementation details
- Target latency: decode + analysis under 2s for a 3–4 minute track on mid-range devices.
- Cache beat grids per song (device file hash as key); reuse on replay to avoid re-analysis.
- Normalize loudness to -14 LUFS to reduce perceived timing drift.
- Stretch timing grid if BPM confidence < 0.6: run a secondary tempo estimator and average.
- Map energy spikes to smashes; alternating beats to slices; filler beats to drives/lobs based on difficulty.

## 5. Game Loop
1. User selects song and difficulty.
2. Perform beat mapping and generate the ball timeline.
3. During play:
   - Spawn balls toward the hit zone based on the timeline.
   - Run motion tracking to validate swings in real time.
   - Update scoring and combo meters with millisecond precision.
4. Show results, ranks, rewards, and cosmetic unlock progress.

### Runtime sequence
- **Pre-play:**
  - Request camera/mic permissions; show framing guide.
  - Load or compute beat map; pre-buffer first 5s of audio.
  - Generate ball schedule (spawn time, lane/height, gesture type) with seed for determinism.
- **Play:**
  - Start audio and spawn loop in sync using engine clock; adjust with audio DSP clock drift correction every 10s.
  - Pose pipeline runs each frame; gesture events matched to the nearest scheduled hit.
  - Feedback HUD shows judgment, combo, stamina (if used), and coaching prompts.
- **Post-play:** Persist score, performance rank, and unlock progress locally.

## 6. UI / UX
- **Key screens:** Home menu, song import/library, difficulty selection, gameplay arena, results/scoreboard.
- **Gameplay view:** Live camera feed with AR overlays: ball trajectories, hit zone marker, gesture icons (direction arrows, slice angles, smash indicator), combo multiplier, and feedback text. UI remains minimal to preserve real-world visibility.

### UX details
- Color-coded judgments (Perfect gold, Good green, Early blue, Late purple, Miss red) with vibration patterns.
- Optional left-handed mode mirrors trajectories and gesture prompts.
- Session summary highlights strongest/weakest timings and offers a “Retry same song” CTA.

## 7. Scoring & Progression
- **Accuracy score:** Based on timing error in milliseconds.
- **Combo system:** Consecutive hits increase a multiplier; breaking the combo resets it.
- **Performance rank:** Grades S → D summarizing accuracy and consistency.
- **Unlockables:** Cosmetic racket skins and visual effects; optional calorie estimation derived from motion intensity.

### Scoring model
- `Perfect: +100`, `Good: +70`, `Early/Late: +40`, `Miss: 0`.
- Combo multiplier: starts at 1.0, +0.1 per Perfect, caps at 3.0; drops to 1.0 on Miss.
- Streak bonuses every 20 Perfects add +500 points.
- Accuracy grade thresholds: `S ≥ 95%`, `A ≥ 88%`, `B ≥ 78%`, `C ≥ 65%`, `D < 65%`.

## 8. Performance Constraints
- **Motion tracking latency:** ≤ 50 ms.
- **Audio sync tolerance:** ±10 ms for beat alignment.
- **Frame rate:** Target 30–60 FPS on mid-range devices.
- **Battery/thermal:** Adaptive camera quality and ML model scaling.

### Optimization levers
- Dynamically lower camera resolution on thermal throttle events.
- Prefer GPU delegates for pose models on Android; fallback to CPU when thermals rise.
- Throttle beat visualizations (particles/trails) when GPU frame time exceeds 12ms.

## 9. Safety & Play Space
- On-screen boundary warning when the player leaves camera view.
- Recommended play distance suggested based on detected body size.
- Tripod/stand mode for stationary device use.

### Safeguards
- Stop spawning balls if face is not detected for >1s; prompt the user to return to frame.
- Privacy-first: all pose data processed locally; no network calls during gameplay.
- Provide setup tips: clear space of 2m radius; avoid backlighting.

## 10. Proposed Tech Stack
- **Game engine:** Unity or Unreal with mobile-optimized rendering.
- **Motion AI:** MediaPipe / MoveNet / custom TensorFlow Lite gesture model.
- **Audio BPM analysis:** Essentia, BeatRoot, or custom DSP pipeline.
- **Mobile:** Android (Java/Kotlin), iOS (Swift).
- **Rendering:** AR-style overlays via engine UI layer.

## 11. Open Questions / Next Steps
- Finalize the gesture training dataset and labeling approach.
- Determine latency budgets per platform and test on representative mid-range devices.
- Evaluate on-device model sizes vs. thermal/battery impact.
- Prototype beat-to-pattern mapping heuristics for each difficulty.
- Define telemetry format for optional local performance logs (no network usage).
