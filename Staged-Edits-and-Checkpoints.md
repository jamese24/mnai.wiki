# Staged Edits, Diffs, Pagination & Checkpoints

`mnai` separates **proposing** an edit from **applying** it, binds every staged proposal to the SHA-256 of the live base file observed when staged, produces verified multi-hunk or compact edit reviews, and binds search/list pagination cursors to the scanned workspace state.

---

## The `.mnai-stage/` Directory

All staging artifacts and workspace checkpoints live under a single internal directory `.mnai-stage/` (created with mode `0700` on POSIX). Neither `list`, `search`, `read`, `query`, `guard`, nor workspace file enumeration treats `.mnai-stage/` as ordinary user content. If `.mnai-stage` is replaced with a symlink or reparse point, `stage`, `diff`, and `checkpoint` refuse to run (while ordinary reads of unrelated files remain unaffected).

| File Pattern | Role |
| :--- | :--- |
| `.mnai-stage/s_<encoded-path>.stg` | Raw UTF-8 bytes of the staged proposal for a workspace file (up to `1 MiB`). Characters outside `[A-Za-z0-9._-]` (including `/`) are lowercase percent-encoded (`%2f`, etc.). |
| `.mnai-stage/r_<sha256(path)>_<proposal_sha256>.rev` | Immutable revision-binding sidecar containing `mnai.revision.v1 <base_sha256 or absent> <proposal_sha256>\n`. |
| `.mnai-stage/checkpoint.json` | Latest double-scanned aggregate counts and SHA-256 digests (`schema: "mnai.checkpoint.v1"`). |
| `.mnai-stage/.mnai-lock` | Transient exclusive lock file (`CREATE_NEW` with `ERROR_FILE_EXISTS` / `ERROR_SHARING_VIOLATION` contention handling) used on Windows during `stage` commits (POSIX locks the `.mnai-stage` directory descriptor via `flock`). |

---

## Safe Edit Staging & Base-Revision Binding

### How Revision Binding & Optimistic Concurrency Work

`mnai` catches **both** pre-stage and post-stage live-file drift:

- **Pre-stage optimistic concurrency (`v0.4.0`, `--expected-base-sha256` / `expected_base_sha256`):** Pass the lowercase 64-char SHA-256 returned by `read` (or the literal `"absent"` for create-only staging) to `mnai stage --expected-base-sha256 <HEX|absent>` or MCP `workspace_stage_edit(..., expected_base_sha256="<HEX|absent>")`. If the live file changed, appeared, or disappeared since you read it, `mnai` fails closed with `ERR_STALE_REVISION` (`-32001 ERR_STALE_REVISION` over MCP) without overwriting prior staged files (returning `"expected_base_checked": true` when verified). Denied/secret paths and inline-secret live files are rejected first with `DENY` across both full-`content` and `edits[]` modes (and patches that form an inline secret across an edit boundary are also rejected with `DENY` before reporting stale drift), so `expected_base_sha256` cannot act as a hash-confirmation oracle on `.env`, `*.pem`, or inline-secret files; `edits[]` patches also pin their observed base hash internally across patch computation and commit.
- **Post-stage revision binding:** Once a proposal is staged, its `.rev` sidecar pins the exact `base_sha256` (or `absent`) observed during that `stage` call (re-verified twice under the `.mnai-stage` lock), and `diff` fails closed with `ERR_STALE_REVISION` if the live file later changes. Automated hosts applying an approved `.stg` file externally should still verify `base_sha256` and `proposal_sha256` at apply time.

The locked commit protocol works as follows:

