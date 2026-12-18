# Security Boundaries, Design & Origin

This page explains what `mnai` enforces, what it explicitly does **not** protect against, how `v0.5.0` is constructed and validated, and how licensing and review work.

---

## Security Model: What `mnai` Enforces

### 1. Workspace-Relative Path Jail, 19 Secret-Filename Patterns & OS No-Follow Opens

Paths are checked by complementary validation and OS-level open helpers (`mnai_is_path_denied`, `mnai_is_internal_rel`, `mnai_has_symlink`, POSIX `openat` component walk with `O_DIRECTORY | O_NOFOLLOW`, and Windows `CreateFileW` + `FILE_FLAG_OPEN_REPARSE_POINT` + `GetFinalPathNameByHandleW`):

- **Path syntax (`mnai_is_escape_only`):** Rejects empty paths, paths `> 255` bytes (`MNAI_MAX_PATH_LEN`), leading/trailing `/` or `\`, `:` (Windows drive letters or NTFS alternate data streams), ASCII control characters (`< 0x20` or `0x7F`), empty segments (`a//b`), `.`, `..`, trailing `.` or space on any segment, Windows reserved DOS device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`, with or without extensions), and (on Windows builds) 8.3 short-name segments containing `~[0-9]`. *(For `list` and `search` directory scopes only, empty string and `.` mean workspace root and trailing `/` is normalized.)*
- **Canonical secret-filename denylist (`mnai_is_secret_path`, case-insensitive, 19 patterns):**
  - `.env*` and `*.env` (any segment starting or ending with `.env`, e.g., `.env`, `.env.local`, `.envrc`, `prod.env`)
  - Certificate and key file extensions: `*.pem`, `*.key`, `*.p12`, `*.pfx`
  - Credential config files & directories: `.npmrc`, `.netrc`, `.git-credentials`, `.pypirc`, `.docker/config.json`, `.kube/config`, `.ssh`, `.aws`, `.gnupg`
  - SSH private-key stems (matched on safe non-alphanumeric boundaries so benign names like `valid_dsa.txt` remain allowed): `id_rsa`, `id_ed25519`, `id_ecdsa`, `id_dsa`
  - **`mcp-serve --workspace` check:** Both the requested `--workspace DIR` string and the resolved post-`chdir` working directory are checked against `mnai_is_secret_path` (refusing to launch inside `.ssh`, `.aws`, `.gnupg`, etc.).
- **Internal directories (`mnai_is_internal_rel`):** Rejects any `.git` or `.mnai-stage` segment (case-insensitive).
- **Symlink & reparse-point refusal:**
  - **POSIX:** Walks every directory component via `openat(..., O_DIRECTORY | O_NOFOLLOW)` and opens the leaf with `O_NOFOLLOW`, verifying `fstat` reports a regular file (`S_ISREG`) — narrowing TOCTOU windows and requiring real `O_NOFOLLOW` support at compile time.
  - **Windows:** Opens files via `CreateFileW` with `FILE_FLAG_OPEN_REPARSE_POINT`, rejects reparse points (`FILE_ATTRIBUTE_REPARSE_POINT`) and non-disk handles (`GetFileType != FILE_TYPE_DISK`), and verifies `GetFinalPathNameByHandleW` stays within the current workspace root and does not resolve to a secret path.
  - Replacing `.mnai-stage` with a symlink or junction blocks `stage`, `diff`, and `checkpoint` (ordinary reads of unrelated files are unaffected).

### 2. Six-Predicate MCP Tool Gate (`mnai_eval_tool_gate`)

