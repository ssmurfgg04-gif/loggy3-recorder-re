# Addendum: Loggy3 Full App (v0.11.5) — Activity Detection / Anti-Cheat Analysis

> **Status:** Addendum to Mausam5055's original Loggy3 bootstrap-stager RE (this repo). Original work analyzed `logi3.exe` / `latest.exe` (bootstrap stager, v0.10.5 config). This addendum analyzes the **actual shipped recorder app** (v0.11.5) — the part that contains the activity-detection / anti-cheat logic the stager merely installs.
>
> **Scope / honesty:** static analysis only (PE metadata, strings, imports, Rust panic-path module map, targeted disassembly). No Ghidra/headless decompiler and no dynamic execution on this machine. Claims below are labeled by evidence type.

## 1. Sample (official, downloaded)

Source: official Tauri updater manifest (same trust chain documented in original work).

- Manifest: `https://loggy3.com/windows/latest.json` (version `0.11.5`, 2026-12-17 build timestamps)
- Installer (x64): `https://loggy3.com/windows/0.11.5/Loggy3-x86_64-223f5f026b3d16062c3fee04baa3f3781c184020123d5ba4cc974792017b3c3f-setup.exe`

| Artifact | SHA-256 |
|---|---|
| `Loggy3-x86_64-...-setup.exe` (NSIS installer) | `223f5f026b3d16062c3fee04baa3f3781c184020123d5ba4cc974792017b3c3f` |
| `loggy3-gui.exe` (PE32+ GUI, x86-64, 23.5 MB) | `b0c6da9baf3edf61bce29acd852e5f46487f904391af3781b217d427a8977923` |
| `loggy3-kernel.exe` (PE32+ console, x86-64, 2.1 MB) | `7d4395ea5439cf6da5b1cce2610483877f8f35faa2b1c9ca9481d9a3d5a1b7f2` |
| `replay_windows.exe` (PE32+ console, x86-64, 1.3 MB) | `f1ed19b57c11ca75fc9c728b622aceff03fa91a0b61a20a9af8de6f314141c62` |

Notes: NSIS installer extracts the three binaries + icons. Tauri product `Loggy3`, identifier `com.loggy3.recorder` (from original bootstrap config). Upstream latest moved from v0.10.5 (original) to v0.11.5.

## 2. Component map (evidence: PE metadata + embedded Rust source paths)

### 2.1 GUI orchestrator (`loggy3-gui.exe`, Tauri/Rust backend)
Recovered module paths (`gui/src-tauri/src/...`): `lib.rs`, `kernel.rs`, `gates.rs`, `monitors.rs`, `sessions.rs`, `uploader.rs`, `reminder.rs`, `updater.rs`, `platform.rs`, `tray.rs`, `diag/{mod,export}.rs`, `auth/{mod,agreement,email,legal,verification,rate_tier}.rs`, `auth/identity/{mod,account_status,account_access}.rs`, `telemetry/{mod,clock,hardware,privacy}.rs`.

Role (inferred from strings/imports): session lifecycle, permission gates, idle/watchdog policy, account/identity/rate gating, upload, updater, diagnostics.

### 2.2 Capture kernel (`loggy3-kernel.exe`)
Recovered module paths (`kernel/src/...`): `session.rs`, `events/mod.rs`, `preflight.rs`, `video.rs`, `diag.rs`, `platform/inventory.rs`, `platform/windows/{inventory,system}.rs`, `platform/windows/screen{.rs,/dxgi.rs,/pipeline.rs,/encoder.rs,/encoder_diagnostics.rs,/h264.rs}`, `platform/windows/tap{ /mod.rs,/rawinput.rs,/touchpad.rs,/snapshot.rs }`.

Role: the actual evidence collector — screen capture + input capture + foreground/process context + session integrity/heartbeats.

### 2.3 Replay (`replay_windows.exe`)
Shares session-integrity marker strings (`loggy3-session-integrity-v1`); used by "Replay Check" flow (GUI strings: `start/stop_replay_check_recording`, `replay_check_status`, `replay_check_busy`).

## 3. Activity-detection / anti-cheat logic (core findings)

> Terminology: this is a **work-activity recorder** (earnings-for-activity). Its "anti-cheat" is evidence-of-activity / anti-idle / session-integrity, not a game anti-cheat driver.

### 3.1 Kernel — what counts as activity evidence (capture layer)

**Input capture (high-signal):**
- Imports: `SetWindowsHookExW` (low-level hooks), `GetRawInputData`/`GetRawInputDeviceInfoW`/`GetRawInputDeviceList` (Raw Input), `SetWinEventHook`, `GetAsyncKeyState`, `GetForegroundWindow`, `QueryUnbiasedInterruptTime`.
- Strings: "Failed to install low-level keyboard hook / mouse hook" (`session_start`); raw keyboard/mouse/precision-touchpad/HID registration (`RIDI_DEVICEINFO ...`, "Failed to register raw mouse/keyboard/precision touchpad/additional raw HID input"); touchpad scroll + canonical signs (`touch-derived-scroll-canonical-signs-v1`); keyboard layout/input-source change tracking (`keyboard_layout_changed`, `loggy3-windows-state-v1`, modifier/pressed-VK provenance via `get_async_key_state`).
- Meaning: kernel records *real* input-device signals (hooks + Raw Input + HID/touchpad), not just a "is user active" boolean. This is stronger than GetLastInputInfo-only idle checks.

