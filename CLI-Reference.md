# CLI Reference

Every `mnai` workspace command operates relative to the current working directory (or `--workspace DIR` for `mcp-serve`) and expects workspace-relative paths without leading slashes, drive letters, `..`, trailing dots/spaces, DOS reserved names, or symlinks/reparse points.

---

## Global Rules & Exit Codes

Numeric CLI arguments (`--start-line`, `--end-line`, `--context`, `--limit`, `--offset`, `--max-bytes`, `--max-calls`, line bounds, `ctx-meter`, cursor offsets) accept `1..18` decimal digits. On POSIX systems, newly written files (`fold`, `unfold`, staged proposals, sidecars, `checkpoint.json`) are created via `mkstemp` with mode `0600`.

| Exit Code | General Meaning (see per-command exceptions below) |
| :---: | :--- |
| `0` | Success (including `GREEN` / `WARN_SOFT_CLIFF` on `ctx-meter`, `CLEAN` on `guard`, `DIFF_CLEAN`/`DIFF_CHANGED` on `diff-slice`, and `"status":"abstain"` on `diff --compare` > 1 MiB or bounded `query`) |
| `1` | Runtime, I/O, or limit failure (unreadable/oversized file, invalid UTF-8, stale revision or invalid proposal on `diff`, unstable/incomplete checkpoint, `BLOCK_HARD_CAP` on `ctx-meter`, failed Format 1B verify/unpack; also denied paths on `fold`/`unfold`/`clean`/`diff-slice` and missing operands on `diff-slice`) |
| `2` | Usage error (`ERR_ARGS`, `EXPECTED_FILE_FIRST_LAST`, `INVALID_CALL_COUNT`, `ERR_WORKSPACE`, `UNKNOWN_CMD`, or silent exit `2` on invalid flags), policy denial (`DENY`, secret detected in `guard`/`code-slice`/`clean`/`unfold`, all errors in `search`/`list`/`stage`), or reserved command (`UNSUPPORTED_COMMAND`) |
| `126` | `jail-shim` denial (`DENY_EMPTY_CWD_JAIL`) |
| `255` | `unfold` / `resume` / `decode` destination-write or no-clobber failure on POSIX (`main` returns `-1`) |

---

## Hard Limits (`v0.4.0`)

| Limit | Value | Applies To |
| :--- | :--- | :--- |
| Maximum relative path length | `255` bytes (`MNAI_MAX_PATH_LEN`) | All workspace path checks; encoded `.mnai-stage/` leaf also `<= 255` bytes |
| Maximum read / slice / query output cap | `64 KiB` (`65,536` bytes, `MNAI_MAX_READ_BYTES`) | Raw selected bytes in `read`, `code-slice`, `transcript-slice`; output cap for `query` and batched `workspace_read`/`workspace_query` |
| Maximum stage proposal & diff base/target size | `1 MiB` (`1,048,576` bytes, `MNAI_MAX_REVIEW_BYTES`) | `stage` (inline or `--from-file`), `diff`, `diff --compare` (over MCP stdio, full `content` is bounded by the `64 KiB` request frame; `edits[]` patches apply up to 64 edits on bases up to `1 MiB`; inline `--include-diff` diff output is capped at `32 KiB`) |
| Maximum structured query / diagnostics / sanitizer input | `4 MiB` (`4,194,304` bytes, `MNAI_MAX_DIAG_BYTES`) / `65,536` lines (`MNAI_MAX_DIAG_LINES`) | `query`, `diagnostics`, `sanitizer` |
| Maximum ranged read / search / list file size | `16 MiB` (`16,777,216` bytes, `MNAI_MAX_SEARCH_BYTES`) | `read --start-line/--end-line`, `code-slice`, `transcript-slice`, `search`, `list` |
| Maximum single line length in stream search | `2 MiB` (`2,097,152` bytes) | `search` (`grep`); files with longer lines are counted in `skipped_files` |
| Maximum search pattern length / batch items | `256` bytes / `16` items (`MNAI_MAX_BATCH_ITEMS`) | `search --pattern` (`patterns[]`), `guard --json` / `workspace_guard_scan` (`paths[]`), `workspace_read` `reads[]`, `workspace_query` `queries[]` |
| Maximum atomic stage patch entries | `64` items | `workspace_stage_edit` `edits[]` (line-range or single-match `old_text`/`new_text`) |
| Maximum search context lines | `20` lines (`MNAI_MAX_CONTEXT_LINES`) | `search --context` / `-C` / `context_lines` |
| Maximum directory depth / file count | `16` levels / `4,096` files | `search`, `list`, `checkpoint --workspace` |
| Page sizes | Up to `64` hits or `64 KiB` (`search`), `128` entries (`list`), up to `200` rows (`query`) | Snapshot-bound cursor pagination (`search`, `list`) and `--limit`/`--offset` (`query`) |
| Maximum file loader / Format 1B payload (C implementation) | `1,073,741,823` bytes (`0x3FFFFFFF`, ~1 GiB) | `fold`, `unfold`, text `checkpoint`, streaming `guard`, `checkpoint --workspace`, `clean`, `diff-slice` |
| Maximum inbound MCP stdio frame | `64 KiB` (`65,536` bytes, `MNAI_MAX_FRAME_LEN`) | `mcp-serve` (excludes LF delimiter; includes CR if sent) |
| Soft / hard call budget thresholds | `16` / `20` (`MNAI_SOFT_CALL_LIMIT`, `MNAI_HARD_CALL_LIMIT`) | `ctx-meter` (`mcp-serve` has no default call cliff; pass `--max-calls N` to cap a process) |

