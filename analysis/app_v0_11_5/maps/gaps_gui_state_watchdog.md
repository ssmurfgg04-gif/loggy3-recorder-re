# GUI watchdog + state-transition gaps (static, loggy3-gui.exe)

Binary: `/tmp/opencode/loggy3_extracted/loggy3-gui.exe` (PE32+ x64 GUI, 10 sections, image base 0x140000000, .text 0x140001000 sz 0x00f83d96, .rdata 0x140f85000).

## 1) Watchdog (heartbeat stale -> reload -> give up)

### String anchors / xrefs
- `ui.watchdog_reload_requested` @ 0x1410541a0 (len 28, blob 0x141054170) — LEA xref 0x140903c50 (func cluster 0x140903560..~0x1409055b5).
- `ui.watchdog_reload_failed`    @ 0x141054211 (len 26) — LEA xref 0x1409042cc (same func).
- `ui.watchdog_gave_up`          @ 0x141054249 (len 18) — LEA xref 0x1409047be (same func); also present in telemetry blob 0x140ffc0cc (no RIP-LEA xref found by scan).
- `max_reload_attempts` string   @ 0x141007092 (len 19, .rdata) — present; no RIP-relative LEA/pointer xref found by scan (name anchor only).
- `ui_heartbeat_age_secs`        @ 0x14101335a / 0x1410541e1 — event field key copied at 0x140903fd8/0x140904aa6 (from 0x1410541e1).
- `ui_frame_heartbeat_age_secs`  @ 0x14101336f / 0x1410541f6 — event field key copied at 0x140904082..0x140904094 / 0x140904b?? pattern.
- `last_heartbeat_secs_ago` / `last_frame_heartbeat_secs_ago` @ 0x140ffc098/0x140ffc0af (telemetry blob 0x140ffc060).

### Concrete constants (RVA/VA + value)
- `max_attempts = 3` (payload): 0x140903e9f `mov qword [arg_340h], 0x3` (reload_requested block). Also gave-up block carries attempt count in `reloads` field (r15d, 0x1409048c0..0x1409048d2).
- Attempt-cap guard: 0x140903b45 `cmp $0x2,%edi; jbe 0x140903bc0` (<=2 => reload path; >2 => give-up path). Counter read 0x140903b24 `mov 0x44(%rdi),%edi`.
- Reload decision/increment fn 0x1404a7390: locks +0x30 (0x1404a73b4), checks +0x31 disabled flag (0x1404a73d9), reads +0x34 (0x1404a73e1), `cmp $0x2,%esi; jbe 0x1404a7417` (0x1404a73e4), `inc %esi; mov %esi,0x34(%rdi)` (0x1404a7417..0x1404a7419), returns al=1/edx=attempt on allowed path. => 3 total attempts max.
- `timeout_secs = 20` (payload): 0x140903d61 `mov qword [arg_340h], 0x14` (reload_requested, key "timeout_secs" @ 0x140903d1e..0x140903d32). Same 20 set in gave_up block at 0x140904971 (key at 0x14090492e..0x140904942). (reload_failed block follows same payload pattern after 0x1409042cc.)
- Stale-signal candidates (selected before emit): "javascript" @ 0x141054194 len 0xa (0x140903a76..0x140903a83); "animation_frame" @ 0x141054185 len 0xf (0x140903a94..0x140903aa1); "visibility_report" @ 0x141054174 len 0x11 (0x140903a5d..0x140903a6a).
- Selector 0x1404a6ec0 (called 0x140903a3d): locks +0x50, inspects +0x51/+0x52 and global 0x141586248; returns al. al==2 => "javascript"+flag, al==1 => no-reload branch (0x14090376b), al==0 => visibility/animation by rbx (>0x13 / >=0x14).

### Flow (disasm evidence)
1. **Stale/reload decision** (0x140903a2b..0x140903be0): compute stale_signal + page-visible flag (0x140903ab2 stores cl); lock struct+0x40; read attempts (+0x44); if attempts>2 take gave-up lock (+0x63) path; else call 0x1404a7390 (0x140903bd2) and `test $0x1,%al` (0x140903bd8); on reload, edx carries attempt.
2. **Emit `ui.watchdog_reload_requested`** (0x140903c50): payload fields = deferred, timeout_secs=20, attempt, max_attempts=3, stale_signal, ui_heartbeat_age_secs, ui_frame_heartbeat_age_secs, ui_page_visible. Then calls 0x1402d67f0 (0x140904212) and 0x1403af2d0 (0x140904226); checks `cmp dword [arg_330h], -1` (0x14090422c); non-(-1) continues into failed-event construction.
3. **Emit `ui.watchdog_reload_failed`** (0x1409042cc): "Automatic webview reload failed" (0x14105422a, len 31), payload includes failure/error + stale/heartbeat/page-visible context (same builder pattern).
4. **Emit `ui.watchdog_gave_up`** (0x1409047be): reached when attempts>2 and gave-up flag +0x65 not yet set (0x140903b87 checks, 0x140904713 clears/sets path, 0x14090471e sets byte to 1, 0x140904748 skips if already set). Message "UI heartbeat still stale after repeated reloads; giving up" (0x14105425c, len 58). Payload includes failure, reloads=attempt, timeout_secs=20, stale_signal, heartbeat ages, ui_page_visible.

