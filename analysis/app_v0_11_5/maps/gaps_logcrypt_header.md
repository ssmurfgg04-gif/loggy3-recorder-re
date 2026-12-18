# LOGCRYPT header/format gaps (static) — replay_windows.exe + loggy3-kernel.exe

Binaries (PE32+ x64, image_base 0x140000000):
- `/tmp/opencode/loggy3_extracted/replay_windows.exe` (.text VA 0x140001000 fileoff 0x400, .rdata VA 0x1400f7000 fileoff 0xf6000)
- `/tmp/opencode/loggy3_extracted/loggy3-kernel.exe`

Method: objdump disasm + python byte/string xref mapping. Timeboxed.

## 1) Replay header parse (confirmed)

Entry evidence:
- string "Reading encryption header..." at replay .rdata VA 0x1401035f8 (fileoff 0x1025f8), xref `lea rcx,[rip+0x893e9]` at 0x14007a208.
- LOGCRYPT magic qword compare `movabs rax,0x5450595243474f4c; cmp rcx,rax` at 0x14007a2b8 (fileoff 0x796ba) and refill-success path at 0x14007a356 (fileoff 0x79758). (matches task hint)

Main parse function window: ~0x14007a1bf..0x14007a8a5 (prologue/epilogue nearby; unwind stubs around 0x140079f80+). It allocates 0x2000-byte read buffer (0x14007a1c4..0x14007a201), prints "Reading encryption header..." (0x14007a208), then reads header fields.

Read primitive (confirmed): 0x140073d30(rcx=buf, rdx=dest, r8=len) copies from buf if available else tail-calls refill 0x1400bc0b0. Buf struct fields used: +0x00 base ptr, +0x10 cursor, +0x18 end (0x140073d37..0x140073d73). Returns 0 on success.

### Header byte-level layout (replay read / kernel write agree)

| offset | size | field | evidence | confidence |
|---:|---:|---|---|---|
| 0x00 | 8 | magic = ASCII `LOGCRYPT` (LE qword 0x5450595243474f4c) | replay: reads 8B (0x14007a225..0x14007a2c5) cmp 0x5450595243474f4c; bad -> "Invalid file format: missing magic bytes" (0x14007a369 -> 0x140102d40). kernel: writes qword (0x140137eaa..0x140137ebc) | high |
| 0x08 | 4 | version (u32 LE) | replay: reads 4B into 0x1204/0x122c (0x14007a2cb..0x14007a39d / refill 0x14007a488); validates `(version-1) < 5` => accepts 1..5 (0x14007a3a4..0x14007a3ac / 0x14007a496..0x14007a49e); bad -> "Unsupported version:" (0x14007a4a4..0x14007a4e2, fmt 0x140102bb8). kernel: stores/writes constant 5 (0x140137ec0, 0x140137edb..0x140137ee6) | high |
| 0x0C | 4 | key_blob_len (u32 LE) | replay: reads 4B into 0x1228 (0x14007a3b2..0x14007a3dc / 0x14007a4ed); passes to alloc 0x140079010(rcx,edx=len). kernel: writes esi as u32 (0x140137eea..0x140137f08) | high |
| 0x10 | key_blob_len | key_blob (bytes) | replay: allocs len via 0x140079010 (0x140079010..0x14007905d: alloc/capacity/len struct), reads len bytes via 0x140073d30 (0x14007a4f3..0x14007a524), parses via 0x140072900 (0x14007a54e..0x14007a564). kernel: copies rsi bytes from r15 into buffer (0x140137f1f..0x140137f34) | high |
| 0x10.. | ... | key_blob content semantics | 0x140072900 validates parsed object contains 15-byte marker "RSA PRIVATE KEY" (len==0xf; compares qwords 0x5649525020415352 'RSA PRIV' and 0x59454b2045544156 'VATE KEY' at 0x140072962..0x140072986); on mismatch returns error type 2 with msg "RSA PRIVATE KEY..." (0x140100c26). Further parse/init via 0x1400b5b20/0x1400b5020 and decryptor init 0x140076f40. Exact RSA/DER/PEM internal fields NOT fully mapped. | med (marker high, internal fields unknown) |

Total header size = 16 + key_blob_len bytes. No nonce/tag fields observed in header; per-packet/per-block crypto is after header.

## 2) Per-record/block encrypted format (partial but evidenced)

After header: prints "Decrypting packets..." (VA 0x140103615, 0x14007a81d..0x14007a829) and enters version-branched loop.

