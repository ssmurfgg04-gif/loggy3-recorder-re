# replay_windows.exe deep map (v0.11.5)

Target: `/tmp/opencode/loggy3_extracted/replay_windows.exe` (PE32+ x64 console, ~1.3M).
Method: `objdump -p/-d`, `strings`, targeted disassembly. Timeboxed/partial.

## Imports / API surface (objdump -p)

- KERNEL32.dll: `CloseHandle, CreateFileW, DeleteFileW, ExitProcess, GetCurrentProcess, GetCurrentProcessId, GetModuleHandleA/ExW/W, IsDebuggerPresent, LoadLibraryA/ExW, QueryPerformanceCounter/Frequency, Sleep, TerminateProcess, VirtualProtect, WriteFile` (+ stdio/synch/heap/console imports present in IAT).
- ntdll.dll: `NtReadFile (0x1219), NtWriteFile (0x2a8)` (also Rtl* seen at callsites).
- USER32.dll imported (GUI/input-related replay side); gdi32/ole32/shell32/api-ms-win-core-synch-l1-2-0/bcryptprimitives.dll also imported.
- No BCrypt*/WinCrypt/Crypt* API names observed in import table; only `bcryptprimitives.dll` dependency. Crypto appears statically linked Rust code (see strings below).

## IsDebuggerPresent callsite (evidence)

- IAT: `KERNEL32!IsDebuggerPresent` @ RVA `0x1234f0` (VA `0x1401234f0`).
- Sole xref/callsite found by disasm scan: `0x1400dd727: call *0x45dc3(%rip) # 0x1401234f0`.
- Surrounding function (`~0x1400dd604` prologue, SEH/cookie frame): sets up context (`RtlCaptureContext` @ `0x123550`), unwinds (`RtlLookupFunctionEntry`/`RtlVirtualUnwind`), then:
  - `IsDebuggerPresent()` -> saved in `edi`
  - `SetUnhandledExceptionFilter(NULL)` (`0x1235b0`)
  - `UnhandledExceptionFilter(&ctx)` (`0x1235d0`)
  - if filter!=0 OR debugger present OR `ebx==-1` => skip; else call `0x1400e16e0(ebx)`.
- `0x1400e16e0` stores `0` to global `0x14013f0f0` and returns (anti-debug/integrity gate flag clear; not an exit). Indicates debugger/exception-filter based tamper/debug detection.

## What replay does (strings/modules)

Rust binary with embedded paths:
- `parser/src/bin/replay_windows.rs` (main replay logic)
- `kernel/src/crypto.rs` (crypto errors/format)

Observed behavior/CLI:
- Usage: `V <private_key.pem> <encrypted_session> [--dry-run] [--speed N] [--start-delay SECONDS]` (`--drift-log`, `--start-delay`, `--speed` options present).
- "Reading encryption header..." / "Decrypting packets..." / "Warning: failed to decrypt packet " / "failed to decrypt".
- "Invalid encrypted data: too short..." / "encrypted block sequence discontinuity: expected ..." / "v4 encrypted block is missing its sequence number".
- "Invalid v4 completion footer JSON: " / "Decryption failed: ".
- Replays recorded input events: "Replaying"/"Dry-running", "Replay dispatch: seq=...", "Replay complete: sent=", "Replay drift log: " (`.replay-drift.csv`), "Replay stopped because mouse or keyboard input was detected", "Replay touchpad..." (native Precision Touchpad injection / wheel fallback), key-state reconciliation.
- Session/record markers seen: `loggy3-session` / `loggy3-session-integrity-v1` (garbled concat in strings), `LOGCRYPT*`, `session_start/session_stop`, "unexpected legacy EVT record..." / "failed to decode CEV/NEV record...".

Conclusion: replay_windows is the offline/session-replay verifier/player for encrypted Loggy3 session recordings (decrypts with private key, validates format/footer, replays input events, emits drift/sent stats). Not an uploader; file/crypto/process-local.

## Session file / marker formats across binaries (cross-ref)

- replay: `loggy3-session-integrity-v1` (activity string), `Invalid v4 completion footer JSON`, `LOGCRYPT*`, `v4 encrypted block...`, decrypt header/packets, `kernel/src/crypto.rs`.
- kernel (`loggy3-kernel.exe` strings): `loggy3-session-integrity-v1`; completion/footer lifecycle: `Failed to write/sync/publish/create completion marker`, `Failed to serialize session footer`, `Incomplete session stream was finalized without a completion marker`, `Session stream and completion marker were finalized`, `session_complete`/`completion_marker_published`/`session_finalized`; footer fields `complete/incomplete/schema/logcrypt_version/encrypted_size/completion/reason/records_before_footer/final_data_block_sequence/ended_wall_ms`; `kernel/src/session.rs`, `kernel/src/crypto.rs`; RSA crypto error strings present.
- GUI (`loggy3-gui.exe` strings): `recording.local_integrity_succeeded` ("The local recording header is valid"), `recording.local_integrity_failed` ("A local recording has an incomplete or invalid encryption header"), upload lock/delete/retry lifecycle; also references `loggy3-session-integrity-v1` in activity strings.

## GUI replay_check flow (cross-reference)

Commands/strings (gui_activity_strings.txt / gui binary):
- `start_replay_check_recording` (runId, replayCheck), `stop_replay_check_recording`, `replay_check_status`, `play_replay_check`, `get_recording_status`.
- State/guards: `replay_accessibility` / `replay_accessibility_required` / `all_granted` (permissions), `replay_check_busy` ("Finish the Replay Check recording or playback first"), "Replay Check is only available in staging builds", requires TOS+sign-in, cannot replay active/finalizing recording.
- Execution: looks up `binaries/replay_windows` / `replay_windows.exe` (`LOGGY3_REPLAY` override, target/debug|release paths), passes `LOGGY3_REPLAY_CHECK=1`, uses `private.pem/public.pem` in replay-check path; "Replay binary not found..." error.
- Runtime messages: "Failed to start replay:", "Replay Check recorder did not become ready within 30 seconds", "Replay Check playback task failed / was stopped / still active", "recording.start_blocked...active Replay Check", logout/ban cleanup stops replay check.

Fit in anti-cheat/activity verification:
- "Replay Check" is a GUI-gated (staging, signed-in, accessibility-permitted) diagnostic that records a user session and then runs `replay_windows.exe` to replay/decrypt/validate that session (private key + encrypted session). 
- It verifies the recording pipeline/integrity end-to-end (encrypted LOGCRYPT session, integrity marker/footer, replay dispatch/drift) rather than only passive capture. 
- GUI also blocks normal recording/update actions while replay check is busy and treats replay-check stop failures as security-relevant lifecycle events.

## Gaps / next steps
- Did not fully recover struct layouts for LOGCRYPT header/footer or RSA scheme (static-linked; would need deeper disasm/decompile).
- Did not map full USER32/GDI callsites for actual input injection APIs (SendInput/mouse_event/SetWindowsHookEx not confirmed by import names here).
- No network/upload APIs in replay imports; verification appears local.