## 2) Idle threshold constants (confirmed)

- 0x141011d10 (.rdata): f64 = 180.0 (bytes 00 00 00 00 00 80 66 40, u64 0x4066800000000000). Xref 0x1408f927b `movsd xmm0,[rip+0x718a8d]` -> 0x141011d10; 0x1408f9283 `ucomisd %xmm6,%xmm0`; 0x1408f9287 `setbe %cl` (idle_secs >= 180.0 triggers idle path). Function around 0x1408f9240 emits idle-pause events.
- 0x140ff88b8 (.rdata): f64 = 1000.0 (bytes 00 00 00 00 00 40 8f 40, u64 0x408f400000000000). Value confirmed; no RIP-relative movsd/movss xref found by .text scan (may be used differently/non-RIP load).

## 3) State-transition map (key flows, string xref evidence)

### Recording lifecycle
- Start requested: `recording.start_requested` @ 0x14102e260 (msg 0x14102e27e) — LEA 0x14069b93d.
- Start blocked (replay check busy): `recording.start_blocked` @ 0x14102a298, reason `replay_check_busy` @ 0x14102a2e4 — LEAs 0x1406615b0/0x140661f4f/0x140663b26/0x14066407b/0x140665848 ("active Replay Check blocks start").
- Start blocked (still stopping): `recording.start_blocked` @ 0x14102e2b8 — LEAs 0x14069be21/0x14069c462/0x14069c681 ("earlier capture is still stopping").
- Start deferred: `recording.start_deferred` @ 0x14102e600 (string present) — "Start arrived while a spawn was in flight; recorded the intent".
- Preflight: `recording.preflight_succeeded` @ 0x141025442 — LEA 0x14051afcc. `recording.preflight_failed` @ 0x141025428 — LEAs 0x14051afef/0x14051b646. Variant @0x14102e670 "blocked by the environment preflight". `recording.preflight_slow` @ 0x141029f1d present.
- Stop requested: `recording.stop_requested` @ 0x141029fc0 — LEA 0x14065e8d3.
- Finalization incomplete: `recording.finalization_incomplete` @ 0x141029ff4 — LEA 0x14065ed68.
- Restart gave up: `recording.restart_gave_up` @ 0x141029e43 — LEA 0x14065bb85.
- Permission restart: `permissions.restart_requested` / `recording.permission_restart_stop_incomplete` @ 0x14102a55d blob.
- Restart after update requested: `recording.restart_after_update_requested` @ 0x14102a3cf — LEA 0x1406627ea.
- Aborted-exit restart/resume blocked: `recording.restart_after_aborted_exit_requested` / `recording.resume_after_aborted_exit_blocked` @ 0x14102a55d blob.

### Idle pause/resume
- `recording.idle_pause_started` @ 0x141053d42 — LEAs 0x1408fa013/0x1408fab04. Trigger: idle_secs >= 180.0 (0x1408f927b, const 0x141011d10).
- `recording.idle_pause_ended` @ 0x141053da0 — LEAs 0x1408f9460/0x1408fac00 ("Input resumed; recording will restart").

### UI / watchdog
- `ui.ready` @ 0x140ffc109 — LEA 0x1402dff43 ("desktop interface finished initializing").
- Watchdog (0x140903560): stale signal selected (javascript|animation_frame|visibility_report via 0x1404a6ec0) -> if reload allowed by 0x1404a7390 (counter +0x34, max 3) emit `ui.watchdog_reload_requested` (timeout_secs=20, attempt,max_attempts=3, heartbeat ages) -> reload attempt 0x1403af2d0 -> on failure emit `ui.watchdog_reload_failed`; if attempts>2 emit `ui.watchdog_gave_up` once (+0x65 guard).

### Gates (screen_recording / input_monitoring / replay_accessibility)
- `screen_recording`: 0x140ffc076 (telemetry blob), 0x141028850 (gate name), 0x141028e88 (status field).
- `input_monitoring`: 0x140ffc086, 0x141028860, 0x141028e98.
- `replay_accessibility` / `replay_accessibility_required` / `all_granted`: 0x141028ea8/0x141028ebc in status blob 0x141028da0; LEAs 0x1406722d1 (field) / 0x1406722fe (required) in 0x140672xxx cluster. Replay-check active also blocks recording start (`replay_check_busy`).

### Compact transition summary
- UI: init -> ui.ready. Heartbeat stale => watchdog reload_requested (20s timeout, 3 attempts max) -> reload_failed or success; exhausted => gave_up.
- Recording: start_requested -> {blocked replay_check_busy | blocked still_stopping | deferred spawn-in-flight | preflight_failed} else preflight_succeeded -> active/ready. stop_requested -> finalizing -> stopped or finalization_incomplete.
- Idle: active -> idle>=180s => idle_pause_started -> input => idle_pause_ended/restart.
- Restart paths: permission restart_requested, restart_after_update_requested, aborted-exit restart/resume-blocked, restart_gave_up; gates: screen_recording/input_monitoring/replay_accessibility(+required) must be satisfied.
