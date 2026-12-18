# loggy3-kernel.exe deep map (v0.11.5 candidate)

- Binary: `/tmp/opencode/loggy3_extracted/loggy3-kernel.exe`
- PE32+ x64 console, 10 sections, image base `0x140000000`, entry RVA `0x178960`, .text RVA `0x1000` size `0x188ac8`.
- Rust build markers: `rustc 1.97.1 (8bab26f4f 2026-07-14)`, `x86_64-pc-windows-msvc`, git rev `c60863b0596dd5c719b1db0aef5764013c30ccc7`.
- Source path strings: `kernel/src/preflight.rs`, `kernel/src/platform/windows/tap/mod.rs`, `kernel/src/platform/windows/tap/rawinput.rs`, `kernel/src/platform/windows/tap/touchpad.rs`, `kernel/src/platform/windows/tap/snapshot.rs`, `kernel/src/platform/windows/screen/dxgi.rs`, `kernel/src/platform/windows/screen/h264.rs`, `kernel/src/platform/windows/screen/encoder.rs`, `kernel/src/platform/windows/screen/encoder_diagnostics.rs`, `kernel/src/platform/inventory.rs`.

## 1) Full import summary (by DLL)

| DLL | Count | Notable imports |
|---|---:|---|
| KERNEL32.dll | (large) | CreateFileW, WriteFile, ReadFile, CreateDirectoryW, CreateMutexA, CreateThread, QueryPerformanceCounter/Frequency, QueryUnbiasedInterruptTime, IsDebuggerPresent, IsProcessorFeaturePresent, ProcessIdToSessionId, GetSystemTimePreciseAsFileTime, GetTickCount64, WaitFor* |
| USER32.dll | (large) | GetAsyncKeyState, GetKeyState, GetForegroundWindow, GetRawInputData, GetRawInputDeviceInfoW, GetRawInputDeviceList, RegisterRawInputDevices, RegisterDeviceNotificationW, RegisterPowerSettingNotification, SetWindowsHookExW, UnhookWindowsHookEx, SetWinEventHook, UnhookWinEvent, GetWindowTextW, GetGUIThreadInfo, GetCursorPos/Info, GetDC/GetWindowDC, EnumDisplayMonitors, GetMonitorInfoW, GetDisplayConfigBufferSizes, SystemParametersInfoW, ToUnicodeEx |
| ntdll.dll | small | NtReadFile, NtWriteFile, RtlGetVersion |
| advapi32.dll | small | (registry/token/security imports present) |
| WTSAPI32.dll | small | WTS session notification/query APIs (names present in import table region) |
| dxgi.dll | 1 | CreateDXGIFactory1 |
| d3d11.dll | 1 | D3D11CreateDevice |
| d3dcompiler_47.dll | 1 | D3DCompile |
| HID.DLL | present | HID parsing/capabilities |
| ole32.dll / oleaut32.dll / propsys.dll / shell32.dll / bcrypt.dll / bcryptprimitives.dll | present | COM/propsys/shell/crypto primitives |

(Full import name list saved to `analysis/06_full_app_v0_11_5/imports.json`.)

## 2) Key API callsites (RVA) and disassembly notes

### Hooks / input / foreground / anti-debug / timing
- `SetWindowsHookExW` (IAT RVA 0x1b90d8) callsites: `0x4355c`, `0x4357c`, `0x4592e`, `0x45952` (4x).
  - `0x4355c`/`0x4357c` inside same function (`~0x43540..0x43670`): installs WH_KEYBOARD_LL (`idHook=0xd`, rcx=0xd) and WH_MOUSE_LL (`idHook=0xe`) with same hook proc `rip+0x789f -> 0x14004adf0`, `hMod/dwThreadId=0`. On second failure unhooks first (`UnhookWindowsHookEx` at `0x43588`/`0x43596`); returns sentinel on failure path.
  - Disasm @0x43530-0x435a5:
    - `mov ecx,0xd; xor r8d,r8d; xor r9d,r9d; lea rdx,[rip+0x789f]; call [SetWindowsHookExW]`
    - test/je fail; save hHook; install `ecx=0xe` same proc; on fail unhook prior; else store hook.
- `UnhookWindowsHookEx` (IAT 0x1b9100) callsites: `0x43588`, `0x43596`, `0x45b6b` (3x).
- `SetWinEventHook` (IAT 0x1b90d0) callsites: `0xa0ab4`, `0xa0b05`, `0xa0b4f` (3x).
  - Function around `0xa0a80`: reads 3 event IDs from struct (ebp,ebx,edi), calls `SetWinEventHook(eventMin,eventMax,hmod=0,proc=0x140086850,idProcess=0,idThread=0,dwFlags=0)` three times (out-of-context, WINEVENT_OUTOFCONTEXT==0). Stores handles; on first failure captures GetLastError (`call [0x1b8d58]`). Proc `0x86850` is WinEvent callback.
  - Disasm @0xa0a80-0xa0b10 shows 3 repeated call blocks.
