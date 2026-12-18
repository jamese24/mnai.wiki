# Machine-Native AI Toolkit (`mnai`) Wiki

**`mnai`** is a zero-dependency ISO C17 command-line tool and headless stdio MCP server for deterministic, secret-aware workspace inspection, structured data queries, multi-hunk staged edit review, compiler/sanitizer log reduction, workspace checkpoints, and checksummed UTF-8 containers (**Format 1B**).

> **Release status (`v0.5.0` Development Preview):** Interfaces can change prior to `v1.0.0`. Prebuilt binaries are published via GitHub **Immutable Releases** (with cryptographic release attestations and `SHA256SUMS.txt`) for **macOS (`darwin-arm64`, macOS 12.0+)**, **Linux (`linux-x86_64`, `linux-arm64`)**, and **Windows (`windows-x86_64.exe`)**, verified across strict C17/C23 draft builds and sanitizer suites. Source code and tests are licensed under **Apache-2.0**; the Format 1B specification is dedicated to the public domain under **CC0-1.0**.

---

## What `mnai` Does

When AI agents or automation scripts inspect, query, and edit a workspace, four failure modes show up repeatedly:

1. **Unbounded context reads & silent omissions:** Reading whole files or running ad-hoc search commands blows through context limits or silently skips large/unreadable files without telling the caller that coverage was incomplete.
2. **Accidental secret exposure & blind overwrites:** Raw file reads can dump `.env` files, SSH/TLS keys, cloud credentials, API tokens, or PEM private keys straight into model context, and direct file writes can overwrite live files without review.
3. **Noisy data, diffs, and build logs:** Raw CSV/JSON/JSONL dumps, single-block diffs, and verbose compiler JSONL or ASan/UBSan crash traces burn context windows on repetitive structure and host paths.
4. **Auditability and runtime footprint:** Small self-contained tools are easier to inspect, compile, and verify than multi-package runtimes.

`mnai` packages these primitives into a single ~758 KB ISO C17 translation unit (`mnai.c` + `mnai.h`) with **zero external runtime dependencies**:

- **Bounded, streaming workspace inspection:** `list` (`--glob`, `--ext`, `--summary-only` extension/top-dir totals, sorted pagination), `search` / `grep` (up to 16 MiB per file, up to 16 patterns or MCP `searches[]` up to 8, linear-time Thompson NFA `-E`/`--regex` `<= 256` states post-redaction, `-i`, `-w`, brace `--glob` / `--exclude-glob` / `--ext`, `--group-matches`, `--compact`, `--count-only`, `--include-total-count`, `--context N`, exact page-1 `total_matches`/`total_occurrences`/`matched_files`/`scan_complete`, snapshot-bound cursors, and zero-match `regex_suspected` hints), `read` (optional 1-based line ranges up to 64 KiB cap with `secret_kinds`/`redacted_lines`, `"sha256": "[REDACTED]"` on redacted files, and mixed-batch zero-oracle `DENY`), `code-slice`, `transcript-slice`, `clean`, and `diff-slice`.
- **Deterministic structured data queries:** `query` parses UTF-8 CSV/TSV/DSV, JSON, and JSONL/NDJSON files up to 4 MiB under a 64 KiB output cap with pre-filter secret redaction (including within-row PEM state), typed numeric/null/length/array `--filter` operators with exact 64-bit integer precision, `--group-by`, SQL-style `--agg` (`count(*)`, `sum`, `avg`, `min`, `max`, `count_distinct`), bounded top-K `--order-by`, `--select`, `--count-only`, `--schema-only` (`column_types` + redacted `sample_row`), `--limit`/`--offset`, and SHA-256 provenance.
- **Compiler & sanitizer trace reduction:** `diagnostics` (`diag`) auto-detects lossless compiler JSONL (`diagnostic-lines-v1`, byte-exact `--expand --raw --sha256`) vs. plain-text compiler logs (`compiler-text-v1`: GCC/Clang/MSVC/rustc/Go/tsc/ruff) with ANSI stripping before redaction, `by_code`, `by_file`, and `distinct_files_by_extension`; `sanitizer` (`reduce-trace`) reduces AddressSanitizer, UBSan, TSan, and LSan traces to error kind, fault operation, and compact stack frames with absolute host paths stripped.
- **Secret-aware path jail & content redaction:** Blocks workspace escapes, Windows reserved devices/trailing dots/spaces/8.3 aliases, symlinks/reparse points (`openat` component walk on POSIX; `CreateFileW` + `GetFinalPathNameByHandleW` on Windows), 19 canonical secret-filename patterns (case-insensitive), and internal metadata (`.git`, `.mnai-stage`); redacts recognized token prefixes and PEM blocks on read/search/query/diff/compiler-text diagnostics; streams large files in `guard --json` (batched up to 16 paths via CLI or MCP `paths[]`).
- **Atomic non-destructive edit staging, multi-hunk review & CLI-only operator apply:** `stage` writes UTF-8 proposals up to 1 MiB (inline, via `--from-file`, or over MCP via single-file `edits[]` or transactional multi-file `files[]` up to 16 files with `stage_receipt`) into `.mnai-stage/` with immutable base-revision sidecars without modifying live files — supporting `--expected-base-sha256`, `--include-diff`, and `--checkpoint`. `diff` (and MCP `workspace_diff(paths[])`) renders secret-redacted multi-hunk unified diffs or compact edit reviews. Human operators review, commit, or discard staged edits strictly via CLI-only `stage-status`, `apply`, and `discard` (plus `<3 ms` CLI-only `mnai hook` for `PreToolUse` guarding/rerouting).
- **Deterministic workspace checkpoints:** `checkpoint --workspace` performs two consecutive scans across regular workspace files and staged proposals, verifies they match identically, and writes aggregate counts and SHA-256 digests to `.mnai-stage/checkpoint.json`.
- **Format 1B compact containers:** `fold` and `unfold` pack/unpack strict UTF-8 payloads into a minimal 40-byte-header binary container (`MN\x01\x00` + length + raw SHA-256 + payload), refusing secret-bearing payloads in both directions and independently verifiable with the pure-Python `reference_decoder.py`.
- **Headless stdio MCP server:** `mcp-serve` exposes 8 zero-write read-only tools (`--read-only`) or 10 workspace tools (default mode allows `workspace_checkpoint` writes and `dry_run: true` stage previews; `--allow-stage` permits staged proposals) over newline-delimited JSON-RPC 2.0 (`protocolVersion: "2025-11-25"`) with a 64 KiB request frame, compact schema budget (`tools/list <= 6,500 B`), silent synonym normalization, repairable `-32602` unknown-arg hints, batched `reads[]`/`queries[]`/`searches[]`/`paths[]`/`files[]`, persistent sessions (optional `--max-calls N`), and compact `initialize.instructions`. Operator commands (`stage-status`, `apply`, `discard`, `hook`) are **never** exposed over MCP.

