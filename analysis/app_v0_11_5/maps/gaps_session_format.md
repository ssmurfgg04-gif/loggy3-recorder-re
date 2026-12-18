# Gaps: LOGCRYPT/session format (v0.11.5)

Scope/timebox: ~10 min static pass over `/tmp/opencode/loggy3_extracted/{loggy3-kernel.exe,replay_windows.exe,loggy3-gui.exe}` (strings + objdump). Partial where noted.

## 1) LOGCRYPT / encrypted session format (evidence)

**Magic/header (replay):** `replay_windows.exe` file off `0x796ba` / `0x79758` compares first 8 bytes to ASCII `LOGCRYPT` (`movabs rax,0x5450595243474f4c; cmp ...; jne`). Strings: `"Reading encryption header..."`, `"LOGCRYPTH9"` (string table artifact), `"Decrypting packets..."` / `"Warning: failed to decrypt packet "`. Kernel strings: `LOGCRYPT`, `LOGCRYPTH`, `Failed to initialize encryptor: `, `#Failed to write encryption header: `, `Failed to encrypt block: `, `!Failed to write encrypted block: `, `Encryption failed: `.

**Block stream (replay validation strings):** `"Invalid encrypted data: too short..."`, `"v4 encrypted block is missing its sequence number"`, `"encrypted block sequence discontinuity: expected "`, `"#Invalid v4 encrypted block stream: "`, `"Error reading block data:"`, `"Error reading block suffix: "`, `" Invalid v5 block suffix: length "` / `"does not match block length"` (v5 suffix-length check present), `"*Warning: incomplete final block (expected "`, `"R decrypted bytes do not form a complete record; the session ended during a record"`. => v4 encrypted blocks carry sequence numbers and are validated for contiguity; block has data+suffix; v5 suffix-length variant also recognized.

**Completion/footer (replay validation):** `"Invalid v4 completion footer JSON: "`, `"Invalid v4 completion footer counters"`, `"Invalid v4 session: record found after completion footer"`, `"Invalid v4 record: timestamp header is truncated"`, `"Invalid v4 session: completion footer has no format marker"`, `"Incomplete v4 session: authenticated completion footer is missing"`, `"Incomplete v4 session: no encrypted records"`. Concatenated key string: `formatcompletion_footerschemarecords_before_footerfinal_data_block_sequencecompletionreasonunknown recorder failure`.

**Kernel footer/marker lifecycle (strings):** `Failed to write/sync/publish/create completion marker`, `"Failed to serialize session footer: "`, `"Failed to serialize format marker: "`, `"Writer stopped before the format marker was recorded..."`, `capture-drain-errorSession finalization did not complete before the deadlineIncomplete session stream was finalized without a completion markerSession stream and completion marker were finalizedfailuresuccesswriter_finalizedkernel/src/session.rs`, `session_completecompletion_marker_publishedcapture_became_readysession_finalized...`.

**Footer/schema field-name pool (kernel rdata concat, around `logcrypt_version`):** `...nev_schema_version cev_schema_version complete incomplete schema logcrypt_version encrypted_size completion reason records_before_footer final_data_block_sequence ended_wall_ms name ok detail elapsed_ms timed_out calls slow_calls total_us max_us ...` (also includes build/platform/git/rustc/target/pointer_width/display/capture capability fields in same blob). This confirms completion footer JSON carries at least `schema, logcrypt_version, encrypted_size, completion, reason, records_before_footer, final_data_block_sequence, ended_wall_ms` (+ completion status fields). `format`/`completion_footer` keys also appear on replay side.

**Crypto surface (strings):** RSA padding/decryption/verification errors present in both (`InvalidPaddingSchemeDecryptionVerificationMessageTooLong...`, `invalid padding scheme/decryption error/verification error...`); kernel also has `PEM ...` errors. No plaintext `argon2/chacha/poly1305/hkdf/xchacha` strings found (only generic encrypt/decrypt/block/header names). => likely RSA-wrapped key + symmetric block encryption (not fully recovered statically).

## 2) Replay anti-debug / init gate (RVA 0x1400dd727, replay)

**Gate (objdump, .text):** function prologue at `0x1400dd604` (frame setup, stack cookie `0x14013e900`, zeroes two contexts 0x98/0x4d0 via `0x1400ec420`). Early check: `cmp ecx,-1; je +5; call 0x1400e16e0` (`0x1400dd639..643`, first failure-path clear). Builds CONTEXT/EXCEPTION_POINTERS on stack, calls `RtlCaptureContext` (`IAT 0x140123550`), `RtlLookupFunctionEntry` (`0x140123558`), `RtlVirtualUnwind` (`0x140123570`).