---

## Workspace Inspection Commands

### `list`

List regular workspace files sorted lexicographically by path, with byte size, line count, UTF-8 validity, and SHA-256 digest.

```text
mnai list [PATH] [--cursor CURSOR]
```

- **`PATH`** (optional): Workspace-relative directory or single regular file using forward slashes (`.` or omitted scans workspace root; trailing `/` normalized).
- **`--cursor CURSOR`** (optional): Snapshot-bound continuation token from a previous page's `next_cursor`.
- **Excludes automatically:** `.git`, `.mnai-stage`, all 20 canonical secret filenames (case-insensitive — `.env*`, `*.env`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `.npmrc`, `.netrc`, `.git-credentials`, `.pypirc`, `.docker/config.json`, `.kube/config`, `.ssh`, `.aws`, `.gnupg`, `id_rsa`, `id_ed25519`, `id_ecdsa`, `id_dsa`), and a `./<leaf>` **symlink** at the workspace root when invoked as `./<leaf>`.
- **JSON output:**
  ```json
  {
    "status": "ALLOW",
    "count": 1,
    "total_files": 1,
    "entries": [
      {"path": "notes.txt", "bytes": 30, "lines": 4, "utf8": true, "sha256": "..."}
    ],
    "snapshot_sha256": "...",
    "scanned_files": 1,
    "skipped_files": 0,
    "depth_omissions": 0,
    "limit_omissions": 0,
    "unavailable_entries": 0,
    "complete": true,
    "has_more": false
  }
  ```
- Files larger than 16 MiB or unreadable are counted in `skipped_files` (making `complete: false`). Files containing NUL bytes (`0x00`), invalid UTF-8, or 0 bytes report `lines: 0` (and `utf8: false` for NUL/invalid UTF-8).
- **Errors:** Prints `DENY` (or silent exit `2` on invalid flags) and exits `2`.

---

### `search` (alias: `grep`)

Stream-search UTF-8 workspace files line by line for one or up to 16 exact literal substrings (not regex), redacting file contents **before** matching.

```text
mnai search PATTERN [PATH] [--compact] [--count-only] [--include-total-count] [--context N] [--pattern P2 ...] [--cursor CURSOR]
mnai grep PATTERN [PATH] [--compact] [--count-only] [--include-total-count] [-C N] [--pattern P2 ...] [--cursor CURSOR]
```

