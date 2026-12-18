# Full app v0.11.5 addendum artifacts

Static triage of the **actual Loggy3 recorder app** (not the bootstrap stager), downloaded from the official updater manifest.

- `manifest_source.txt` — manifest URL + selected x64 artifact URL
- `hashes.txt` — SHA-256 for installer and extracted binaries
- `kernel_rs_paths.txt` — recovered Rust module paths from `loggy3-kernel.exe` strings
- `*_activity_strings.txt` — filtered strings (activity/idle/anti-cheat/heartbeat/tamper/integrity)
- `*_imports_key.txt` — key Win32 imports (idle/input/hook/debug)

Main writeup: `../docs/06_full_app_activity_anticheat.md`.

Evidence gathered with: `7z` (extract), `sha256sum`, `strings`, `grep`, `objdump -p/-d` (PE imports/disasm), Python slicing. No dynamic execution.