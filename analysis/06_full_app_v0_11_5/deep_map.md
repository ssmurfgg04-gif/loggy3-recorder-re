# Deep map (static, x64)

Image base (both): `0x140000000`. Evidence: `objdump -p` (imports) + `objdump -d` (disassembly) + IAT callsite scan.

## GUI (`loggy3-gui.exe`) — idle detection

`GetLastInputInfo` (IAT RVA `0x0123b660`, USER32.dll) callsites (RVA):
- `0x2dce82` — computes idle seconds: calls `GetLastInputInfo` (LASTINPUTINFO.cbSize=8), then `GetTickCount` (IAT `0x0123b278`), `idle_ms = tick - lastInputTickCount`, converts to seconds (`cvtsi2sd`/`divsd` by constant at `0x140ff88b8`), formats `"idle_secs"` (string built on stack: `idle_sec` + `s`). (Disasm: `cs1` window.)
- `0x4bcc15`
- `0x666166`
- `0x8f8e51` — same GetLastInputInfo + GetTickCount delta pattern.

Interpretation: GUI uses Win32 last-input delta (`GetLastInputInfo`/tick delta) for idle timing; this feeds the state machine that emits `recording.idle_pause_started` ("Idle threshold reached; pausing recording") / `recording.idle_pause_ended` ("Input resumed; recording will restart") and toggles `paused_for_idle` / `resume_pending`.

Other relevant GUI imports: `GetForegroundWindow`, `GetAsyncKeyState`, `GetRawInputData`.

## Kernel (`loggy3-kernel.exe`) — capture / anti-debug

### Anti-debug
- `IsDebuggerPresent` (IAT RVA `0x001b8e08`, KERNEL32.dll) callsite: RVA `0x16d7ef`.
  - Disasm shows: `call IsDebuggerPresent`; result in `edi`; also calls `SetUnhandledExceptionFilter`/`UnhandledExceptionFilter`; on debugger-present path branches to `0x140171960` (abort/exit handler). (Lightweight anti-debug.)

### Input hooks (low-level)
- `SetWindowsHookExW` (IAT RVA `0x001b90d8`) callsites: `0x4355c`, `0x4357c`, `0x4592e`, `0x45952`.
  - `0x4355c` block: installs `WH_KEYBOARD_LL` (`idHook=0xd`) and `WH_MOUSE_LL` (`idHook=0xe`) with same hook proc (`0x14004adf0`), `hMod=NULL`, `dwThreadId=0`; on mouse-hook failure unhooks keyboard hook (`UnhookWindowsHookEx` IAT `0x001b9100`). Confirms low-level keyboard+mouse global hooks.

### Raw Input
- `RegisterRawInputDevices` (IAT RVA `0x001b90c8`) callsites: `0x898ac`, `0x8c04c`, `0x8c0dc`, `0x8c444` (4 devices — matches strings: raw mouse, raw keyboard, precision touchpad, additional raw HID).
  - `0x898ac` block: registers `usUsagePage=0x01, usUsage=0x02` (Generic Desktop / Mouse), `dwFlags=0x00000201` (INPUTSINK|DEVNOTIFY style), hwndTarget passed in; cbSize=0x10.
- `GetRawInputData` (IAT RVA `0x001b9038`) callsites: `0x847f2`, `0x84842` (WM_INPUT read path).
- `GetRawInputDeviceInfoW` (IAT RVA `0x001b9040`) callsites: `0x85797`, `0x899c7`, `0x8a849`, `0x8a8a2`, `0x8aac2`, `0x8ab22`.

### Foreground / key state
- `GetForegroundWindow` (IAT RVA `0x001b8ff8`) callsites: `0x2d967, 0x2da3b, 0x446a2, 0x46528, 0x7fabc, 0x8697b, 0x99423, 0x99a9c, 0x9cff8` (9).
- `GetAsyncKeyState` (IAT RVA `0x001b8fd8`) callsites: `0x76bc2, 0x843b7, 0x843d6, 0x843f5, 0x84414, 0x84433, 0x84452, 0x84471, 0x84490, 0x844af, 0x1393e3` (11) — includes a tight modifier-state polling cluster.

### WinEvent hooks
- `SetWinEventHook` (IAT RVA `0x001b90d0`) callsites: `0xa0ab4`, `0xa0b05`, `0xa0b4f`.

## Replay (`replay_windows.exe`)
- Imports `IsDebuggerPresent` (same lightweight anti-debug posture) and contains `loggy3-session-integrity-v1` marker.

## Confidence
- **High:** imports, string/module map, hook types/ids, raw-input usage page/usage, idle-seconds computation, event names.
- **Medium:** exact idle threshold value and full state transition graph (needs full decompile/symbol recovery; strings show threshold-driven pause/resume but not the numeric constant in this pass).
- **Not claimed:** server-side scoring, bypass effectiveness beyond static surface.