Every `tools/call` in `mcp-serve` must satisfy all 6 Boolean predicates (`2^6 = 64` states exhaustively checked by `mnai selftest`):
1. Tool name is on the fixed allowlist (10 tools).
2. Target path(s) pass path-jail validation and internal-path exclusion.
3. Target path(s) contain no symlinks or reparse points.
4. Both the raw inbound JSON-RPC request frame **and** all parsed/unescaped JSON strings (catching Unicode escapes such as `\u0067hp_...`) contain no recognized secret prefix.
5. Call count is within budget (unlimited by default, or `<= N` when `--max-calls N` is configured).
6. Operation is authorized by process mode (`--read-only` exposes 8 read-only tools and blocks staging & checkpoint; default mode allows checkpoint writes and `dry_run: true` stage previews; `--allow-stage` allows `dry_run: false` staging).

### 3. Content Secret-Prefix Detection & Redaction

`mnai_secret_kinds_in` / `mnai_has_secret_prefix` detect the following token prefixes and PEM markers, emitting non-sensitive `secret_kinds` labels and `redacted_lines` metadata when redacting:

| Pattern | `secret_kinds` Label | Scope / Notes |
| :--- | :--- | :--- |
| `sk-` *(word-boundary before, word-char after)* | `api_sk_token` | API secret keys (avoids false positives on words like `desk-1` or `task-2`) |
| `AIzaSy` | `google_api_key` | Google API keys |
| `AKIA` or 16+ char `ASIA[A-Z0-9]{12,}` *(word-boundary before)* | `aws_access_key` | AWS long-term and STS temporary access key IDs (avoids false positives on plain words like `ASIA`) |
| `ghp_`, `gho_`, `ghs_`, `ghu_`, `ghr_` *(word-boundary before for `gho_`/`ghs_`/`ghu_`/`ghr_`)*, `github_pat_` | `github_token` | GitHub classic, OAuth, server, user, refresh, and fine-grained tokens |
| Five-dash `BEGIN ` header or `PRIVATE KEY` | `pem_private_key` | Matches PEM headers and tracks multi-line PEM block state until an un-reopened five-dash `END ` line closes the block (including across skipped prefix lines in ranged reads, cross-row CSV/JSONL queries, and same-line `END...BEGIN` transitions) |

How each command responds when a secret pattern is encountered:

| Command | Behavior |
| :--- | :--- |
| `read` / `workspace_read` | Redacts matching tokens and PEM blocks in **file contents** to `[REDACTED]`, sets `"redacted": true`, emits `secret_kinds` and `redacted_lines`, and suppresses raw `sha256` to `"[REDACTED]"` to close content-hash oracles. Mixed `reads[]` batches return zero-oracle per-item `DENY` on canonical secrets while all-secret batches return hard `-32001 DENY` |
| `search` / `workspace_search` | Runs literal and bounded Thompson NFA regex (`<= 256` states, `4,000,000` transition steps) matching against redacted lines rather than raw bytes |
| `query` / `workspace_query` | Redacts values, headers, keys, root metadata, and array paths (including cross-row and within-row PEM block state) **before** applying filters, aggregates, sorting, histograms, or `count_only` (preventing blind filter-oracle probing of redacted secrets), suppressing raw `sha256` to `"[REDACTED]"`. Mixed `queries[]` batches return zero-oracle per-item `DENY` on canonical secrets while all-secret batches return hard `-32001 DENY` |
| `diff` / `workspace_diff` | Redacts live base **file contents** before rendering hunks or compact edit reviews; sets `"redacted": true` (`secret_kinds`, `redacted_lines`) and `"masked_change": true` if raw bytes differ beneath identical redacted text |
| `diagnostics` / `workspace_diagnostics` | In lossless JSONL mode, rejects secret-bearing input or unescaped JSON strings (`ERR_DIAG` / `-32001 DENY`); in `compiler-text-v1` mode, strips ANSI escape codes **before** redacting inline secrets and emits `"sha256": "[REDACTED]"` when redacted |
| `sanitizer` / `workspace_sanitizer` | Redacts inline secrets in extracted fields to `[REDACTED]` (setting `"redacted": true` with `secret_kinds`), suppresses `"sha256"` to `"[REDACTED]"` whenever a secret is present anywhere in the input file (including stripped noise/shadow-byte lines), and strips absolute POSIX, Windows drive, and UNC host paths from all output fields |
| `guard` / `workspace_guard_scan` | Streams files in 64 KiB chunks (handling tokens that straddle chunk boundaries); supports batching up to 16 paths (`--json PATH1 [...]` or MCP `paths[]`); returns `BLOCKED` (CLI exit `2`, `"reason": "secret_detected"` with `secret_kinds`, or `"denied_path"`); in CLI `guard --json`, a requested `PATH` containing a secret prefix is emitted as `"path": "[REDACTED]"` |
| `stage` / `workspace_stage_edit` | Rejects denied/secret target paths and inline-secret live base files before checking `expected_base_sha256` or applying `edits[]` across both full-`content` and `edits[]` modes (blocking blind `old_text` and hash-confirmation oracles), enforces optional `expected_base_sha256` (`<64-hex>` or `"absent"`) pre-stage optimistic concurrency (`ERR_STALE_REVISION`), rejects proposals or boundary-assembled patches containing secret prefixes (`DENY`) before reporting stale drift, and re-verifies the live file on disk (`live_untouched: true`) under the same stage lock with automatic rollback on post-stage drift |
| `fold` / text `checkpoint` | Rejects packing secret-bearing files or text (exit `1`) |
| `unfold` / `resume` / `decode` | Refuses to emit unpacked Format 1B payloads containing recognized secret prefixes (exit `2`, zero output) |
| `code-slice` / `transcript-slice` / `clean` | Refuses the entire file (exit `2`, zero stdout bytes; `code-slice` runs text/range/size checks before secret scanning) |

