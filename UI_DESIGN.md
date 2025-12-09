# Rhythm Tennis — UI Design Guide

This guide defines the UI flows, layouts, and interaction patterns for Rhythm Tennis across Android and iOS. It focuses on clarity during motion-intensive play and fast onboarding for beat-mapped sessions.

## 1. Visual Identity
- **Palette:** Dark neutral base (`#0B0F14`), accent neon lime for success (`#A0FF4F`), amber for Perfect (`#FFCB2E`), cyan for Good (`#38E1FF`), magenta for Early/Late (`#E86BFF`), red for Miss (`#FF4D6D`).
- **Typography:** Rounded geometric sans (e.g., Inter/Manrope). Use semi-bold for headings, medium for body, mono-spaced for timing readouts.
- **Iconography:** Simple line icons for gestures (drive arrow, slice angle, lob arc, smash burst). Icons must remain legible on live camera backgrounds.
- **Depth:** Use subtle drop-shadows and translucent cards (80–90% opacity) to separate UI from the camera feed without obscuring player view.

## 2. Global Components
- **Primary CTA button:** Pill shape with gradient accent; minimum 48dp height; left icon optional.
- **Toolbar:** Top-left back button, top-right overflow (settings/help). Avoid bottom nav to keep lower area clear for feet tracking.
- **Status chips:** Small pills for BPM, latency, and camera confidence; appear on setup and in debug overlay.
- **Dialog style:** Rounded corners, backdrop blur; one primary and one secondary action maximum.

## 3. Screen Flows
### 3.1 Home
- Hero card with “Play a Song” CTA.
- Secondary tiles: “Library”, “Quick Calibrate”, “Settings”.
- Rotating featured tips (e.g., play-space safety, best lighting).

### 3.2 Song Import & Library
- **Import flow:** File picker for `.mp3` → progress card showing analysis steps (hashing, BPM, beat grid) with determinate progress bar.
- **Library list:** Sorted by last played; each row shows song title, artist, BPM badge, difficulty last played, and best rank.
- **Empty state:** Illustrated prompt with “Import your first track”.
- Swipe left reveals actions: Play, Delete, Details.

### 3.3 Difficulty Selection
- Grid of difficulty cards (Easy/Medium/Hard/Expert) showing ball cadence, timing window size, and gesture set.
- “Adaptive” toggle: auto-tunes difficulty if early/late error exceeds ±150ms consistently.
- Preview mini-chart of beat density for the chosen song.

### 3.4 Calibration
- Fullscreen camera with bounding box overlay; prompts user to center head/hips.
- Live confidence meter; guidance text updates (“Too dark”, “Too close”, “Step back”).
- Optional tripod mode toggle and left-handed mode switch.
- Test swing prompt: capture and visualize velocity vector to confirm gesture detection.

### 3.5 Gameplay Arena
- Live camera background.
- **Hit zone:** Central arc or ring indicating strike timing; pulses on beat.
- **Incoming balls:** Color-coded trails per gesture type; lane markers when multiple trajectories are active.
- **Judgment toast:** Appears near hit zone with color-coded label and haptic pattern.
- **Combo meter:** Upper center; shows multiplier and streak progress toward bonus.
- **Stamina/effort bar (optional):** Lower-left showing motion intensity.
- **Pause button:** Upper-right; pauses audio and spawning with a short fade to avoid abrupt cuts.

### 3.6 Pause Menu
- Resume, Restart Song, Change Difficulty, Settings.
- Shows live stats (accuracy %, combo, elapsed time) and current song info.

### 3.7 Results
- Score, rank, accuracy breakdown (Perfect/Good/Early/Late/Miss counts).
- Timeline heatmap highlighting early vs. late clusters.
- Unlock progression and cosmetics earned.
- CTAs: Retry, Next Difficulty, Share (image summary), Return Home.

## 4. HUD Behavior & Feedback
- **Timing feedback:** Color-coded judgments + short text; avoid long phrases during play.
- **Haptics:** Light tap for Good, double-tap for Perfect, soft buzz for Miss. Respect OS haptic intensity settings.
- **Audio cues:** Optional metronome intro (2 bars) before first spawn; subtle whoosh on ball travel; muted during low-confidence tracking.
- **Coaching prompts:** Surface only when misses cluster (e.g., “Swing earlier”) and auto-hide after 3 successes.

## 5. Accessibility & Comfort
- **High-contrast mode:** Darkened camera overlay plus thicker outlines for balls and hit zone.
- **Text scaling:** Support OS font scaling up to 120% without clipping CTAs.
- **Colorblind aids:** Shape-coded gestures (triangle slice, square drive, circle lob, star smash) with unique trail patterns.
- **Motion reduction:** Option to reduce particle trails and screen shake.
- **Audio description:** Read out judgments and combo milestones when voice feedback is enabled.

## 6. States & Edge Cases
- **Low confidence:** Dim hit zone and pause spawns after 1s; show “Recenter” banner with quick retry.
- **Backgrounding:** Auto-pause with countdown on resume to re-sync timing.
- **Network-offline:** No change to play; only affects optional sharing.
- **Storage full during import:** Prompt to free space; keep analysis cache capped (e.g., 500MB).

## 7. Telemetry & Debug UI (Local Only)
- Toggleable overlay showing pose FPS, model latency, audio drift (ms), and active gesture probabilities.
- Record short clips (5s) with overlay for local QA; no auto-upload.

## 8. Implementation Notes
- Prefer UI layouts built with engine-native UI (Unity UI Toolkit / Unreal UMG) for performance.
- Anchor HUD elements to safe areas; reserve bottom 20% for feet tracking and avoid persistent controls there.
- Use object pooling for ball visuals and judgment toasts to reduce allocations.
- Allow theme variants (dark/light) but default to dark for clarity on camera feed.
