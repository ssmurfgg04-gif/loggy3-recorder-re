# Kernel gaps (loggy3-kernel.exe, PE32+ x64, image_base 0x140000000)

Scope: static string/xref/disasm evidence only (objdump+python). Timeboxed.

## 1) IsDebuggerPresent gate (RVA 0x16d7ef)

- **Function** `0x14016d6cc..0x14016d844` (prologue at 0x16d6cc; epilogue/ret 0x16d844). Args: `ecx=reportCode` (saved ebx), `edx=exceptionCode` (esi), `r8d=flags` (edi).
- `0x16d701: cmp ecx,-1; je 0x16d70b; call 0x140171960` — if reportCode != -1, calls flag-clear stub (see below).
- Zeroes two context areas via `memset` `0x14017c6a0`: 0x98 bytes @rsp+0x70, 0x4d0 bytes @rbp+0x10.
- Captures/unwinds context: `RtlCaptureContext` (IAT 0x1401b8eb0) @0x16d760; `RtlLookupFunctionEntry` (IAT 0x1401b8eb8) @0x16d778 on captured RIP (`[rbp+0x108]`); `RtlVirtualUnwind` (IAT 0x1401b8ed0) @0x16d7b6.
- Stores `exceptionCode` (esi) to `[rsp+0x70]` (0x16d7d5) and `flags` (edi) to `[rsp+0x74]` (0x16d7eb).
- **Debugger gate** @0x16d7ef: `call [KERNEL32!IsDebuggerPresent]` (IAT 0x1401b8e08); result -> edi. `SetUnhandledExceptionFilter(NULL)` (IAT 0x1401b8f10) @0x16d7f9. `UnhandledExceptionFilter(&rsp+0x58)` (IAT 0x1401b8f38) @0x16d804.
- Decision (0x16d80a..0x16d819): `jne skip` if UnhandledExceptionFilter != 0; `jne skip` if IsDebuggerPresent != 0; `cmp ebx,-1; je skip`; else `mov ecx,ebx; call 0x140171960`.
- **0x140171960 ("abort"/flag stub, RVA 0x171960):** `mov DWORD PTR [rip+0x85016],0` => clears global `0x1401f6980` (.data, RVA 0x1f6980) then `ret`. Not a process terminate; a report-enabled/once flag clear.
- **Caller/context** `0x14016d684`: checks `IsProcessorFeaturePresent(0x17=PF_FASTFAIL_AVAILABLE)` (IAT 0x1401b8e10). If available: `int 0x29` (fastfail). Else: calls `0x16d6cc(ecx=2, edx=0xC0000417 /*STATUS_INVALID_CRUNTIME_PARAMETER*/, r8d=1)` then `GetCurrentProcess()` + `TerminateProcess(0xC0000417)`. So gate controls flag clear before returning to termination path (CRT security-failure reporting style).

## 2) Heartbeat / overflow structure

String cluster (file off ~0x19adbf, VA 0x14019c1bf..): `first_drop_capture_sequence`, `last_drop_capture_sequence`, `session_complete`, `input_queue_overflow`, `"Windows input worker queue overflowed; session is incomplete"`, `context_queue_overflow`, `"Windows context worker queue overflowed; session is incomplete"`, `periodic`, `input_queue_depth`, `input_queue_high_water`, `input_queue_dropped`, `capture_heartbeat`, `Loggy3DisplayWatchWindow`, `display watcher window creation failed`.

Code refs (same payload-builder region ~0x1400c5600-0x1400c6200):
- `capture_heartbeat` (VA 0x14019c2ea, len 0x11) emitted @0x1400c5c8e via `0x14004a1e0`; `periodic` (0x14019c2a8, len 8) emitted @0x1400c5cae via `0x140049910`.
- Field `input_queue_depth` (0x14019c2b0, len 0x11) @0x1400c5ce7, value ptr from global `[0x1401f43c0]`.
- Field `input_queue_high_water` (0x14019c2c1, len 0x16) @0x1400c5e9d, value ptr `[0x1401f43c8]`.
- Field `input_queue_dropped` (0x14019c2d7, len 0x13) @0x1400c604d, value ptr `[0x1401f43d0]`.
- Overflow event `input_queue_overflow` (0x14019c204, len 0x14) @0x1400c5b10 via `0x14004a1e0`; fatal msg 0x14019c218 len 0x3c @0x1400c5b25 via `0x14001da40`, then `ud2`.
- Overflow event `context_queue_overflow` (0x14019c254, len 0x16) @0x1400c57c4; fatal msg 0x14019c26a len 0x3e @0x1400c57d9, then `ud2`.
- Overflow payload fields: `first_drop_capture_sequence` (0x14019c1bf, len 0x1b) @0x1400c599e value `[0x1401f32a8]`; `last_drop_capture_sequence` (0x14019c1da, len 0x1a) @0x1400c5a32 value `[0x1401f32b0]`; `session_complete` (0x14019c1f4, len 0x10) @0x1400c576c/0x1400c5ab8 set true (payload marker word=1).

**Inferred structure (evidence-limited):** heartbeat event `capture_heartbeat` kind `periodic` carries queue stats {input_queue_depth, input_queue_high_water, input_queue_dropped} (3 consecutive globals 0x1401f43c0/43c8/43d0; likely u64 counters/values, serialized via formatter 0x1401018e0). Overflow events (`input_queue_overflow` / `context_queue_overflow`) carry drop range {first_drop_capture_sequence, last_drop_capture_sequence} (0x1401f32a8/32b0) + `session_complete=true`, log fatal message, `ud2`. **No explicit threshold constants** seen in this window (values referenced indirectly through globals).