### v1 path (version == 1, 0x14007a847..0x14007ab8b)
| offset (in stream) | size | field | evidence | confidence |
|---:|---:|---|---|---|
| +0 | 4 | packet_total_len (u32) | 0x14007a886..0x14007a8ab reads 4B | high |
| +4 | 12 | nonce (12B) | 0x14007a910 checks total_len > 0xb; passes data_ptr as nonce and data_ptr+0xc as ciphertext to 0x140071660 (0x14007a92c..0x14007a947) | high |
| +16 | packet_total_len-12 | ciphertext(+tag, not split in disasm) | len = total_len-0xc passed to decrypt 0x140071660 | med (tag length not explicit here) |

### v4/v5 path (version != 1, 0x14007ab90+)
- Reads 1 byte then 3 bytes to form u32 block_len (0x14007ac52..0x14007acbd) - effectively u32 LE block length.
- Reads block_len encrypted bytes (0x14007acd3..0x14007ad38).
- If version >= 5 (`cmp $0x5,%r12d; jb skip`, 0x14007ad3e): reads extra 12-byte suffix (0x14007ad72..0x14007ad8d): 8B at 0x8c0 + 4B at 0x8c8. Requires suffix[8..12] u32 == block_len else "Invalid v5 block suffix..." (0x14007add8..0x14007adf9 -> 0x14007bea8/0x1401036f2). The 8B value stored (0x14007adcb..0x14007add8) - likely sequence/counter; exact semantic not proven. | confidence: med
- Decrypts block via 0x140079a20 (0x14007adfa..0x14007ae20). On failure for v4+ shows "Invalid v4 encrypted block stream:" (0x14007bb81..0x14007bbd4, 0x1401038b3).

Decrypted v4+ block stream is then parsed as records: u32 rec_len + rec_len bytes; cursor-walk (0x14007af60..). v4+ requires rec_len >= 0x20 (timestamp header) else "Invalid v4 record: timestamp header is truncated" (0x14007afc0..0x14007bfdd, 0x140103820).

## 3) v4 completion footer handling (confirmed)

Detection in v4+ record parse (version >= 4, 0x14007afb6+):
- If record_len < 0x24: normal record path (0x14007afdb -> 0x14007b350).
- If footer already seen flag 0x1238 bit0 set and another footer-like record encountered => "Invalid v4 session: record found after completion footer" (0x14007afca..0x14007afd1 -> 0x14007bfe0, 0x1401037e8).
- Record magic checked at record_data+0x20 (i.e. +0x24 from record start): `FMT:` = 0x3a544d46 (0x14007afe1) and `END:` = 0x3a444e45 (0x14007afee).

Record layout (v4+):
| rec offset | size | field | confidence |
|---:|---:|---|---|
| 0x00 | 4 | record_len (u32) | high |
| 0x04 | 0x20 | timestamp/header bytes (minimum required) | med (content not mapped) |
| 0x24 | 4 | magic `FMT:` or `END:` (optional footer marker) | high |
| 0x28 | record_len-0x24 | JSON payload (for FMT/END) | high |

### FMT: handler (0x14007b155..0x14007b253 / 0x14007b593..)
- JSON parse via 0x140074690; parse failure -> 0x14007b327 cleanup path.
- Requires JSON field `format` (key 0x140103734) type string len 0x1b (27) == `loggy3-session-integrity-v1` (validated by xmm compare against "ion-integrity-v1" and "loggy3-session-i", 0x14007b1d3..0x14007b21f). mismatch -> treated as normal record (0x14007b225).
- Requires JSON field `logcrypt_version` (key 0x14010373a, len 0x11) integer==1 (type 2, [8]==0, [0x10]==1) (0x14007b593..0x14007b5d4). mismatch -> normal record.
- On success: sets FMT-seen flag 0x11f0=1, clears 0x1238=0 (0x14007b5f7..0x14007b611).

