# ALVR Quest 3S Controller-Free Hand Tracking

Using **Meta Quest 3S** in **ALVR + SteamVR** completely **without physical controllers**—replacing Touch controllers with hand-skeleton tracking, gesture-based inputs, and virtual thumbstick locomotion.

Locked baseline: **ALVR `v21.0.0-dev17+nightly.2026.12.11`** (`alvr-org/ALVR@a9abb6cbe2fa48fc60d2a76f21e8ac7c250ee73a`).

---

## Project Goal
Enable comfortable, reliable **controller-free PCVR** (SteamVR Home, VRChat, etc.) on Meta Quest 3S using only hand tracking:
1. **Diagnostics & Telemetry** — Dual-checkpoint JSONL/UDP telemetry tap (`alvr_phase1b_telemetry.patch`) to inspect raw Quest 3S hand skeletons, gesture math, button mapping, and OpenVR egress.
2. **Working Controller Emulation** — Verified SteamVR + VRChat configuration so hand gestures drive emulated Quest 2 Touch inputs (`trigger`, `grip`, `A/B/X/Y`, and `thumbstick`).
3. **Upcoming Improvements** — Built-in **auto-calibration** for neutral thumb center, separate X/Y joystick ranges, and ergonomic single-hand walk + click gestures.

---

## Key Diagnostic Findings (Phase 1 & 2)
Through live Quest 3S telemetry (`alvr_hand_debug.jsonl`) and `alvr_server_openvr` inspection:
- **Hand Tracking Interaction must be enabled** (`headset.controllers.hand_tracking_interaction.enabled = true`); otherwise `alvr_server_core` skips 100% of gesture processing.
- **SteamVR Input 2.0 must be OFF when emulating Touch controllers** (`hand_skeleton.enabled = true`, `hand_skeleton.steamvr_input_2_0 = false`). When `steamvr_input_2_0` is `true`, ALVR routes poses only to separate hand-tracker devices, leaving `left_controller` / `right_controller` with `poseIsValid = false`, which causes `Controller::SetButton()` in `Controller.cpp` to drop all button and thumbstick updates.
- **Virtual Joystick Tuning:** Default `joystick_range = 1.0` (1 cm) causes fist gestures to constantly leave the `joystick_contact` bubble (`3x range`). Increasing `joystick_range` to `2.0–3.0` and lowering `joystick_deadzone` to `15–20%` (plus tuning `joystick_offset_vertical`) makes virtual thumbstick movement responsive.

---

## Recommended ALVR Settings (No Code Changes Required)
In **ALVR Dashboard → Settings → Headset → Controllers**:
- **Tracked:** `ON`
- **Hand skeleton:** `ON`
  - **SteamVR Input 2.0:** `OFF` (lights up emulated Touch controllers in SteamVR)
- **Hand tracking interaction:** `ON`
  - **Joystick range:** `2.0` – `3.0`
  - **Joystick deadzone:** `15.0` – `20.0`
  - **Joystick offset vertical:** Adjust in SteamVR *Test Controller* so your relaxed thumb on a closed fist sits centered vertically.

---

## Repository Contents
- [`alvr_quest3s_hand_calibration.patch`](./alvr_quest3s_hand_calibration.patch) — Cumulative patch adding **Hand Joystick Auto-Calibration** (guided 2-phase calibration via Dashboard **Debug** tab, separate `joystick_range_vertical` for forward/backward scaling, and real-time `session.json` auto-save) + Phase 1B dual-checkpoint telemetry.
- [`alvr_phase1b_telemetry.patch`](./alvr_phase1b_telemetry.patch) — Original Phase 1B dual-checkpoint Rust telemetry tap (JSONL + `127.0.0.1:9999` UDP) for `alvr_server_core` and `alvr_server_openvr`.
- [`downloads/alvr_client_android.apk`](./downloads/alvr_client_android.apk) — Lockstep ALVR Nightly Android client APK (`v21.0.0-dev17+nightly.2026.12.11`, SHA-256 `3d1d48bf946d7e54dc0ab7ec6c17b1761578263f4422e50018fcc6add72938d1`).
- [`PROMPT_FOR_ANTIGRAVITY_WINDOWS.md`](./PROMPT_FOR_ANTIGRAVITY_WINDOWS.md) — Windows build & Phase 1C/2 setup guide.

---

## Hand Joystick & Gesture Per-Action Calibration (Included in `alvr_quest3s_hand_calibration.patch`)
1. Open **ALVR Dashboard → Debug** tab while connected in SteamVR (with **Hand skeleton: ON**, **SteamVR Input 2.0: OFF**, **Hand tracking interaction: ON**).
2. Click any individual action button under **Left Hand** or **Right Hand**:
   - **Joystick:** `Neutral Fist (joystick center)`, `Thumb Forward (+Y)`, `Thumb Backward (-Y)`, `Thumb Left (-X)`, `Thumb Right (+X)`
   - **Gestures:** `Open Hand (rest thresholds)`, `Index Pinch`, `Middle Pinch`, `Ring Pinch`, `Little Pinch`, `Fist / Grip Curl`
3. Listen for the **audible cues**:
   - **3 short countdown beeps** (1 second apart)
   - **High START beep** → hold or perform the pose for **2.5 seconds**
   - **Double END beep** on success (or a low tone if too few samples were seen)
4. Calibrated values are saved per-hand (`left_hand_calibration` / `right_hand_calibration`) directly into `session.json` and applied live without restarting SteamVR.

---

## Windows Build & Setup
1. Sideload the lockstep APK onto Quest 3S:
   ```cmd
   adb install -r downloads\alvr_client_android.apk
   ```
2. Clone ALVR at commit `a9abb6cbe2fa48fc60d2a76f21e8ac7c250ee73a` with submodules and apply the patch:
   ```cmd
   git clone https://github.com/alvr-org/ALVR.git ALVR
   git -C ALVR checkout a9abb6cbe2fa48fc60d2a76f21e8ac7c250ee73a
   git -C ALVR submodule update --init --recursive
   git -C ALVR apply ..\alvr_phase1b_telemetry.patch
   ```
3. Build the Windows streamer:
   ```cmd
   cd ALVR
   cargo xtask prepare-deps --platform windows --ci
   cargo xtask build-streamer --release
   ```
4. Launch `ALVR\build\alvr_streamer_windows\ALVR Dashboard.exe` (optionally with `set ALVR_HAND_DEBUG_LOG=...`) and register `ALVR\build\alvr_streamer_windows` under **Installation**.