- **`PATTERN` / `--pattern P`**: 1–256 byte literal string(s) (up to 16 total). Rejected if any pattern contains a recognized secret prefix.
- **`PATH`** (optional): Workspace-relative directory or single regular file (forward slashes).
- **`--compact`**: Groups matches by file under `files: [{"path": "...", "hits": [{"line": N, "snippet": "..."}]}]` instead of flat `hits`.
- **`--count-only`**: Returns `total_matches` and per-file `counts` without hit snippets.
- **`--include-total-count`**: Emits exact per-file `file_counts: [{"path": "...", "matches": N}]` alongside page-1 hit snippets (eliminating a separate `--count-only` pass).
- **`--context N` / `-C N`**: Attaches up to `N` (`0..20`) redacted lines before and after each match (`before` / `after` arrays).
- **`--cursor CURSOR`**: Continuation token from `next_cursor`. Reuse the exact same pattern(s), flags, and `PATH`; if represented paths, scanned file digests, or coverage counts changed since page 1, `search` fails closed (exit `2`, `DENY`).
- Up to `64` matching lines or `64 KiB` of output per page. Every page reports exact workspace-wide `total_matches`, `matched_files`, and `scan_complete` (`true` when all eligible files were scanned with zero omissions), while preserving `complete` (`scan_complete && !has_more`) and `has_more` (with a `hint` on paginated responses confirming when `total_matches` is already exact). Binary files (NUL bytes), invalid UTF-8, files > 16 MiB, or lines > 2 MiB are counted in `skipped_files`.
- **Errors:** Exits `2` (`ERR_ARGS`, `DENY`, or silent exit `2` on bad flags).

---

### `read`

Read a UTF-8 workspace file (or a 1-based line range) as JSON with inline content secret redaction, `secret_kinds`/`redacted_lines` metadata, and full-file raw SHA-256.

```text
mnai read PATH [--start-line N] [--end-line N]
```

- **Full-file mode** (no range flags): Supports strict NUL-free UTF-8 files up to `64 KiB` raw bytes. Returns `status`, `path`, `content`, `lines`, `bytes` (raw byte length), `redacted`, `sha256` (plus `secret_kinds` and `redacted_lines` when `redacted: true`).
- **Ranged mode** (`--start-line` and/or `--end-line`, 1-based inclusive): Supports strict NUL-free UTF-8 files up to `16 MiB`, as long as the selected raw lines are `<= 64 KiB`. Tracks PEM block state across skipped prefix lines so mid-block slices are still redacted. Reading past EOF succeeds with `"content": ""`, `"lines": 0`, `"end_line": 0`. Returns `status`, `path`, `content`, `lines`, `total_lines`, `start_line`, `end_line`, `bytes` (raw slice bytes), `total_bytes`, `redacted`, `sha256`.
- **Errors:** Prints `ERR_READ_LIMIT` (exit `1`) if the file or selected slice exceeds the size limit; `ERR_ARGS` (exit `2`) on bad arguments; `DENY` (exit `2` on denied/symlink/internal path or `end_line < start_line`, exit `1` on I/O or invalid UTF-8/NUL).

---

### `query`

Deterministically query structured UTF-8 files (CSV, TSV, DSV, JSON, JSONL/NDJSON) up to `4 MiB` under a `64 KiB` output cap, with pre-filter secret redaction and SHA-256 provenance.

```text
mnai query FILE [--format auto|csv|tsv|dsv|json|jsonl|ndjson] [--delimiter C]
                [--no-header] [--headers A,B] [--array-path P]
                [--filter FIELD:OP:VALUE ...] [--group-by FIELD ...]
                [--select A,B] [--count-only] [--schema-only]
                [--limit N] [--offset N]
```

- **`--format`**: `auto` (default, infers from extension/content), `csv`, `tsv`, `dsv`, `json`, `jsonl`, or `ndjson`.
- **`--delimiter C`**: Single delimiter character (`,`, `;`, `|`, `\t`, or `tab`).
- **`--no-header` / `--headers A,B`**: For headerless delimited files (`col0`, `col1`, ... by default, or named via `--headers`).
- **`--array-path P`**: Dot-path to a nested array of objects in JSON files (e.g., `records` or `data.items`; auto-discovers single top-level array when omitted, or returns `available_array_paths` on abstain).
- **`--filter FIELD:OP:VALUE`** (or shorthand `FIELD=VALUE`, repeatable up to 64): Supported operators are `eq`, `ne`, `eq_ci`, `contains`, `icontains`, `exact_contains`, `starts_with`, and `in` (comma-separated values). Secret redaction runs **before** filter evaluation so redacted tokens cannot be probed via `--count-only`.
- **`--group-by FIELD`** (repeatable up to 16): Emits sorted frequency histograms under `histograms`.
- **`--select A,B` / `--count-only` / `--schema-only` / `--limit N` (`0..200`) / `--offset N`**: Project columns, summarize counts/schema, or page matched rows cleanly.
- **Errors:** Exits `2` on invalid arguments (`ERR_ARGS`) or denied/symlink/internal path (`DENY`); exits `1` on unreadable/oversized/malformed input (`DENY`).