> **Note on filenames:** Keep credentials out of filenames. `list`/`search`/`checkpoint` directory enumeration skips secret-bearing filenames, `guard --json` redacts a secret-bearing `PATH`, and `mcp-serve` blocks secret-bearing inbound frames.

### 4. Temp-File Publication & No-Clobber Writes

File writes (`fold`, `unfold`, staged proposals, revision sidecars, `checkpoint.json`) write to a sibling temporary file first, flush (`fsync` on POSIX, `FlushFileBuffers` on Windows), verify no symlink appeared at the destination, and publish via `link()` (no-clobber) or `rename()` (replace) on POSIX (mode `0600`) and `MoveFileExW` on Windows. During `stage` commits (including optional `--checkpoint`), POSIX writes, rollbacks, and `checkpoint.json` publication are anchored directly to the `flock`-locked `.mnai-stage/` directory descriptor via `openat`/`fstatat`/`linkat`/`renameat`/`unlinkat` + directory `fsync`, and Windows holds a non-`FILE_SHARE_DELETE` directory handle alongside `.mnai-stage/.mnai-lock`.

### 5. Operator-Only CLI Commands (`stage-status`, `apply`, `discard`) & `mnai hook` Scope

- **Human-gated staged writes (`stage-status` / `apply` / `discard` strictly CLI-only):** MCP agents can stage single-file or transactional multi-file (`files[]`) proposals under `.mnai-stage/` when `--allow-stage` is explicitly enabled, but can **never** invoke `stage-status`, `apply`, `discard`, or `hook` over MCP. Operator `mnai apply` locks `.mnai-stage/`, verifies `O_DIRECTORY | O_NOFOLLOW`, single hard-link count (`st_nlink == 1` on POSIX / `nNumberOfLinks == 1` on Windows), exact `mnai.revision.v1` base SHA-256 bindings (and optional `--receipt` match), UTF-8/secret screening, and atomically publishes staged files to live disk with automatic rollback on failure.
- **Explicit security boundary of `mnai hook` (defense-in-depth vs. zero-shell isolation):** `mnai hook --claude | --agy [--guard-only | --reroute]` provides fast (`<3 ms`) `PreToolUse` blocking of canonical secret paths, workspace escapes, internal `.git`/`.mnai-stage` paths, and secret-bearing shell arguments (and on `--agy`, exits `0` with strict `{"decision":"allow"|"deny","reason":"..."}` JSON so denials fail closed). However:
  1. **No recursive directory traversal inside native search tools:** Hook path-argument screening inspects explicit tool path/command arguments and does **not** perform recursive directory traversal inside native search tools (such as `Grep` or `grep -r` over a directory containing secrets).
  2. **Lexical shell-command inspection limit:** Lexical token screening on shell commands (`Bash` / `run_command`) **cannot** defeat arbitrary shell obfuscation, dynamic indirection, or sub-interpreters (`python3 -c ...`, base64 decoding, environment variable indirection).
  3. **Where strict isolation lives:** Strict recursive secret isolation is enforced by `mnai`'s own `workspace_search`, `workspace_read`, and `workspace_query` tools. When hard secret-boundary enforcement is required, disable shell and native file/search tools entirely (**Zero-Shell MCP-Only mode**) and run inside an OS sandbox.