At `0x1400dd727`: `call *IsDebuggerPresent` (`IAT 0x1401234f0`); saves result; `xor ecx,ecx; call *SetUnhandledExceptionFilter` (`0x1401235b0`, arg 0); `lea rcx,[rsp+0x58]; call *UnhandledExceptionFilter` (`0x1401235d0`); then:
```
1400dd742: test eax,eax        ; UnhandledExceptionFilter result
1400dd744: jne  0x1400dd756     ; debugger-handled/abnormal -> skip
1400dd746: test edi,edi        ; IsDebuggerPresent != 0
1400dd748: jne  0x1400dd756
1400dd74a: cmp  ebx,-1         ; arg1 sentinel
1400dd74d: je   0x1400dd756
1400dd74f: mov  ecx,ebx
1400dd751: call 0x1400e16e0     ; failure handler
1400dd756: ... stack cookie check (call 0x1400e1aa0), epilogue/ret
```

**Failure handler `0x1400e16e0`:** `movl $0, 0x5da06(%rip) ; ret` => clears global `0x14013f0f0` (flag). (No process termination here; termination happens in separate fastfail paths.)

**Callers / init-flow context:** `0x1400e16e0` called from `0x1400dd63e` and `0x1400dd751` (same function). `0x1400dd604` called from `0x1400dd5e5` (wrapper `0x1400dd5d0`: sets `edx=0xc0000417`, calls 0x1400dd604, then `GetCurrentProcess` + `TerminateProcess(0xc0000417)`) and from `0x1400de0e6` (security/fatal path at `0x1400de0d7..`: sets args `ecx=3, edx=0x40000015, r8d=1`, calls 0x1400dd604, then `call 0x1400df9c4(3); int3`; nearby path uses `int 0x29` fastfail when a flag is set). => anti-debug/context capture is wired into fatal/security-failure handling, not just a standalone startup check.

## 3) Session integrity: `loggy3-session-integrity-v1`

- **Kernel:** plain string at file off `0x18bd40` (VA `0x14018d140`, `.rdata`); adjacent Rust `&str` fat-pointer `(ptr=0x14018d140,len=0x1b)` at file off `0x18bd60`. String sits next to completion/footer lifecycle strings (`session_complete/completion_marker_published/capture_became_ready/session_finalized`, format-marker/session-footer serialization errors, `completion_footer...`) and kernel `src/session.rs` markers. Strongly indicates footer/schema version identifier for completion marker/session integrity.
- **Replay/GUI:** no contiguous ASCII string found by simple scan; existing maps note `loggy3-session-integrity-v1` as activity/integrity marker (`replay_deep_map.md:36/42`, `gui_deep_map.md:43/44/56`). Replay validates format marker + authenticated completion footer JSON/counters (see errors above), consistent with integrity-v1 footer enforcement.
- **Xref limit:** only data-pointer evidence recovered (no code-xref disasm to use sites) due timebox/no symbolized disassembler.

## 4) Replay CLI flow (strings evidence)

**Usage/args:** `V <private_key.pem> <encrypted_session> [--dry-run] [--speed N] [--start-delay SECONDS]` (help/usage blob also shows `--drift-log PATH` form in strings: `[--drift-log PATH]` / `loggy3-session` context). Arg parsing errors: `--drift-log requires a value`, `--start-delay requires a value`, `--speed requires a value`; validation: `speed must be greater than 0`.

**Flow:** `Reading encryption header...` -> `Decrypting packets...` / block decrypt -> replay/verify (`Replaying` / `Dry-running`; `no Windows input events found in recording`). Reports `failed to decrypt` / `Decryption failed: ` and packet/block warnings.

**Validation performed (strings):** header magic (`LOGCRYPT`) / encrypted-data size; v4 block sequence present and contiguous ("missing its sequence number" / "discontinuity: expected"); block data+suffix readable, v5 suffix length checked; incomplete-final-block / truncated-record detection; completion footer JSON parse (`Invalid v4 completion footer JSON`), footer counters, format-marker presence, authenticated completion footer presence, no records after footer, timestamp-header truncation, "no encrypted records".

## Open gaps / next steps
- Recover exact LOGCRYPT header layout (version/nonce/key material sizes) by disassembling header-parse at replay `0x796ba` region and kernel encryptor init.
- Recover exact completion-footer JSON object layout by decompiling footer serializer in kernel (`session.rs` / `crypto.rs` refs) and parser in replay.
- Confirm `loggy3-session-integrity-v1` is the `schema` field value by locating serializer xref to fat-pointer at `0x14018d160`.
- Map block record framing (per-record timestamp header + payload) from replay record-decode errors.
