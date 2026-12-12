# Hand-Off Prompt for Antigravity (Windows Build & Phase 2 Diagnostics)

You are taking over a custom **ALVR hand-tracking diagnostics project** for **Meta Quest 3S (controller-free mode)** on **Windows**.
Phase 1A (nightly lockstep + APK) and Phase 1B (dual-checkpoint Rust telemetry tap) were already completed on Linux and are included in this package. Your job is to **clone ALVR on Windows, apply the included Phase 1B patch, compile the Windows PC streamer, and guide the user through capturing the live Quest 3S telemetry log** (then analyze it in Phase 2 when the user returns the log).

---

## Included Files in This Package
- `PROMPT_FOR_ANTIGRAVITY_WINDOWS.md` — this handoff prompt
- `alvr_phase1b_telemetry.patch` — Phase 1B dual-checkpoint telemetry tap (pure std Rust; 7 files)
- `downloads/alvr_client_android.apk` — ALVR Nightly `v21.0.0-dev17+nightly.2026.12.11` APK (23,106,723 bytes, SHA-256 `3d1d48bf946d7e54dc0ab7ec6c17b1761578263f4422e50018fcc6add72938d1`)

---

## Guardrails (Non-Negotiable)
- **Strict Version Lockstep:** Use exact commit `a9abb6cbe2fa48fc60d2a76f21e8ac7c250ee73a` (matching `v21.0.0-dev17+nightly.2026.12.11` and `downloads/alvr_client_android.apk`).
- **Zero Protocol Breakage:** DO NOT edit `alvr/client_openxr`, `alvr/client_core`, or wire structs in `alvr/packets`.
- **Stop After Phase 1C Build:** Do NOT change gesture math, thresholds, or input mapping behavior yet. Wait for the user's live Quest 3S `alvr_hand_debug.jsonl` log first.

---

## Context & What the Patch Already Instruments
**Symptom:** ALVR overlay shows hand bones in headset and SteamVR lobby shows tracked hands, but standard gestures fail while erratic movements trigger snap-turn or a tool wand.
**Hypothesis:** Hand-tracking fields, skeleton joints, or controller-emulation button paths are either missing on arrival from Quest 3S or dropped/mangled between `alvr_server_core` and `alvr_server_openvr`.

The patch adds `alvr/server_core/src/hand_debug.rs` (non-blocking `sync_channel(2048)` + background thread writing JSONL to `ALVR_HAND_DEBUG_LOG`, defaulting to `./alvr_hand_debug.jsonl`, plus non-blocking UDP broadcast on `127.0.0.1:9999`, 5 Hz continuous throttling, immediate discrete transitions, and clean `shutdown()` in `shutdown_driver`) and instruments:
1. **Checkpoint 1 (Raw Ingress):** `alvr/server_core/src/connection.rs` and `alvr/server_core/src/tracking/mod.rs` — `hand_skeletons` (`Some`/`None`), valid non-zero joint counts, timestamp deltas, `device_motions` IDs, raw client buttons, active interaction profiles, and gesture-gating skips.
2. **Checkpoint 2 (Post-Gesture & SteamVR Egress):** `alvr/server_core/src/hand_gestures.rs`, `alvr/server_core/src/input_mapping.rs`, and `alvr/server_openvr/src/lib.rs` — pinch distances/curls/joystick at 5 Hz, discrete gesture transitions, emitted virtual buttons, `unmapped_path` / `mapping_type_mismatch` flags, and `SetTracking`/`SetButton` egress to SteamVR.

---

## Your Tasks (Windows Execution)

### Step 1: Verify APK & Clone ALVR at Exact Commit
1. Verify `downloads/alvr_client_android.apk` exists and matches SHA-256 `3d1d48bf946d7e54dc0ab7ec6c17b1761578263f4422e50018fcc6add72938d1` (`Get-FileHash downloads\alvr_client_android.apk -Algorithm SHA256`).
2. Clone ALVR with submodules and check out the exact commit:
   ```powershell
   git clone https://github.com/alvr-org/ALVR.git ALVR
   git -C ALVR checkout a9abb6cbe2fa48fc60d2a76f21e8ac7c250ee73a
   git -C ALVR submodule update --init --recursive
   ```
3. Apply the Phase 1B telemetry patch and verify `alvr/client_openxr`, `alvr/client_core`, and `alvr/packets` are untouched:
   ```powershell
   git -C ALVR apply --check ..\alvr_phase1b_telemetry.patch
   git -C ALVR apply ..\alvr_phase1b_telemetry.patch
   git -C ALVR status --short
   ```

### Step 2: Check Windows Build Prerequisites & Compile Streamer
1. Check that `rustup` / `cargo` (toolchain `1.100` per `ALVR/rust-toolchain.toml`), Visual Studio C++ Build Tools (MSVC `cl.exe` + Windows SDK), `cmake`, `clang`/`libclang` (LLVM), and `pkg-config` (`pkgconfiglite`) are available. If any prerequisite is missing, tell the user clearly what to install (or run `choco` if appropriate).
2. Prepare Windows streamer dependencies and build **only** the PC streamer in release mode:
   ```powershell
   cd ALVR
   cargo xtask prepare-deps --platform windows
   cargo xtask build-streamer --release
   ```
   *(Note: `prepare-deps --platform windows` invokes `choco install` unless `--skip-admin-priv` is passed. If the user already has `zip`, `unzip`, `llvm`, `pkgconfiglite`, `cmake` installed, pass `--skip-admin-priv`.)*
3. Verify the compiled Windows artifacts exist under `ALVR\build\alvr_streamer_windows\` (e.g., `ALVR Dashboard.exe` and `bin\win64\driver_alvr_server.dll`).

### Step 3: Hand Back to User for Live Capture
Provide the user with:
1. Exact sideload command:
   ```powershell
   adb install -r downloads\alvr_client_android.apk
   ```
2. Exact PowerShell command to launch the custom streamer with `ALVR_HAND_DEBUG_LOG` pointing to `<workspace>\alvr_hand_debug.jsonl` (so `vrserver.exe` writes to a known path regardless of SteamVR's working directory), plus reminding them to register the custom driver folder in ALVR Dashboard → Installation.
3. The 10-second SteamVR test sequence (0–2s neutral open hands, 2–4s left/right index pinch, 4–6s middle/ring/pinky pinch, 6–8s fist/curl, 8–10s movement that triggers the unwanted snap-turn/tool wand), then close SteamVR/ALVR and share `alvr_hand_debug.jsonl` for **Phase 2**.
