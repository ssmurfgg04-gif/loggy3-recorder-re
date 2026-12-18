# GUI gaps (loggy3-gui.exe, PE32+ x64, image_base 0x140000000)

Scope: close 5 gaps (idle threshold, GetAsyncKeyState, heartbeat/watchdog timing, CreateProcessW callsite, recording state machine). Timeboxed; static PE+objdump evidence.

## 1) Idle threshold (numeric) + all 4 idle callsites

PE mapping (verified): .text VA 0x1000 raw 0x400 size 0xf84e2e; .rdata VA 0xf85000 raw 0xf84a00. RVA->fileoff = rva-VA+raw.

Constants (rdata):
- RVA 0xff88b8 (fileoff 0xff7ab8) = double `1000.0` (raw `0000000000408f40`) — ms->sec divisor.
- RVA 0x1011d10 (fileoff 0x1010f10) = double `180.0` (raw `0000000000806640`) — idle threshold seconds.

Helper `sub_1404bcc00` (0x4bcc00, fileoff 0x4bc000):
- `call [rip+0xd7ea45]` -> IAT 0x123b660 = `user32!GetLastInputInfo` (LASTINPUTINFO.cbSize set to 8).
- `call [rip+0xd7e653]` -> IAT 0x123b278 = `kernel32!GetTickCount`.
- `idle_secs = (GetTickCount() - lastInputInfo.dwTime) / 1000.0` (`divsd xmm0,[0x140ff88b8]`).
- `ucomisd xmm0,[0x141011d10]; setae bl` => returns 1 when idle >= 180.0s (3 minutes). On GetLastInputInfo failure calls 0x1400010c0 and returns input arg (ebx).

4 GetLastInputInfo/GetTickCount idle callsites (all paired):
1. **RVA 0x2dce82/0x2dce8c** (func ~0x2dce50): computes idle_secs using divisor 1000.0 (divsd at 0x2dce9d); stores/logs value (no 180.0 threshold compare in window). Idle-seconds metric/log path.
2. **RVA 0x4bcc15/0x4bcc1f** inside helper 0x4bcc00 (above): compares to 180.0 (`ucomisd` at 0x4bcc36). **Callsite of helper:** RVA 0x130a77 (`call 0x4bcc00`; result in bl passed onward as arg, `mov %bl,0x20(%rsp)` before call 0x14662400) — idle gate.
3. **RVA 0x666166/0x666170** (func 0x666150): computes idle_secs, divides by 1000.0 (0x66617f), stores double at `[rsi+8]` and returns; on failure returns error string (`"failed..."`). No 180.0 threshold compare. Idle-seconds getter helper. Callsite: RVA 0x4be113.
4. **RVA 0x8f8e51/0x8f8e5b** (inline block ~0x8f8e45): computes idle_secs into xmm6 (`divsd 0x6ffa44(%rip),%xmm6` at 0x8f8e6c). Compares against 180.0 multiple times: `ucomisd xmm6,[0x141011d10]` at 0x8f8f6b (sets flag/branches), 0x8f921a (jb/jne gate), and loads 180.0 at 0x8f927b (`movsd xmm0,[0x141011d10]; ucomisd %xmm6,%xmm0; setbe`). Builds telemetry field `"idle_secs"` (bytes at 0x8f92d7 = `0x6365735f656c6469` + 's', len 9) and logs idle seconds (calls 0x140f38e40 to format double). This is the main inline idle-state transition/logging path.

Conclusion: idle threshold is **180.0 seconds** (3 min), measured via GetLastInputInfo/GetTickCount delta / 1000.0.

## 2) GetAsyncKeyState (imported, no direct FF15 callsite)

IAT: 0x123b608 = `user32!GetAsyncKeyState` (also nearby 0x123b648 = `user32!GetKeyState`).

No `FF15` indirect call to 0x123b608 in .text. Indirect pattern found at RVA 0xad1bde:
- `mov r14,[rip+0x769a23]` -> loads GetAsyncKeyState ptr (0x1523b608) into r14.
- `mov r15,[rip+0x769a5c]` -> loads GetKeyState ptr (0x1523b648) into r15.
- Loop edi=0..0xFF: `call *%r14` (GetAsyncKeyState(vk)); `shr $0xf,%ebx; shl $0x7,%bl` stores key-down bit7 in table `[rbp+0x380+i]`. For keys in 0x90..0x92 range and 0x14 (toggle-key cases), calls `*%r15` (GetKeyState) and ORs bit0. Copies 256-byte table (0x100 bytes) then passes to processing (calls 0x14f4dc80 / 0x14ad3fd0 / 0x14ad0fe0).

Evidence: objdump @ VA 0x14ad1bde shows `4c 8b 35 23 9a 76 00` then `call *%r14` loop.

## 3) Heartbeat/watchdog timing (strings/constants)

String cluster (rdata RVA ~0x10541a1..): `ui.watchdog_reload_requested` "UI heartbeat stale; reloading webview" + `ui_heartbeat_age_secs` + `ui_frame_heartbeat_age_secs`; `ui.watchdog_reload_failed` "Automatic webview reload failed"; `ui.watchdog_gave_up` "UI heartbeat still stale after repeated reloads; giving upreload does not fix a ...". 
Command/name strings near 0xff2178: `ui_frame_heartbeat`, `beat`, `ui_heartbeat` (and `last_heartbeat_secs_ago`, `last_frame_heartbeat_secs_ago`, `watchdog_gave_up` in gate/status cluster at 0xffc076). 
Other related: `max_reload_attempts` (fileoff 0x1006296), `ui.manual_reload_succeeded/failed` (0x102868e cluster), `ui.webview2_process_failed` / `ui.webview2_recovery_reload_failed` (0xfece49).

