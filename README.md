# Loggy3 Reverse Engineering (stager + full app)

Static reverse-engineering notes for **Loggy3** (`com.loggy3.recorder`), a Tauri/Rust Windows "work activity recorder" that captures screen/input to prove active work time.

> **Credit / base work:** the stager analysis is originally by [Mausam5055/Loggy3-Reverse-Engineered](https://github.com/Mausam5055/Loggy3-Reverse-Engineered) (bootstrap stager `logi3.exe` / `latest.exe`). This repo keeps that work and adds a deeper full-app addendum (v0.11.5 GUI/kernel/replay), focused on activity-detection / anti-cheat / session-integrity.

## What’s here

### 1) Original stager RE (v0.10.5 bootstrap) — by Mausam5055
- Docs: [`analysis/stager_v0_10_5/docs/`](analysis/stager_v0_10_5/docs/)
- Reconstructed Rust (stager): [`analysis/stager_v0_10_5/decompilation/`](analysis/stager_v0_10_5/decompilation/)
- Triage/scripts: [`analysis/stager_v0_10_5/triage/`](analysis/stager_v0_10_5/triage/)
- Binary: [`latest.exe`](latest.exe)

### 2) Full app addendum (v0.11.5) — this repo
- Main report: [`analysis/app_v0_11_5/docs/06_full_app_activity_anticheat.md`](analysis/app_v0_11_5/docs/06_full_app_activity_anticheat.md)
- Deep maps: [`analysis/app_v0_11_5/maps/`](analysis/app_v0_11_5/maps/) (`gui_deep_map.md`, `kernel_deep_map.md`, `replay_deep_map.md`, `deep_map.md`, gap-closure notes)
- Evidence: [`analysis/app_v0_11_5/evidence/`](analysis/app_v0_11_5/evidence/) (hashes, manifest source, key imports, filtered strings, callsites)

## Key findings (full app, static)

- **Not a game anti-cheat; it’s an activity evidence/anti-idle recorder.** Kernel captures real input + screen + foreground context; GUI enforces idle pause/gates; server gates account/rate/ban.
- **Idle detection (GUI):** `GetLastInputInfo` + `GetTickCount` delta -> `idle_secs` (`/1000.0`), compared against **180.0s (3 min)** threshold; emits `recording.idle_pause_started` / `recording.idle_pause_ended`, toggles `paused_for_idle` / `resume_pending`.
- **Kernel capture:** `WH_KEYBOARD_LL` + `WH_MOUSE_LL` hooks, Raw Input devices (mouse/keyboard/touchpad/HID), `GetRawInputData`, foreground/window context, `GetAsyncKeyState` modifier polling, DXGI/D3D11 + H264 screen capture pipeline.
- **Integrity/health:** `loggy3-session-integrity-v1`, capture heartbeat, queue-overflow => session incomplete, completion marker/footer, watchdog/UI heartbeat reload.
- **Anti-debug (lightweight):** `IsDebuggerPresent` in kernel and replay (not a strong anti-RE barrier).
- **Replay check:** decrypt/replay verifier (`replay_windows.exe`) validates LOGCRYPT/session blocks+footer; GUI can run replay_check (gated).

## Samples (official manifest, v0.11.5)

- `https://loggy3.com/windows/latest.json`
- x64: `Loggy3-x86_64-223f5f026b3d16062c3fee04baa3f3781c184020123d5ba4cc974792017b3c3f-setup.exe`

See hashes in [`analysis/app_v0_11_5/evidence/hashes.txt`](analysis/app_v0_11_5/evidence/hashes.txt).

## Scope / honesty

Static analysis only (strings/imports/Rust path leaks/objdump disassembly/IAT xrefs). No dynamic execution, no full decompiler/symbol recovery. Where a value/flow was inferred, evidence is cited (RVA/string/file).