---

## How `mnai` Fits Together

```text
  Human / Script / AI Agent Host
        │
        ├──► Direct CLI (./mnai <command> ...)
        │       │
        │       ├──► Path Jail & Content Redaction ──► Read / Search / List / Query / Guard
        │       │                                  ──► Diagnostics (JSONL + Compiler Text) / Sanitizer
        │       │                                  ──► Staged Proposals, Diff & Checkpoints (.mnai-stage/)
        │       ├──► Operator-Only CLI (outside MCP) ──► stage-status / apply / discard / hook
        │       └──► Format 1B Store (fold / unfold / text checkpoint)
        │                ▲
        │                └── Independent verification: reference_decoder.py (Python 3 stdlib)
        │
        └──► Stdio MCP Server (./mnai mcp-serve --workspace DIR [--read-only | --allow-stage] [--max-calls N])
                │
                ▼
             6-Predicate MCP Gate (allowed tool · path · no symlinks · clean frame · call budget · mode)
                │
                ├──► 8 Read-Only Tools (Read/Batch · Search/Regex · List · Query/Agg · Diff/Batch · Guard · Diagnostics · Sanitizer)
                └──► 2 Staging/Checkpoint Tools (Single/Multi-File Stage & Workspace Checkpoint in .mnai-stage/; live files untouched)
```

---

## Wiki Contents

| Page | What You Will Find |
| :--- | :--- |
| [Getting Started](https://github.com/jamese24/mnai/wiki/Getting-Started) | Prerequisites, building from source, verifying the 4 prebuilt binaries (`macOS`, `Linux`, `Windows`), and a runnable walkthrough |
| [CLI Reference](https://github.com/jamese24/mnai/wiki/CLI-Reference) | Reference for every command, alias, flag, JSON response field, hard limit, and exit code |
| [MCP Bridge Guide](https://github.com/jamese24/mnai/wiki/MCP-Bridge-Guide) | Running `mnai mcp-serve`, modes (`--read-only`, default, `--allow-stage`, `--max-calls`, `--raw-parity`), all 10 tool schemas, JSON-RPC limits, and host setup |
| [Staged Edits and Checkpoints](https://github.com/jamese24/mnai/wiki/Staged-Edits-and-Checkpoints) | `.mnai-stage/` layout, revision binding, multi-hunk & compact diff semantics, cursor pagination, and double-scan workspace checkpoints |
| [Format 1B and Decoder](https://github.com/jamese24/mnai/wiki/Format-1B-and-Decoder) | Wire layout for Format 1B (`CC0-1.0`), `fold`/`unfold` usage, and independent verification with `reference_decoder.py` |
| [Security Boundaries and Design](https://github.com/jamese24/mnai/wiki/Security-Boundaries-and-Design) | 19-pattern path jail, OS no-follow opens, content redaction, `mnai hook` scope, explicit threat-model limits, origin/AI disclosure, and licensing |
| [Benchmarks](https://github.com/jamese24/mnai/wiki/Benchmarks) | Reproducible `v0.5.0` Tier 1 deterministic benchmarks (`B1`–`B8`, `N=50`, `8/8 PASS`) and Tier 2 paired live-agent A/B benchmarks (`1,480` total trials: `1,120`-trial `N=10` Core + Neutral `S6` + `360`-trial `N=5` Co-Installed Arm C), plus preserved `v0.4.0` and `v0.3.0` archives |

---

## Quick Links

- **Repository:** [jamese24/mnai](https://github.com/jamese24/mnai)
- **Releases & Checksums:** [Releases](https://github.com/jamese24/mnai/releases)
- **Security Policy:** [SECURITY.md](https://github.com/jamese24/mnai/blob/main/SECURITY.md)
- **Format 1B Specification (`CC0-1.0`):** [FORMAT_SPEC.md](https://github.com/jamese24/mnai/blob/main/FORMAT_SPEC.md)
- **License & Attribution:** [LICENSE](https://github.com/jamese24/mnai/blob/main/LICENSE) · [NOTICE](https://github.com/jamese24/mnai/blob/main/NOTICE)