**Foreground/context capture:**
- `is_current_foreground`, `window_class_name`, `loggy3-windows-context-v1` (foreground thread/process/window), context worker/queue; `System Idle Process` filtered in process inventory.

**Screen capture (visual evidence):**
- DXGI/DDA + D3D11 capture pipeline, H264 encoder, cursor capture, HDR/wide-color handling, monitor topology/display-change tracking. "session_start" / capture readiness / "screen capture did not produce an initial frame within 30 seconds" / "input capture stopped before screen capture became ready".

**Session integrity & health (anti-tamper-of-evidence / completeness):**
- `loggy3-session-integrity-v1` (kernel + replay).
- Capture/session lifecycle: `capture_started/stopping/stopped`, `session_start/stop/finalized`, clock anchor `loggy3-windows-clock-anchor-v1`, capture-status/annotation snapshots.
- Drop detection: `input_queue_overflow` / "Windows input worker queue overflowed; session is incomplete", `context_queue_overflow`; `capture_heartbeat`; dropped-event diagnostics.
- Finalization: completion marker/footer required (`Session finalization did not complete before the deadline`, "Incomplete session stream was finalized without a completion marker").

### 3.2 GUI — idle decision, gating, and enforcement (policy layer)

**Idle detection/enforcement:**
- Import: `GetLastInputInfo` (GUI). (Also has `GetForegroundWindow/GetAsyncKeyState/GetRawInputData`.)
- Events (verbatim strings): `recording.idle_pause_started` — **"Idle threshold reached; pausing recording"**; `recording.idle_pause_ended` — **"Input resumed; recording will restart"**; `recording.idle_spawn_stopped` — "Recorder finished starting after idle pause; stopping it".
- State: `paused_for_idle`, `resume_pending`, `wants_to_record`, `duration_seconds`; phases include `idle`, `starting`, `stopping`, `recovering`, `stopped`, `preflight`.
- Power-aware: `screens_did_sleep` / `screens_did_wake` ("Windows reports that the console display turned off/on"), power watcher ready/error.

**Watchdog / liveness (anti-stall / anti-silent-failure):**
- `app.heartbeat` "Loggy3 is running"; UI heartbeats `ui_frame_heartbeat` / `ui_heartbeat`.
- `ui.watchdog_reload_requested` "UI heartbeat stale; reloading webview" (+ ages), `ui.watchdog_gave_up` "UI heartbeat still stale after repeated reloads; giving up".
- Recorder/kernel health surfaced: `last_frame_heartbeat_secs_ago`, `last_heartbeat_secs_ago`, `session_bytes_60s`, `consecutive_failures`, `watchdog_gave_up`, `recording.kernel_exited`, `recording.restart_gave_up`.

**Permission / environment gates:**
- `GatesState` (`gui/src-tauri/src/gates.rs`): `screen_recording`, `input_monitoring`, `replay_accessibility`/`replay_accessibility_required`, `all_granted`, reapproval flow, `pending-permission.json`, "Requested recording permissions..." / "still denied after restart".
- Replay Check gated/blocks recording start (`replay_check_busy`, "Finish the Replay Check...").

**Account / server-side eligibility gates (anti-fraud/abuse enforcement):**
- Ban/identity/terms/rate: "Your account has been banned for a violation of the Terms of Service..." (uploads-to-date paid out, can no longer record); "Could not verify account access..."; "Complete identity verification before starting a recording"; hourly-rate-changed / rate-not-loaded pauses/blocks start; sign-out/ban cleanup stops recording/replay-check.

### 3.3 Anti-debug / tamper signals (lightweight)

- `IsDebuggerPresent` imported by **kernel and replay** (not observed in GUI imports by name). (Static evidence: import table; dynamic behavior not confirmed.)
- `loggy3-session-integrity-v1` across kernel+replay; structured diagnostics/telemetry.
- Updater endpoint tamper message retained in GUI (consistent with signed update chain).

## 4. Assessment (defender / RE)

- **What it actually is:** a Tauri/Rust screen+input recorder with idle-pausing and session-integrity telemetry — consistent with "prove you were active/working for payout" (Loggy3 branding/strings), not a stealth malware implant. (Original report's brand-confusion note still applies.)
- **Anti-cheat strength (client-side):** moderate for casual idle-farming (GetLastInputInfo idle pause + real input hooks + screen capture + integrity/heartbeats). Weak against a determined local attacker: no kernel driver, anti-debug appears limited to `IsDebuggerPresent`, and activity can potentially be simulated at input layer / environment can be virtualized — but session integrity + raw-input + screen capture raise the bar above simple "mouse jiggler" (the ecosystem of third-party guard/bot repos confirms this pressure).
- **Privacy/risk:** by design captures screen, keystroke/input metadata, foreground window context, device inventory — sensitive telemetry; review data-handling/uploader endpoints before trusting on a personal machine.

## 5. Repro / artifacts in this repo

- `analysis/app_v0_11_5/evidence/` — hashes, manifest pointer, key import/string extracts, kernel module-path map.
- Original stager RE remains under `analysis/00_triage/`, `analysis/decompilation/`, `analysis/docs/01-05`.

*Addendum by: reverse-engineering follow-up (static, evidence-backed) — credit & thanks to Mausam5055 for the original stager RE structure/conventions.*