- `UnhookWinEvent` (IAT 0x1b90f8) callsites: `0x47130,0x47142,0x47154,0x47566,0x47578,0x4758a` (6x).
- `RegisterRawInputDevices` (IAT 0x1b90c8) callsites: `0x898ac,0x8c04c,0x8c0dc,0x8c444` (4x).
  - `0x898ac` (`~0x89880+`): builds RAWINPUTDEVICE on stack: `usUsagePage=0x01, usUsage=0x02` (mouse), `dwFlags=0x00002100` (RIDEV_INPUTSINK|RIDEV_DEVNOTIFY), `hwndTarget=rdx arg`; calls `RegisterRawInputDevices(&dev,1,sizeof=0x10)`. On success returns sentinel; on failure formats "Failed to register..." message (string nearby "Failed to register raw precision touchpad input;Failed to register additional raw HID input..." at .rdata 0x1956f?).
  - Disasm @0x89880-0x898fa: `movabs $0x210000020001,%rax; mov %rax,0x20(%rsp); mov %rdx,0x28(%rsp); lea 0x20(%rsp),%rcx; mov $1,%edx; mov $0x10,%r8d; call [RegisterRawInputDevices]`.
- `GetRawInputData` (IAT 0x1b9038) callsites: `0x847f2`, `0x84842` (2x).
  - `0x847f2` (`~0x847b0..`): classic two-call pattern, `uiCommand=0x10000003` (RID_INPUT), `pData=NULL` first to get size (`-0x18(%rbp)`), align size up to 8, alloc, second call fills buffer. Disasm @0x847c0-0x84840 shows both calls with `edx=0x10000003`.
- `GetRawInputDeviceInfoW` (IAT 0x1b9040) callsites: `0x85797,0x899c7,0x8a849,0x8a8a2,0x8aac2,0x8ab22` (6x).
- `GetRawInputDeviceList` (IAT 0x1b9048) callsites: `0x8c181,0x8c297` (2x).
- `GetForegroundWindow` (IAT 0x1b8ff8) callsites: `0x2d967,0x2da3b,0x446a2,0x46528,0x7fabc,0x8697b,0x99423,0x99a9c,0x9cff8` (9x).
  - `0x99423`/`0x99a9c` in window/context tracking region near WinEvent hook setup/callback logic (0x99xxx cluster).
- `GetAsyncKeyState` (IAT 0x1b8fd8) callsites: 11x (`0x76bc2,0x843b7,0x843d6,0x843f5,0x84414,0x84433,0x84452,0x84471,0x84490,0x844af,0x844ce(GetKeyState)` cluster).
  - `0x843b7` cluster (`~0x84390..`): polls VKs `0xA0` (LShift), `0xA1` (RShift), `0xA2` (LCtrl), `0xA3` (RCtrl) ... (continues past window) via `GetAsyncKeyState`; on key down (testw ax,ax; js negative bit) calls helper `0x1400c79e0` to record modifier state. Matches state snapshot strings (`initial_modifier_state`, `modifier_state_changed`).
- `IsDebuggerPresent` (IAT 0x1b8e08) callsite: `0x16d7ef` (1x) in late init/runtime guard area.
- `QueryUnbiasedInterruptTime` (IAT 0x1b8e90) callsites: `0x3a563,0x3b28f,0x3f54b` (3x) (timing/clock-anchor support).

### File/write
- `CreateFileW` (IAT 0x1b8c28): `0x576f0,0x8ad7d,0x1785de,0x178685` (4x).
- `WriteFile` (IAT 0x1b8f68): `0x177755,0x177d5a,0x177da7,0x177f5c,0x17807c,0x1781ee` (6x).
- `NtWriteFile` (IAT 0x1b9148): `0x56f0a` (1x) — async NT write path; sets up IO_STATUS_BLOCK at `-0x10(%rbp)`, calls `NtWriteFile`, handles `STATUS_PENDING (0x103)` by waiting then re-reading status.

### Graphics/capture
- `CreateDXGIFactory1` (IAT 0x1b91e0): `0xac886` (1x) inside large DXGI function `~0xac840..` (desktop duplication/output enumeration path).
  - Disasm @0xac853-0xac8f0: clears out ptr, loads IID `0x140199690`, calls `CreateDXGIFactory1`; on failure formats error via `0x1400a1f10` with string ref `0x14019972f` ("CreateDXGIFactory1" area) and stores error result.
- `D3D11CreateDevice` (IAT 0x1b91f0): no direct `call [rip]`; IAT pointer loaded at `0xacef4` (`mov 0x10c2f5(%rip),%rsi  # 0x1401b91f0`) inside same DXGI/encoder setup function, then used indirectly.
- `D3DCompile` (IAT 0x1b9200): `0xae87d` (1x) (shader compilation for capture path).

## 3) Capture pipeline map (from strings + code)