1. **Preview first (`--dry-run`):** `mnai stage --dry-run [--expected-base-sha256 HEX|absent] PATH CONTENT` (or `--from-file FILE`, or MCP `workspace_stage_edit` with `edits[]`, optional `expected_base_sha256`, and `dry_run: true`) validates the path, expected base hash, UTF-8 encoding, `1 MiB` proposal limit, `1 MiB` NUL-free UTF-8 base-file limit, secret-prefix check (on proposal, live base, and boundary-assembled patch), and inode uniqueness, returning `base_present`, `base_sha256`, `proposal_sha256`, and `expected_base_checked` without creating `.mnai-stage/`. *(Over MCP stdio, `edits[]` accepts up to `64` line-range `{start_line, end_line, replacement}` or single-match `{old_text, new_text}` patches against bases up to `1 MiB` within the `64 KiB` request frame. Full-file proposals larger than `64 KiB` up to `1 MiB` can be staged via CLI `stage --from-file`.)*
2. **Optional atomic diff & checkpoint (`--include-diff` / `--checkpoint`):** Under the same `.mnai-stage/` lock, `mnai` publishes the `.rev` sidecar and `.stg` file via descriptor-anchored operations (`openat`/`renameat`/`linkat` on POSIX), re-verifies the live file on disk (`live_untouched: true`, rolling back `.stg`/`.rev` automatically if live drift occurred), and when `--checkpoint` (`checkpoint: true`, `dry_run: false`) is set, writes `.mnai-stage/checkpoint.json` before releasing the lock. Passing `--include-diff` (`include_diff: true`) also embeds `live_sha256` and a replay-verified compact `diff` object (capped at `32 KiB`).
3. **Hardlink / case-alias guard:** Before committing, `mnai` checks whether another already-staged target resolves to the same underlying file identity (`st_dev`/`st_ino` on POSIX, volume serial + file index on Windows) under a different path spelling. If so, it rejects with `ERR_STALE_REVISION`.
4. **Immutable sidecar bound to `(path, proposal_sha256)`:** Each staged proposal writes `r_<sha256(path)>_<proposal_sha256>.rev` pinning the observed `base_sha256` (or `absent`).
   - Repeating the **same** proposal bytes after the live file has changed fails with `ERR_STALE_REVISION` because the existing `.rev` sidecar binds that proposal to the old base hash.
   - Staging **new** proposal bytes creates a new `.rev` sidecar bound to the current live base hash and atomically replaces the `.stg` file.
5. **Recovery & housekeeping:** `.rev` sidecars are immutable and accumulate over time. If a live file intentionally changed and you want to clear stale proposals or re-stage identical bytes against the new base, remove the old sidecar/stage files (or `rm -rf .mnai-stage`) and stage fresh.
6. **Legacy proposals without a `.rev` sidecar** are rejected with `ERR_INVALID_PROPOSAL` and require a fresh stage/review.
7. **Keep `.mnai-stage/` private:** Do not commit `.mnai-stage/` or publish revision sidecars, as they contain hashes of local workspace paths and file contents.

> **MCP agents never overwrite live files.** Staging via `workspace_stage_edit` (single-file or transactional multi-file `files[]` with deterministic `stage_receipt`) writes only inside `.mnai-stage/`. In `v0.5.0`, human operators can inspect and apply staged edits directly from the CLI (**strictly outside MCP**):
> - `mnai stage-status [--json]` — lists staged proposals, drift status (`CLEAN`, `STALE_LIVE_DRIFT`, `CREATE_NEW`), and current `stage_receipt`.
> - `mnai apply [--dry-run] [--force] [--receipt SHA256] (--all | PATH ...)` — verifies `O_DIRECTORY | O_NOFOLLOW`, `st_nlink == 1`, exact `mnai.revision.v1` base SHA-256 bindings, UTF-8/secret checks, and atomically commits staged files to live disk (rolling back on error).
> - `mnai discard (--all | PATH ...)` — removes staged proposals cleanly without altering live files.

---

## Multi-Hunk & Compact Review Diff Semantics (`diff` / `workspace_diff`)

When you run `mnai diff PATH [--max-bytes N] [--compact]` (or `mnai diff --compare BASE TARGET [--max-bytes N]`):

1. `mnai` verifies the `.stg` file (exact directory-entry spelling, UTF-8, no NULs, no secret prefixes, `<= 1 MiB`), the live file (if present, `<= 1 MiB`, UTF-8, no NULs), inode uniqueness, and the `.rev` sidecar.
2. **Byte comparison happens before redaction:**
   - `changed` is `false` only if the live file exists and is byte-for-byte identical to the staged proposal.
   - `eol_changed` compares line terminators (`LF`, `CRLF`, trailing newline vs. missing final newline) sequentially across both files, so it becomes `true` on line-ending edits and can also be `true` when the line count changes.
   - `redacted: true` indicates the live base contained secret tokens/PEM blocks that were redacted in the displayed diff (accompanied by `secret_kinds` and `redacted_lines`).
   - `masked_change: true` warns that raw bytes changed even though the redacted text looks identical to the proposal.
3. **Multi-hunk unified diff with SHA-256 replay verification:**
   - `diff` splits changed regions separated by more than `6` unchanged lines into separate unified hunks (up to 3 context lines around each change), reporting `hunk_count`, `verified_replay` (confirming replaying the computed edits reproduces the exact target SHA-256), and optional `--max-bytes N` budgeting (`truncated: true` when the diff output exceeds the requested budget).
   - With `--compact` (or `--compare BASE TARGET`), `mnai` emits a structured compact edit review (`status: "verified"` or `"abstain"`, `base_sha256`, `target_sha256`, `edits[]`, `added_lines`, `removed_lines`) instead of a unified diff string. If a comparison target exceeds `1 MiB`, `--compare` returns a structured `"status": "abstain"` object with `"doNotRetryShell": true`.
   - Unified `diff` output is designed for human/agent review, not for `git apply` (use raw `base_sha256` / `proposal_sha256` and the `.stg` file for exact application).
