# loggy3-gui.exe v0.11.5 deep map (PE32+ x64, base 0x140000000)

## Scope / method
- Target: `/tmp/opencode/loggy3_extracted/loggy3-gui.exe` (PE32+ GUI x86-64, 10 sections, .text RVA 0x1000 size 0xF83D96, .rdata 0xF85000).
- Imports parsed via `objdump -p` (22 DLLs, 421 imports). IAT RVAs taken from import table (vma column).
- Callsites found by scanning `.text` for `FF 15/25` rip-relative displacements to selected IAT slot VAs. Disassembly via `objdump -d -M intel`.
- Strings via `strings -n 6` (ASCII) and `strings -el` (UTF-16LE) for clustering.

## Import summary (by DLL) — security/activity relevant highlighted
- **kernel32.dll (core):** process/thread: `CreateProcessW` (0x123b080), `OpenProcess`, `CreateThread`, `TerminateProcess`, `ExitProcess`, `GetCurrentProcess/Id`, `GetExitCodeProcess`, `WaitForSingleObject/Ex`, `AssignProcessToJobObject` (seen in strings context). Debug/error: `IsDebuggerPresent` (0x123b2f8), `OutputDebugStringA/W` (0x123b368/0x123b370), `SetUnhandledExceptionFilter`, `UnhandledExceptionFilter`, `AddVectoredExceptionHandler`. Time: `GetTickCount` (0x123b278), `QueryPerformanceCounter` (0x123b380), `QueryPerformanceFrequency`, `GetSystemTimeAsFileTime` (0x123b260), `GetSystemTimePreciseAsFileTime`. File/mem/pipe: `CreateFileW/ReadFile/WriteFile/DeviceIoControl/CreateIoCompletionPort/CreateNamedPipeW/MapViewOfFile`. No `GetTickCount64`, no `QueryUnbiasedInterruptTime`.
- **user32.dll:** input/foreground: `GetLastInputInfo` (0x123b660), `GetAsyncKeyState` (0x123b608, imported), `GetForegroundWindow` (0x123b638), `GetCursorPos` (0x123b628), `GetRawInputData` (0x123b6a0), `RegisterRawInputDevices` (0x123b7f0), `GetKeyState/GetKeyboardState/GetKeyboardLayout`. No `SetWindowsHookEx*` hook APIs. Also `AllowSetForegroundWindow/SetForegroundWindow`.
- **advapi32.dll:** `Reg*`, `EventRegister/EventWriteTransfer` (ETW/telemetry), `ImpersonateAnonymousToken/RevertToSelf`, `SystemFunction036` (RtlGenRandom).
- **bcrypt.dll / bcryptprimitives.dll:** `BCryptGenRandom`, `ProcessPrng` (crypto RNG).
- **crypt32.dll:** cert store/chain/verify APIs (`CertGetCertificateChain`, `CertVerifyCertificateChainPolicy`, etc.) — TLS/cert validation.
- **secur32.dll:** SSPI (`AcquireCredentialsHandleA`, `InitializeSecurityContextW`, `EncryptMessage/DecryptMessage`) — TLS/auth.
- **ws2_32.dll + ntdll.dll:** sockets (`WSA*`, connect/send/recv) and NT file/pipe (`NtCreateFile/NtReadFile/NtWriteFile/NtDeviceIoControlFile`); `RtlGetVersion`. No `NtQueryInformationProcess/NtQuerySystemInformation`.
- **shell32/ole32/dwmapi/combase/imm32/gdi32/powrprof/winrt:** desktop/UI plumbing, drag-drop, DWM, power notifications, WinRT activation. No `WinVerifyTrust` import.

## Key API callsites (disassembly evidence)

### Idle detection (GetLastInputInfo + GetTickCount paired, 4 sites)
Common pattern: `LASTINPUTINFO.cbSize=8`; `GetLastInputInfo`; on fail fallback; on success `idle_ms = GetTickCount() - lii.dwTime`; `idle_secs = idle_ms / 1000.0` (divsd by const at 0x140ff88b8). Uses 32-bit `GetTickCount` (wrap-risk after ~49.7d) — no 64-bit/unbiased variants imported.