---

### `code-slice` / `transcript-slice` (aliases: `code_slice`, `transcript_slice`)

Emit exact 1-based inclusive lines `FIRST..LAST` directly to stdout with zero JSON wrapping.

```text
mnai code-slice FILE FIRST LAST
mnai transcript-slice FILE FIRST LAST
```

- Requires strict UTF-8 without NUL bytes, input `<= 16 MiB`, selected output `<= 64 KiB`, and `1 <= FIRST <= LAST`.
- Fails with **zero bytes on stdout** if:
  - Arguments are invalid (`EXPECTED_FILE_FIRST_LAST`, exit `2`)
  - Path is denied, internal, or a symlink (silent exit `2`)
  - File is unreadable or `> 16 MiB` (`UNREADABLE_OR_OVERSIZED`, exit `1`)
  - File contains NUL bytes or invalid UTF-8 (`INVALID_TEXT`, exit `1`)
  - `LAST` exceeds total line count (`INCOMPLETE_RANGE`, exit `1`)
  - Selected slice exceeds `64 KiB` (`NARROW_RANGE`, exit `1`)
  - Secret prefix appears anywhere in the file (`BLOCKED`, exit `2` — secret scanning runs after text, range, and size checks)

---

### `clean`

Normalize CRLF (`\r\n`) line endings to LF (`\n`) and write to stdout. Standalone `\r` bytes are preserved.

```text
mnai clean FILE
```

- Shares the `0x3FFFFFFF` (~1 GiB) file-loader cap.
- Exits `2` on bad argument count (silent) or if the file contains NUL bytes, invalid UTF-8, or any secret prefix. Exits `1` if the file is unreadable or on a denied/internal/symlink path.

---

### `diff-slice` (alias: `diff_slice`)

Byte-exact equality check between two workspace files.

```text
mnai diff-slice FILE1 FILE2
```

- Prints `DIFF_CLEAN` if byte-identical or `DIFF_CHANGED` if different (exit `0`).
- Exits `1` if either file is unreadable, oversized (`> 0x3FFFFFFF`), denied, or missing from the command line.

---

## Compiler & Sanitizer Trace Reduction

### `diagnostics` (alias: `diag`)

Losslessly deduplicate JSONL compiler diagnostics (`diagnostic-lines-v1`, e.g., `rustc --message-format=json` or `cargo check --message-format=json`) up to `4 MiB` / `65,536` lines, with raw SHA-256 round-trip verification.

```text
mnai diagnostics [FILE | --stdin] [--expand --sha256 HEX [--raw]]
```

- **Summarize mode (default):** Emits JSON with `status`, `schema` (`"diagnostic-lines-v1"`), `raw_lines`, `unique`, `error_groups`, `warning_groups`, `sha256` (exact raw input SHA-256), and compact `after` payload.
- **Expand/verify mode (`--expand --sha256 HEX`):** Reconstructs the exact original JSONL byte stream from the deduplicated representation and verifies its SHA-256 matches `HEX` before outputting JSON (or exact raw bytes with `--raw`).
- **Errors:** Exits `2` on bad args (`ERR_ARGS`), denied path (`DENY`), oversized stdin (`ERR_DIAG_INPUT`), or secret-bearing input (`ERR_DIAG`); exits `1` on unreadable file (`ERR_DIAG_INPUT`) or failed expand/digest verification (`ERR_DIAG`).

---

### `sanitizer` (alias: `reduce-trace`)