- **Preflight**: `kernel/src/preflight.rs`; preflight result strings include `windows_version`, `graphics_capture`, `h264_encoder`, `input_hooks`, `monitor`; failure strings `low-level keyboard hook failed to install`, `low-level mouse hook failed to install`; deferred capture preflight string `capture-preflight-deferred`.
- **Screen capture (DXGI duplication)**: `kernel/src/platform/windows/screen/dxgi.rs`.
  - DXGI adapter/output enumeration (`IDXGIAdapter1::GetDesc1`, `IDXGIOutput::GetDesc`, `IDXGIOutput1::DuplicateOutput`, `AcquireNextFrame`, `ReleaseFrame`, `GetFramePointerShape`).
  - Handles rotation, zero-sized dims, monitor-handle mapping, recreation on output change (`recreating IDXGIOutputDuplication`, `querying recreated IDXGIOutput1`).
  - Cursor/pointer shape handling (`cursor rectangle requires a pointer snapshot`, `cursor shape upload returned no shader view`).
- **H.264 / Media Foundation encoder**: `kernel/src/platform/windows/screen/h264.rs`, `encoder.rs`, `encoder_diagnostics.rs`.
  - MF DLL/function resolution strings (`mfplat.dll does not export ...`, `MFStartup/CreateDXGIDeviceManager/CreateDXGISurfaceBuffer/CreateMediaType/CreateSample/CreateAttributes/.../MFTEnumEx/MFShutdown`).
  - Encoder lifecycle: `ProcessInput`, async events/polling, drain, output buffer alignment, PTS fallback, quality/bitrate cap, renegotiation/stream-change, fallback to software (`Evaluated software fallback after GPU input failure`), diagnostics (`encoder-stage-slow`, `encoder-failed`, `encoder-input-failed`, `encoder-quality-cap-not-holding`).
  - D3D11 device used for DXGI interop (`D3D11CreateDevice` pointer loaded at 0xacef4; `CreateDXGISurfaceBuffer` path).
- **Input tap (Windows)**: `kernel/src/platform/windows/tap/mod.rs`, `rawinput.rs`, `touchpad.rs`, `snapshot.rs`.
  - Low-level hooks: keyboard/mouse via SetWindowsHookExW (0x4355c/4357c).
  - Raw input: RegisterRawInputDevices (mouse usage 0x01/0x02, flags 0x2100; plus additional HID/touchpad registrations), GetRawInputData RID_INPUT two-call, GetRawInputDeviceList/Info.
  - Touchpad/HID: `Loggy3TouchpadRawInputWindow`, precision touchpad registration failure strings, HID report/device snapshot, `capture_touchpad_parser`, `hid_contact_count`.
  - WinEvent/context hooks: SetWinEventHook x3 with callback 0x86850 (foreground/window context/change tracking); GetForegroundWindow used widely.
  - Modifier/key state polling: GetAsyncKeyState cluster for modifier keys.
  - Session notifications: `session_locked/session_unlocked`, `session_notification_registration_failed`, WTS/power/device notification imports present.
- **Inventory**: `kernel/src/platform/inventory.rs`, `loggy-process-inventory-v2`, start/limits (`inventory list exceeded 16 MiB`, `inventory exceeded 4 MiB encoded limit`).
- **Display watcher**: `Loggy3DisplayWatchWindow`, display topology/monitor device notification strings.

## 4) Session integrity / heartbeat / overflow semantics

Evidence strings:
- `loggy3-session-integrity-v1` (rdata 0x18bd40)
- `capture_heartbeat` (rdata ~0x19ae4d) with fields `input_queue_depth`, `input_queue_high_water`, `input_queue_dropped`, `periodic`
- Overflow markers: `input_queue_overflow` / "Windows input worker queue overflowed; session is incomplete"; `context_queue_overflow` / "Windows context worker queue overflowed; session is incomplete"
- Session completeness: `session_complete`, `first_drop_capture_sequence`, `last_drop_capture_sequence`
- Status/anchor: `loggy3-windows-capture-status-v1`, `capture_started/capture_stopping/capture_stopped`, `capture_sequence`, `loggy3-windows-clock-anchor-v1` (`get_tick_count_64_ms`, `utc_filetime_100ns`)
- Annotation/state: `loggy3-windows-capture-annotation-v1`, `loggy3-windows-state-v1`, `loggy3-windows-device-snapshot-v1`, `loggy3-windows-settings-v1`, `loggy3-windows-touchpad-annotation-v1`

Interpretation (from strings only, not full decomp):
- Session integrity schema v1 tags sessions; overflow events mark session incomplete and record first/last dropped capture sequence.
- Heartbeat records queue depth/high-water/dropped counters periodically (backpressure observability).
- Clock anchor records QPC/tick/filetime mapping for capture sequencing.

## 5) Notable risk/anti-cheat-relevant surfaces

- User-input observation: LL keyboard/mouse hooks + raw input + raw device enumeration + WinEvent foreground/context hooks + GetAsyncKeyState polling + GetForegroundWindow.
- Anti-debug signal: IsDebuggerPresent imported and called once (0x16d7ef).
- Timing source: QueryUnbiasedInterruptTime used (3 callsites).
- No obvious self-unhook/evasion strings; hook install failures are reported in preflight.

## 6) Files produced

- `analysis/06_full_app_v0_11_5/kernel_deep_map.md` (this file)
- `analysis/06_full_app_v0_11_5/imports.json`
- `analysis/06_full_app_v0_11_5/callsites.json`