1. **RVA 0x2dce82 / 0x2dce8c** (`gui_dis_key.txt` idle_2dce82): builds metric name `"idle_secs"` (len 9) into struct, calls `GetLastInputInfo`, computes idle secs, stores into telemetry struct; on fail calls 0x1400010c0. Calls 0x140701ac0 then on error logs via 0x140f50880 (format refs 0x140ffc048/0x140ffbaa0/0x140ffba80). Evidence: literal `idle_secs` constructed at 0x1402dce42..0x1402dce4f.
2. **RVA 0x4bcc15 / 0x4bcc1f** (`gui_dis_idle2.txt`): compact bool helper. Sets `cbSize=8` at `[rsp+0x28]`, calls GetLastInputInfo; if zero returns input bool (error path calls 0x1400010c0). Else computes idle secs and compares `ucomisd xmm0, [0x141011d10]` (threshold constant); returns `setae` (idle >= threshold). Signature-like: `bool is_idle_enough(bool default)`.
3. **RVA 0x666166 / 0x666170** (`gui_dis_key.txt` idle_666166): returns struct `{i64 tag, f64 idle_secs}` in caller-provided ptr. Success: tag = -1, secs at +8. Failure: allocates 17-byte error string (0x1406661a1 mov ecx,0x17) and goes to panic/log path (0x140001080/0x140f503fb).
4. **RVA 0x8f8e51 / 0x8f8e5b** (`gui_dis_key.txt` idle_8f8e51): inside larger monitor/tick function holding locks (lock cmpxchg at 0x1408f8eb7, shared state at rdi+0x128). Clears/sets status flags at `+0x130/+0x132`, computes idle secs into xmm6 (0.0 on fail), stores into monitored state (`mov QWORD PTR [rdi+0xd0],2`, sets word 0x130=0x101). Indicates periodic idle sampling for session/recording monitor.

### Foreground/focus gate
- **GetForegroundWindow RVA 0x3a3f95** (`gui_dis_key.txt` fg_3a3f95): function takes `(state*, hwnd candidate)`; locks state (+0x10 spin/cmpxchg), reads flags at `state+0x1bc`, unlocks, calls GetForegroundWindow, compares to candidate (`cmp rsi,rax; sete al`). Decision uses mask `0x2002` and bit 13 (`shr edi,0xd; and 1; xor dil,al`); on specific match calls `0x1407476c0` (same region as raw-input code) then returns. Suggests "target window is foreground" gating for capture/input handling.

### Raw input capture (keyboard+mouse)
- **GetRawInputData RVA 0x74780c**: wrapper allocates 0x30-byte buffer, calls `GetRawInputData(hRawInput, RID_INPUT=0x10000003, buf, &size=0x30, header=0x18)`. On success copies 48 bytes into caller struct and returns 1; else 0.
- **RegisterRawInputDevices RVA 0x747907**: registers 2 RAWINPUTDEVICE entries (usage page 0x01, usages 0x02 mouse and 0x06 keyboard; `dwFlags` selected by mode arg: 0x2000 / 0x2100 / 0x1; hwnd target passed in rcx). Calls `RegisterRawInputDevices(&devices, 2, 0x10)`. On failure reads last error (0x1406f89c0) and logs via 0x1403b51f0.

### Debug / process / timing
- **IsDebuggerPresent RVA 0xf3c28f**: in CRT/security routine also calling `RtlVirtualUnwind` (0x123b3e0), `SetUnhandledExceptionFilter` (0x123b448), `UnhandledExceptionFilter` (0x123b480), and `__security_check_cookie` (0x140f413e0). On suspicious state calls 0x140f41020 (fast-fail path). Looks like CRT init/exception guard, not custom anti-cheat.
- **CreateProcessW RVA 0x7ad33**: generic process spawn helper building STARTUPINFO/PROCESS_INFORMATION; on success copies proc info, closes handles via `CloseHandle` (IAT 0x123b028, called through rsi). Likely used to launch kernel/helper processes.
- **QueryPerformanceCounter RVA 0x72ad0, 0xf4a8ed** (2 sites) and `GetSystemTimeAsFileTime` (0xf4a8be) present for timing; not anti-sleep hook evasion evidence by itself.
- **GetAsyncKeyState imported (0x123b608) but no direct FF15/25 callsites found** in .text scan (may be dead import or indirect reference pattern not caught).

## Rust module / string clustering (state machine clues)