Deterministically reduce AddressSanitizer, UBSan, TSan, and LSan crash logs up to `4 MiB` into a compact JSON summary with absolute host paths (POSIX, Windows drive, and UNC) stripped.

```text
mnai sanitizer [FILE | --stdin]
mnai reduce-trace [FILE | --stdin]
```

- Returns JSON with `status`, `sanitizer`, `error_kind`, `fault_op` (when present), compact deduplicated `frames[]`, `sha256` (raw input digest), and line reduction stats.
- **Errors:** Exits `2` on bad args (`ERR_ARGS`), denied path (`DENY`), oversized stdin (`ERR_SANITIZER_INPUT`), or secret-bearing input (`ERR_SANITIZER`); exits `1` on unreadable file (`ERR_SANITIZER_INPUT`) or reduction failure (`ERR_SANITIZER`).

---

## Staged Edits & Workspace Checkpoints

### `stage`

Propose a UTF-8 file edit (up to `1 MiB`) under `.mnai-stage/` without modifying the live file.

```text
mnai stage [--dry-run] [--include-diff] [--checkpoint] [--expected-base-sha256 HEX|absent] PATH CONTENT
mnai stage [--dry-run] [--include-diff] [--checkpoint] [--expected-base-sha256 HEX|absent] PATH --from-file FILE
```

- **`--dry-run`**: Validates path, expected base hash, base file, content, size, secrets, and inode uniqueness, prints JSON (`"staged": false, "dry_run": true`), and writes nothing to disk.
- **`--expected-base-sha256 HEX|absent`**: Optimistic concurrency guard (`v0.4.0`). Supply a lowercase 64-char SHA-256 hex digest (matching the current live file) or `"absent"` (create-only staging when the target file does not yet exist). Rejects pre-stage drift with `ERR_STALE_REVISION` (exit `2`, writing nothing) and malformed values with `ERR_ARGS` (exit `2`). Path denylist/symlink checks run first so secret paths always return `DENY` (zero hash oracle).
- **`--include-diff`**: Re-verifies the live file on disk after staging (`live_untouched: true`, `live_sha256`) and embeds a replay-verified compact `diff` object (`changed`, `hunk_count`, `verified_replay`, `eol_changed`, `live_sha256`, `staged_sha256`, `edits[]`, capped at `32 KiB`).
- **`--checkpoint`**: Immediately runs a verified double-scan workspace checkpoint after staging (not permitted with `--dry-run`), writing `.mnai-stage/checkpoint.json` and embedding `checkpoint_recorded`, `checkpoint_path`, `checkpoint_sha256`, `staged_count`, and the full `checkpoint` summary object in the same JSON response.
- **`--from-file FILE`**: Loads proposal bytes (up to `1 MiB`) from a workspace-relative regular file instead of an inline CLI argument.
- **`PATH`**: Forward-slash relative path, valid UTF-8, encoded stage leaf `<= 255` bytes.
- **`CONTENT`**: UTF-8 text without NUL bytes, `<= 1 MiB`, no secret prefixes. Existing live base file (if present) must also be valid NUL-free UTF-8 `<= 1 MiB`.
- **JSON output:** `status`, `path`, `staged`, `dry_run`, `bytes`, `sha256`, `base_present`, `base_sha256` (hex or `null`), `proposal_sha256`, `live_untouched`, `expected_base_checked` (plus `live_sha256`, `diff`, and `checkpoint_recorded`/`checkpoint` when `--include-diff` / `--checkpoint` are supplied).
- **Errors (exit `2`):** `ERR_ARGS`, `ERR_REVIEW_SIZE_LIMIT`, `ERR_BASE_UNAVAILABLE`, `ERR_STALE_REVISION`, `ERR_INVALID_PROPOSAL`, or `DENY`.

---

### `diff`

Compute a secret-redacted multi-hunk unified review diff or compact edit review with raw SHA-256 comparison between the live file and its staged proposal in `.mnai-stage/`, or directly between two files via `--compare`.

```text
mnai diff PATH [--max-bytes N] [--compact]
mnai diff --compare BASE TARGET [LABEL] [--max-bytes N]
```