## 3) Preflight / startup checks (strings, includes `kernel/src/preflight.rs`)

- `kernel/src/preflight.rs` path present (file off 0x18bdf4 cluster; adjacent to rustc build string `c60863b0... rustc 1.97.1 (8bab26f4f 2026-07-14) x86_64-pc-windows-msvc`).
- Hook install checks (0x18bf00/0x18bfc0 clusters): `"session_start"`, `"Failed to install low-level keyboard hook"`, `"Failed to install low-level mouse hook"`, `"Failed to install context hook for event "` (+ formatted Windows error), also `"low-level keyboard hook failed to install"` / `"low-level mouse hook failed to install"`.
- Readiness/startup checks (0x18c200-0x18c340): `"screen capture did not produce an initial frame within 30 seconds"`, `"input capture stopped before screen capture became ready"`, `"screen capture stopped before becoming ready"`, `"input capture stopped during startup"`, `"input capture stopped before startup"`, `"input capture did not stop within 2 seconds"`, `"no active monitors found"`, `"session_stop"`.
- Display watcher: `"display watcher window creation failed"` (VA 0x14019c313) / `"Loggy3DisplayWatchWindow"` (0x14019c2fb) near heartbeat cluster.
- DXGI preflight deferral marker: `"capture-preflight-deferred"` (file off 0x19851a, dxgi.rs cluster).
- Implied preflight/startup gates: keyboard/mouse/context hook install success; monitor enumeration/non-empty; screen-capture initial-frame readiness (30s timeout); input/screen startup ordering; input-stop drain timeout (2s); display watcher window creation.

## 4) Raw input device registration (RegisterRawInputDevices)

IAT slot used by call sites: `0x1401b90c8` (calls @0x14008c04c, 0x14008c0dc, 0x14008c444). All use `cbSize=0x10` (r8d=0x10), `dwFlags=0x00002100 = RIDEV_INPUTSINK|RIDEV_DEVNOTIFY` for every entry.

1. **RVA 0x8c04c** (VA 0x14008c04c, fn 0x14008c020): `uiNumDevices=1`, HWND=`rdx` (2nd arg).
   - RAWINPUTDEVICE: `usUsagePage=0x01 (Generic Desktop), usUsage=0x06 (Keyboard), dwFlags=0x2100`.
2. **RVA 0x8c0dc** (VA 0x14008c0dc, fn 0x14008c0b0): `uiNumDevices=1`, HWND=`rdx`.
   - RAWINPUTDEVICE: `usUsagePage=0x0D (Digitizer), usUsage=0x05 (Touch Pad), dwFlags=0x2100`.
3. **RVA 0x8c444** (VA 0x14008c444, fn 0x14008c390): `uiNumDevices=6`, HWND=`rdi` (2nd arg). 6-entry array (0x60 bytes):
   - `{page=0x0C Consumer, usage=0x01 Consumer Control, flags=0x2100}`
   - `{page=0x0D Digitizer, usage=0x02 Pen, flags=0x2100}`
   - `{page=0x0D Digitizer, usage=0x04 Touch Screen, flags=0x2100}`
   - `{page=0x01 Generic Desktop, usage=0x04 Joystick, flags=0x2100}`
   - `{page=0x01 Generic Desktop, usage=0x05 Game Pad, flags=0x2100}`
   - `{page=0x01 Generic Desktop, usage=0x08 Multi-axis Controller, flags=0x2100}`

## 5) Session lifecycle (string evidence)

Strings/clusters (file offsets):
- `session_start` (0x18bfc0 cluster; also 0x196a5c with `cursor_position`, `tap_state_initial_sample`, `session_start`).
- `capture_started`, `capture_stopping`, `capture_stopped` (0x18c200 cluster, with `LOGGY3_RECORDING_PART` / pointer snapshot payload markers).
- `capture_became_ready` (0x18ba56).
- `session_stop` (0x18c340).
- `session_finalized` (0x18ba56).
- `writer_finalized` (0x18b960, alongside drain/finalization errors).
- `completion_marker_published`, `session_complete` (0x18ba56; `session_complete` also appears in overflow payload cluster 0x19adbf).
- Error/marker strings: `"Session finalization did not complete before the deadline"`, `"Incomplete session stream was finalized without a completion marker"`, `"Session stream and completion marker were finalized"`, `"Writer stopped before the format marker was recorded"`, `"Failed to serialize format marker"`, `complete.tmp`.

**Inferred sequence (strings only, not full control-flow proof):** session_start -> capture_started -> capture_became_ready -> (capture_stopping -> capture_stopped) -> session_stop -> session_finalized/writer_finalized -> completion_marker_published -> session_complete. Overflow path can mark `session_complete=true` in payload and then fatal `ud2` (incomplete session).

## Open / not resolved
- Full heartbeat struct layout beyond field names/globals (0x1401f43c0/43c8/43d0, 0x1401f32a8/32b0) not fully recovered (no type sizes/owner struct).
- 0x171960 semantic name inferred from behavior (clears global 0x1401f6980); not a process abort.
- RegisterRawInputDevices IAT symbol name not separately confirmed (call target is IAT slot 0x1401b90c8).