---

## Explicit Non-Goals & Known Limitations

1. **Not an OS process sandbox:** Do not rely on `mnai`'s path checks as a substitute for OS containers, VMs, or filesystem permissions when running untrusted code or untrusted agents. Always run in a disposable workspace with a single writer.
2. **Lightweight prefix scanner only:** Secret detection is intentionally small, deterministic, and prefix-based. It does not catch arbitrary credentials, tokens without recognized prefixes, or obfuscated/encoded secrets outside JSON string unescaping.
3. **Filesystem hard-link requirement on POSIX (`exFAT` / `SMB`):** Because POSIX no-clobber writes use `link()`, `fold`, `unfold`, first-time `stage`, and `.rev` sidecar writes fail on filesystems that do not support hard links (such as exFAT or some SMB mounts).
4. **Hardlinks to external files:** While `mnai` blocks symlinks, NTFS junctions/reparse points, and duplicate hardlinked targets inside `.mnai-stage/`, an existing OS hardlink created externally pointing to an out-of-workspace inode is indistinguishable from a regular file on POSIX. Run inside an isolated disposable workspace.

---

## Origin, Review Policy & Licensing

- **`MN`** stands for **machine-native** (`mnai` = Machine-Native AI Toolkit; Format 1B magic bytes `4D 4E 01 00` = `"MN\x01\x00"`).
- **Origin:** The ISO C17 source bundle (`mnai.h`, `mnai.c`, `Makefile`, `FORMAT_SPEC.md`, `reference_decoder.py`, `README.md`, `LICENSE`, `NOTICE`) is generated deterministically from a machine-native specification whose compiler and specification are licensed under **Apache-2.0**. Rebuilding the shipped `darwin-arm64` binary byte-for-byte from `mnai.c` requires a matching Apple Silicon toolchain and SDK with `MACOSX_DEPLOYMENT_TARGET=12.0` and `-o mnai`.
- **AI assistance & human review:** This project uses AI assistance. Release policy requires targeted human review for anything that cannot be automatically tested.
- **Licensing & attribution:**
  - Source code, build files, reference decoder, and tests: **Apache License, Version 2.0** ([LICENSE](https://github.com/jamese24/mnai/blob/main/LICENSE), [NOTICE](https://github.com/jamese24/mnai/blob/main/NOTICE), `Copyright 2026 James R Everson`).
  - Format 1B container specification: **CC0-1.0 Universal** ([FORMAT_SPEC.md](https://github.com/jamese24/mnai/blob/main/FORMAT_SPEC.md)).
- **Security disclosures & release attestations:** Please report security vulnerabilities privately via [GitHub Private Vulnerability Reporting](https://github.com/jamese24/mnai/blob/main/SECURITY.md) (never post live secrets or production data in public issues). Starting with `v0.3.0`, releases are published under GitHub Immutable Releases with cryptographic attestations (`gh release verify`).