- If no staged proposal exists for `PATH`, returns `{"status":"ALLOW","path":"...","has_staged":false,"changed":false,"diff":""}` (exit `0`).
- If a staged proposal exists, verifies the `.rev` sidecar against the current live file and returns:
  - `has_staged: true`, `changed` (raw byte comparison), `change` (`"create"`, `"modify"`, or `"none"`)
  - `base_present`, `base_sha256`, `proposal_sha256`, `hunk_count`, `verified_replay`
  - `redacted` (plus `secret_kinds`/`redacted_lines`), `masked_change`, `eol_changed`
  - `diff` (multi-hunk unified review diff, splitting hunks separated by > 6 unchanged lines, bounded by `--max-bytes N`)
- **`--compact` / `--compare BASE TARGET`**: Emits a SHA-256-verified compact edit review (`status: "verified"`, `edits[]`, `added_lines`, `removed_lines`, `base_sha256`, `target_sha256`). If `--compare` inputs exceed `1 MiB`, returns `"status": "abstain"` with `"doNotRetryShell": true` (exit `0`).
- **Errors:** Exits `1` with `ERR_STALE_REVISION`, `ERR_INVALID_PROPOSAL`, `ERR_BASE_UNAVAILABLE`, `ERR_REVIEW_SIZE_LIMIT`, or `DENY`; exits `2` with `ERR_ARGS` or `DENY` (invalid/denied/symlink path).

---

### `checkpoint`

`checkpoint` has two modes depending on its first argument:

#### 1. Workspace Checkpoint Mode (no args or flag-prefixed)

```text
mnai checkpoint [--workspace] [--scope SUBDIR] [--exclude NAME] [--ignore-symlinks]
```

- Performs two consecutive scans of all regular files in scope (up to `0x3FFFFFFF` bytes each) plus all canonical raw staged proposals in `.mnai-stage/s_*.stg`.
- `--scope SUBDIR` and `--exclude NAME` (at most one exact segment name) filter the workspace file scan; `staged_sha256` always covers all canonical raw staged proposals.
- Writes `.mnai-stage/checkpoint.json` (`schema: "mnai.checkpoint.v1"`, aggregate counts and hashes only) and outputs JSON with `workspace_files`, `workspace_sha256`, `staged_count`, `staged_sha256`, `checkpoint_path`, `checkpoint_sha256` (plus `omitted_symlinks` on stdout only when `--ignore-symlinks` skipped symlinks).
- Refuses incomplete or changing workspaces with `ERR_INCOMPLETE_OR_UNSTABLE_CHECKPOINT` on stderr (exit `1`, or exit `2` on invalid `--scope` / symlinked `.mnai-stage` / bad flags).

#### 2. Text Checkpoint Mode (Format 1B)

```text
mnai checkpoint TEXT [OUTFILE]
```

- When the first argument does **not** start with `-`, packs the literal `TEXT` string as a Format 1B container to `OUTFILE` (default `store.bin`; fresh destination required; rejects secret prefixes) and prints the SHA-256 hex digest of `TEXT`.

---

## Security & Budget Primitives

### `guard`

Stream-scan one or up to 16 workspace paths and file contents (up to `0x3FFFFFFF` bytes each in `64 KiB` overlapping chunks) for denied paths or secret prefixes.

```text
mnai guard [--json] PATH [PATH2 ...]
```

*(`--json`, when used, must precede `PATH`; passing multiple paths requires `--json` and accepts up to `16` paths.)*

- **Plain mode (single `PATH`):** Prints `CLEAN` (exit `0`) or `BLOCKED` (exit `2`); prints `ERR_NOT_FOUND` to stderr (exit `1`) if missing/unreadable.
- **`--json` mode (single `PATH`):**
  - Clean file (exit `0`): `{"status":"ALLOW","verdict":"CLEAN","clean":true,"path":"...","sha256":"..."}`
  - Secret in content (exit `2`): `{"status":"BLOCKED","verdict":"BLOCKED","clean":false,"reason":"secret_detected","secret_kinds":[...],"path":"...","sha256":"..."}`
  - Denied path (exit `2`): `{"status":"BLOCKED","verdict":"BLOCKED","clean":false,"reason":"denied_path","path":"..."}` — if `PATH` itself contains a recognized secret prefix, `"path"` is emitted as `"[REDACTED]"`.
  - Path escape, internal `.git`/`.mnai-stage` path, or symlink: exits `2` with no JSON output. Missing/unreadable file: exits `1` with no JSON output.