Timing numerics: no explicit ms/sec constants recovered in this timebox (no direct LEA/xref to those string RVAs found; strings likely referenced via struct tables/indirect slices). Evidence is string-level only for watchdog reload/give-up behavior.

## 4) CreateProcessW callsite (RVA 0x7ad33)

IAT 0x123b080 = `kernel32!CreateProcessW`. Direct call: RVA 0x7ad33 (`ff 15 47 03 1c 01`).

Immediate context (0x7acdd..0x7ae15): builds STARTUPINFO (cb=0x68 path) / uses existing startupinfo ptr; sets creation flags with `0x00080000` (`or $0x80000,%r8d`, EXTENDED_STARTUPINFO_PRESENT) plus stored flags; args: rcx=lpApplicationName `[rbp+0x548]`, rdx=lpCommandLine `[rbp+0x458]`, r8=r9=0, stack [rsp+0x20]=inherit/flag `[rbp+0x3f4]`, [rsp+0x28]=dwCreationFlags, [rsp+0x30]=r15 (env), [rsp+0x38]=r9 (cwd), [rsp+0x40]=lpStartupInfo, [rsp+0x48]=lpProcessInformation (`lea [rbp+0x430]`). On success copies PROCESS_INFORMATION (0x40 bytes) to output struct and closes handles via imported CloseHandle-like ptr (`call *%rsi`, IAT 0x123b028) for hProcess/hThread/other handles; on failure jumps to error path.

Assessment: this is a **generic process-spawn wrapper** (parameterized app/cmdline/env/cwd/startupinfo). Binary contains `loggy3-kernel.exe` (rdata 0x1029cb0 / RVA 0x102a9b0 area: `readycapture_start_failedloggy3-kernel.exe`) and `replay_windows` strings; wrapper itself is not hardcoded to one of them in the visible window, but it is the plausible spawn primitive used for helper processes (kernel/replay/updater) depending on caller.

## 5) Recording state machine (strings/gates/transitions)

Gate/status strings: `screen_recording`, `input_monitoring`, `replay_accessibility` (cluster 0x1028850 / 0xffc076: `sessions_dir_availablescreen_recordinginput_monitoringui...watchdog_gave_up...`).

Key phase/transition strings (rdata ~0x10290f2+):
- Preflight/start: `"recording transition failed:"`, `"Failed to run kernel preflight:"`, `"kernel preflight produced no report (exit ...)` (0x1029532), `"Failed to start recording process:"`, `"Failed to read recorder status:"`, `recording.preflight_slow` "kernel preflight still running" (0x1029f1d), `"kernel preflight wait failed:"` (0x1029fa0), `"Recorder exited before its capture pipelines were ready ("` (0x102a210), `"Recorder did not become ready within 30 seconds"` (0x102a24e), `readycapture_start_failedloggy3-kernel.exe` (0x1029cb0).
- Start blocked/gates: `recording.start_blocked` "Recording start was blocked by an active Replay Check" / `replay_check_busy` "Finish the Replay Check recording or playback first;" (0x102a298). Also blocked reasons: `signed_out`, `update_installing`, `account_banned` (0x102a34c+).
- Stop/finalize: `recording.stop_requested` "Recording stop was requested" (0x1029fc0), `recording.finalization_incomplete` "The recorder did not stop cleanlyRecording stopped before it could finish c..." (0x1029ff0), `"Recording is still stopping; keep ..."` (0x102a080), `recording.stop_resume_cancel_failed` / "Recording was stopped, but its update resume marker could not be cancelled" (0x1029bd? / 0x1028e48).
- Restart/recovery: `"Recorder failed and will restart after backoff:"` / `recording.kernel_retry_scheduled` `deferred` (0x1029d48), `"Recording stopped after "` + `" consecutive failures ("` (0x1029da4), `"Gave up restarting the recorder:"` + `consecutive_failures` + `recording.restart_gave_up` (0x1029e0b), `recording.kernel_job_assignment_failed` "AssignProcessToJobObject failed..." (0x1029e5f), `recording.kernel_recycle_completed` (0x1029140 region).
- Update/exit/resume: `recording.restart_after_update` (0x102a3ee), `recording.restart_after_aborted_exit_requested` / `recording.resume_after_aborted_exit_blocked` (0x102a55d), `recording.app_exit_stop_started` "The app is exiting and will stop the recorder" (0x102aaa3+).

Summary (inferred from strings): phases/gates include **starting/preflight/ready/recording/stopping/stopped/recovering** with gates `screen_recording`, `input_monitoring`, `replay_accessibility` (+ watchdog/heartbeat health). Start path: preflight kernel -> spawn kernel (`loggy3-kernel.exe`) -> wait ready (30s timeout) -> recording; failures schedule retry/backoff, give up after consecutive failures. Stop path: stop requested -> finalization; can be blocked by replay_check/update_installing/signed_out/banned; app exit triggers recorder stop.

## Open / not fully closed
- Heartbeat/watchdog numeric intervals/reload-attempt count not recovered (only strings found; no code xrefs resolved in timebox).
- CreateProcessW wrapper callers not traced to specific kernel/replay/updater command lines (would need xref/caller walk).
- Full state-transition graph not reconstructed (string evidence only; no CFG walk).