4. **Post-render re-check:** Before returning, `mnai` re-verifies the `.stg`, live file, and `.rev` sidecar so concurrent drift fails closed (`ERR_STALE_REVISION`, `ERR_BASE_UNAVAILABLE`, `ERR_INVALID_PROPOSAL`, or `DENY`).

---

## Snapshot-Bound Cursor Pagination (`search` & `list`)

Both `search` (up to `64` hits or `64 KiB` output per page) and `list` (`128` entries/page) return deterministic, sorted pages bound to the scanned scope:

- `snapshot_sha256` hashes the query/scope (including patterns, compact/count_only/context modes), every enumerated file path, every successfully scanned file's SHA-256 (or `-` if skipped), and the omission counters.
- `next_cursor` has the form `<sha256(snapshot_sha256 + ":" + skip)>:<skip>` (where `skip` is the exact next match index, supporting both fixed-count and byte-capped pages).
- On subsequent pages, `mnai` recomputes the snapshot and verifies the cursor matches. If represented paths, successful file digests, or omission statistics changed between pages, `mnai` rejects the stale cursor (`DENY`). *(A file that remained skipped on both pages retains the same `-` marker.)*

### Interpreting Coverage Fields

Never treat `"count": 0` as proof that a string is absent across the entire directory unless **`"scan_complete": true`** (and **`"complete": true`**, **`"has_more": false`** when expecting all hits on one page) — and note that intentionally excluded entries (`.git`, `.mnai-stage`, and the 19 canonical secret-filename patterns) do not clear `scan_complete: true` or `complete: true`:

| Field | Meaning |
| :--- | :--- |
| `scanned_files` | Eligible files successfully streamed and included in the scan |
| `skipped_files` | Regular files skipped due to size (`> 16 MiB`), line length (`> 2 MiB` in search), binary/NUL bytes or invalid UTF-8 (in search), or read failure |
| `depth_omissions` | Directories skipped because nesting exceeded `16` levels |
| `limit_omissions` | Entries skipped because the `4,096`-file cap was reached |
| `unavailable_entries` | Symlinks, denied/long/invalid-UTF-8/secret-prefixed paths, non-regular entries, or unreadable directories |
| `total_matches` / `matched_files` | (`search`) Exact total matching lines and matching files across the entire scanned scope, returned directly on page 1 (add `--include-total-count` / `include_total_count: true` for per-file `file_counts[]`) |
| `scan_complete` | (`search`) `true` when all omission counters above are `0` — even on page 1 when `has_more` is `true`, proving `total_matches` and `matched_files` are exact without paging further |
| `complete` | `true` only when all omission counters above are `0` **and** `has_more` is `false` (every matching hit or entry has been returned) |

---

## Double-Scan Workspace Checkpoints (`checkpoint --workspace`)

`mnai checkpoint --workspace` builds two in-memory manifests, hashes each into a single SHA-256 digest, and saves only the aggregate counts and digests:

1. **Workspace digest (`workspace_sha256`):** Hashes sorted `path\tsha256\n` entries over all regular files in scope (excluding `.git`, `.mnai-stage`, canonical secret filenames, optional `--exclude NAME`, and a root `./<leaf>` **symlink** matching `argv[0]`). A regular `./mnai` binary file in the workspace root **is** included unless excluded via `--exclude mnai`.
2. **Staging digest (`staged_sha256`):** Hashes sorted `path\tsha256\n` entries over all canonical raw staged proposals `.mnai-stage/s_*.stg` (not filtered by `--scope` or `--exclude`).

To guard against mid-scan mutations, `mnai` runs **two full consecutive scans** and writes `.mnai-stage/checkpoint.json` only if both scans produce byte-identical receipt content and identical omitted-symlink counts.

- **Not an atomic filesystem snapshot:** Use a single-writer disposable workspace.
- **Fail-closed on omissions:** By default, any symlink, depth overflow (`> 16`), file-count overflow (`> 4,096`), denied/unavailable entry, or unreadable file causes `checkpoint` to fail (usually with a JSON diagnostic on stderr; some staging/read errors emit the bare token `ERR_INCOMPLETE_OR_UNSTABLE_CHECKPOINT`). Recovery flags (CLI only):
  - `--ignore-symlinks` — skip symlinks and include `"omitted_symlinks": N` in stdout JSON (not stored inside `checkpoint.json`)
  - `--exclude NAME` — exclude one exact directory or filename segment (e.g., `--exclude node_modules` or `--exclude mnai`)
  - `--scope SUBDIR` — restrict the workspace file scan to a single subdirectory