- **`--json` batch mode (`2..16` paths):** Emits `{"status":"ALLOW"|"BLOCKED","batch":true,"count":N,"clean_count":C,"blocked_count":B,"error_count":E,"results":[...]}` with one per-path verdict object per entry (exits `0` if all paths are clean, `2` if any path is blocked, or `1` if errors occurred without blocks).

---

### `ctx-meter` (aliases: `meter`, `ctx_meter`)

Evaluate a numeric tool-call count against the built-in soft (`16`) and hard (`20`) budget thresholds. Does **not** measure provider tokens.

```text
mnai ctx-meter CALL_COUNT
```

| `CALL_COUNT` | Stdout | Exit Code |
| :---: | :--- | :---: |
| `0..15` | `GREEN` | `0` |
| `16..19` | `WARN_SOFT_CLIFF` | `0` |
| `>= 20` | `BLOCK_HARD_CAP` | `1` |
| Invalid | (`INVALID_CALL_COUNT` on stderr) | `2` |

---

### `jail-shim` (alias: `jail_shim`)

Unconditionally prints `DENY_EMPTY_CWD_JAIL` to stderr and exits `126`. Intended as a deterministic deny shim in empty-CWD or PATH-jailed agent execution wrappers.

```text
mnai jail-shim
```

---

## Format 1B Containers

### `fold`

Pack a strict UTF-8 workspace file into a checksummed Format 1B container.

```text
mnai fold INFILE [OUTFILE]
```

- Default `OUTFILE` is `store.bin`. Destination must not already exist (no-clobber).
- Rejects denied/internal/symlink paths, invalid UTF-8, payloads `> 0x3FFFFFFF` bytes, or secret prefixes (exit `1`; exit `2` on bad argument count or flag-prefixed path).
- On success, prints the 64-character lowercase SHA-256 hex digest of the payload and exits `0`.

---

### `unfold` (aliases: `resume`, `decode`)

Verify and unpack a Format 1B container to stdout or a fresh destination file.

```text
mnai unfold INFILE [OUTFILE]
mnai resume INFILE [OUTFILE]
mnai decode INFILE [OUTFILE]
```

- Verifies magic (`4D 4E 01 00`), exact payload length (no truncation or trailing bytes), strict UTF-8, and SHA-256 digest in memory before emitting any output (exits `1` on validation/read failure or denied path; exits `2` on bad argument count, flag-prefixed path, or if the unpacked payload contains a recognized secret prefix).
- If `OUTFILE` is omitted, writes raw payload bytes to stdout. If `OUTFILE` is provided, requires a fresh destination (refuses to overwrite existing files; write/no-clobber failure exits `255` on POSIX).

---

## MCP, Diagnostics & Reserved Commands

| Command | Behavior |
| :--- | :--- |
| `mnai mcp-tools` (`mcp_tools`) | Prints JSON object `{"jsonrpc":"2.0","tools":["workspace_read","workspace_search","workspace_list","workspace_query","workspace_diff","workspace_guard_scan","workspace_diagnostics","workspace_sanitizer","workspace_stage_edit","workspace_checkpoint"]}` and exits `0` |
| `mnai mcp-serve` (`mcp_serve`) | Runs the newline-delimited JSON-RPC 2.0 stdio MCP server (see [MCP Bridge Guide](https://github.com/jamese24/mnai/wiki/MCP-Bridge-Guide)) |
| `mnai selftest` | Runs built-in SHA-256, 64-state gate, path/secret/JSON/query/diagnostics/sanitizer/budget, Format 1B, and POSIX workspace op checks |
| `mnai version` / `--version` | Prints `mnai 0.3.0` and exits `0` |
| `mnai help` / `--help` / `-h` | Prints a brief built-in summary and exits `0` |
| `plan`, `stepback`, `session`, `compact-hook` (`compact_hook`) | **Reserved** — prints `UNSUPPORTED_COMMAND` to stderr and exits `2` |