### END: handler (0x14007affb..0x14007b593)
- JSON parse via 0x140074690; parse failure -> 0x14007c1b8 which formats "Invalid v4 completion footer JSON:" (0x1400790d0 uses format 0x140102f65) then panics (0x1400926f0). (high)
- Field checks (via 0x140080780 lookups):
  - `schema` (0x14010374b): must be integer 1. (0x14007b0f6..0x14007b150) high
  - `records_before_footer` (0x140103751): integer must equal observed record count 0x1208(rbp). (0x14007b0f6..0x14007b146) high
  - `final_data_block_sequence` (0x140103766): integer captured to 0x11a8; missing => 0x11ec bad flag. (0x14007b253..0x14007b29c) high
  - `completion` (0x14010377f): string ptr saved to 0x1238; bad if missing or length != 8 (0x1256). Must equal ASCII `complete` (8-byte compare 0x6574656c706d6f63 at 0x14007b4b8..0x14007b4cc). (high)
  - `reason` (0x140103789): string ptr/len captured; default `"unknown recorder failure"` len 0x18 (0x14010378f) when absent/non-string (0x14007b2e3..0x14007b446). (high)
- Counter/consistency validation: ORs schema_bad|records_before_footer_bad|mismatch flags; if any set -> "Invalid v4 completion footer counters" (0x14007b446..0x14007b461 -> 0x14007c13c, 0x1401037c3). Also validates final_data_block_sequence presence/consistency (0x14007b461..0x14007b49d, partly garbled disasm but branches to 0x14007c13c on mismatch). (med-high)
- If completion not "complete" (or missing/len!=8): builds "Recording is incomplete: ..." error (0x14007b4d2.., format 0x1401037a7). (high)
- On success: sets 0x1238 flag=1 and continues record loop (0x14007b55c..0x14007b58e).

### End-of-stream/footer-required checks
- At end of encrypted stream, if version>=4 and no encrypted records seen (0x1208==0) => "Incomplete v4 session: no encrypted records" (0x14007bb34..0x14007bb7b, 0x140103a2c). (high)
- If v4+ records seen but FMT/END completion not satisfied => "Incomplete v4 session: authenticated completion footer is missing" / "completion footer has no format marker" paths (0x14007bc11..0x14007bd7b -> 0x14007bc3a 0x1401039eb / 0x14007be60 0x1401039b1). Exact flag-state mapping partly tangled (see notes). (med)

## 4) Kernel side header write (confirmed)

Kernel code around fileoff 0x1372ac (VA ~0x140137eaa): function writes LOGCRYPT header into a growable buffer (same buf shape: +0x00 cap, +0x08 base, +0x10 cursor).

| offset | size | field | evidence | confidence |
|---:|---:|---|---|---|
| 0x00 | 8 | magic `LOGCRYPT` | 0x140137eaa movabs 0x5450595243474f4c; store; cursor+=8 | high |
| 0x08 | 4 | version = 5 | 0x140137ec0 movl $5; 0x140137edb store u32; cursor+=4 | high |
| 0x0C | 4 | key_blob_len = esi (arg) | 0x140137eea/0x140137f01 store esi; cursor+=4 | high |
| 0x10 | key_blob_len | key_blob bytes from r15 (arg) | 0x140137f1f..0x140137f34 memcpy len rsi from r15 | high |

Slow-path (insufficient space) uses 0x140180440 with constants pointing to "LOGCRYPT" rdata (0x140137f75 -> 0x1401a2ec8) and version/len templates. Same layout.

Kernel also contains `logcrypt_version` JSON/key strings in rdata near 0x1a1ac8 region (adjacent to metadata strings) - consistent with footer/log metadata naming; not a header field.

## Unknowns / not proven
- Exact key_blob internal structure beyond "contains/parses RSA PRIVATE KEY" marker (DER/PEM fields, key size, nonce/tag material inside blob): NOT proven.
- Exact AEAD algorithm/tag length/nonce length for v4/v5 block decrypt (0x140079a20 / 0x140076f40): not fully reversed.
- v5 12-byte suffix semantics: last 4 bytes = block_len (confirmed check); first 8 bytes likely sequence/counter, not proven.
- Exact v4 record 0x20-byte timestamp/header field layout: only minimum-size check proven.
- End-of-stream flag booleans (0x11f0/0x1238) exact state machine has one confusing inversion in cleanup path; main semantic (FMT seen / END accepted) evidenced by set sites.
- v1 footer behavior not analyzed.

## Key function anchors (replay)
- header parse/print: 0x14007a1bf..0x14007a74f
- read primitives: 0x140073d30 (fast copy/refill), 0x1400bc0b0 (refill)
- key blob alloc: 0x140079010
- key blob parse/RSA marker check: 0x140072900
- decryptor init: 0x140076f40
- block decrypt: 0x140079a20
- footer JSON parse: 0x140074690
- JSON field lookup: 0x140080780
- footer JSON error formatter: 0x1400790d0 ("Invalid v4 completion footer JSON")