### Embedded module/type paths (high confidence)
- `loggy3_gui_lib::gates::GatesState` (Mutex/Arc) — gate state container.
- `loggy3_gui_lib::kernel::RecorderState` (Mutex/Arc) — recorder/kernel state.
- `loggy3_gui_lib::sessions::ReplayCheckState` (Mutex/Arc) — replay-check state.
- `loggy3_gui_lib::monitors::UiHeartbeat` (Arc) — UI heartbeat monitor.
- JS/frontend modules: `/modules/auth.js`, `/modules/identity.js`, `/modules/rates.js`, `/modules/recording.js`, `/modules/recording-consent.js`, `/modules/replay-check.js`, `/modules/sessions.js`, `/modules/sessions-telemetry.js`, `/modules/onboarding-telemetry.js`.
- Tauri source marker: `gui/src-tauri/src/lib.rs`.

### Tauri commands / events (heartbeat blob evidence)
`open_permission_settings`, `ui_frame_heartbeat`, `ui_heartbeat`, `log_sessions_display_snapshot`, `log_onboarding_event`, `log_ui_error`, `read_log`, `log_game_event`, `accept_terms_and_privacy` (tokenId/legal_page_url), `stop_replay_check_recording`, `replay_check_status`, `replay_session`, `delete_session`, `list_sessions_detailed`, `get_recording_status`, `stop_recording`, `sessions_revision`.

### Recording / monitor / watchdog state machine (evidence-backed)
- **Recording phases (strings):** `starting`, `preflight` ("kernel does not support preflight"), `idle`, `stopping`, `recovering`, `stopped` (+ active/recording implied by module names).
- **Health/monitor:** `ui_frame_heartbeat`, `ui_heartbeat`, `last_heartbeat_secs_ago`, `last_frame_heartbeat_secs_ago`, `ui_heartbeat_age_secs`, `ui_frame_heartbeat_age_secs`, `recording.health_summary`, `session_bytes_60s`, `consecutive_failures`.
- **Watchdog actions:** `ui.watchdog_reload_requested` "UI heartbeat stale; reloading webview"; `ui.watchdog_reload_failed`; `ui.watchdog_gave_up` "UI heartbeat still stale after repeated reloads; giving up" ("reload does not fix a frontend that throws during startup").
- **Kernel/recording control:** `recording.restart_gave_up`; `recording.kernel_job_assignment_failed` "AssignProcessToJobObject failed; relying on the kernel's parent watchdog"; `sessions_dir_available`, `screen_recording`, `input_monitoring` permission/state flags.
- **Idle pause/resume signals:** `idle_secs`, `idle_pause` (also garbled tokens `hileIdle`/`WhileIdle`, `paused_f*`/`for_idle`) — consistent with idle-threshold gating seen in disassembly.
- **Telemetry/uploader:** `telemetry rejected_batches`, `sessions-telemetry`, `onboarding-telemetry`, `uploader` token present. `recordingstorage.recordings_volume_restored`.

### Gates/auth/identity/rate/replay (partial, string-level)
- `GatesState` exists (Rust type). String fragments show `get_rate`, `rateTier`, `rateHist`, `identity`, `auth-key`, `is_banned` (`t_banned` fragment), `replay_g`/`replay_s`/`replay_check`, `sessions_revision`.
- Supports a gate pipeline around auth/identity/rate/ban + replay-check before/during session recording; exact transition graph not fully recoverable from strings alone in this pass.

## Anti-tamper / integrity notes
- **Updater integrity (Tauri built-in):** `"The update signature..." / "The configured updater endpoint must use a secure protocol..." / "The endpoint response may have been tampered with to force installing a different release."` (ASCII strings near updater/semver code). Context: updater signature/version enforcement (`requireSignedVersion`, semver compare) — not game anti-cheat.
- **No `session-integrity` string found** in ASCII/UTF-16LE scans. "Endpoint tamper" only appears in updater context above.
- **Binary tamper/debug signals present but limited:** `IsDebuggerPresent` used in CRT security path (not custom anti-debug loop); no WinVerifyTrust import; no process-enumeration/snapshot APIs imported; cert-chain verification APIs present (likely TLS).

## Open questions / limits
- Did not recover full gate state machine transitions (needs deeper xref around `GatesState` methods).
- GetAsyncKeyState imported but no direct FF15/25 callsite found by scan; could be dead import or indirect reference pattern not caught.
- No hook APIs (`SetWindowsHookEx`) / no `GetTickCount64` / no `QueryUnbiasedInterruptTime` imported; idle relies on `GetLastInputInfo`+`GetTickCount`.
- Timeboxed; focused on requested APIs/strings.
