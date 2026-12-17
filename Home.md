# Machine-Native AI Toolkit (`mnai`) Wiki

**`mnai`** is a zero-dependency ISO C17 command-line tool and headless stdio MCP server for deterministic, secret-aware workspace inspection, structured data queries, multi-hunk staged edit review, compiler/sanitizer log reduction, workspace checkpoints, and checksummed UTF-8 containers (**Format 1B**).

> **Release status (`v0.4.0` Development Preview):** Interfaces can change prior to `v1.0.0`. Prebuilt binaries are published via GitHub **Immutable Releases** (with cryptographic release attestations and `SHA256SUMS.txt`) for **macOS (`darwin-arm64`, macOS 12.0+)**, **Linux (`linux-x86_64`, `linux-arm64`)**, and **Windows (`windows-x86_64.exe`)**, verified across strict C17/C23 draft builds and sanitizer suites. Source code and tests are licensed under **Apache-2.0**; the Format 1B specification is dedicated to the public domain under **CC0-1.0**.

---

## What `mnai` Does

When AI agents or automation scripts inspect, query, and edit a workspace, four failure modes show up repeatedly:

1. **Unbounded context reads & silent omissions:** Reading whole files or running ad-hoc search commands blows through context limits or silently skips large/unreadable files without telling the caller that coverage was incomplete.
2. **Accidental secret exposure & blind overwrites:** Raw file reads can dump `.env` files, SSH/TLS keys, cloud credentials, API tokens, or PEM private keys straight into model context, and direct file writes can overwrite live files without review.
3. **Noisy data, diffs, and build logs:** Raw CSV/JSON/JSONL dumps, single-block diffs, and verbose compiler JSONL or ASan/UBSan crash traces burn context windows on repetitive structure and host paths.
4. **Auditability and runtime footprint:** Small self-contained tools are easier to inspect, compile, and verify than multi-package runtimes.

`mnai` packages these primitives into a single ~352 KB ISO C17 translation unit (`mnai.c` + `mnai.h`) with **zero external runtime dependencies**:

- **Bounded, streaming workspace inspection:** `list`, `search` / `grep` (up to 16 MiB per file, up to 16 literal patterns, `--compact`, `--count-only`, `--include-total-count`, `--context N`, exact page-1 `total_matches`/`matched_files`/`scan_complete`, snapshot-bound cursor pagination, and explicit omission counters), `read` (optional 1-based line ranges up to 64 KiB output cap with `secret_kinds`/`redacted_lines` metadata), `code-slice`, `transcript-slice`, `clean`, and `diff-slice`.
- **Deterministic structured data queries:** `query` parses UTF-8 CSV/TSV/DSV, JSON, and JSONL/NDJSON files up to 4 MiB under a 64 KiB output cap with pre-filter secret redaction, `--filter`, `--group-by`, `--select`, `--count-only`, `--schema-only`, `--limit`/`--offset`, and SHA-256 provenance.
- **Compiler & sanitizer trace reduction:** `diagnostics` (`diag`) losslessly deduplicates compiler JSONL diagnostics (`diagnostic-lines-v1`) with raw SHA-256 expand/verify; `sanitizer` (`reduce-trace`) reduces AddressSanitizer, UBSan, TSan, and LSan traces to error kind, fault operation, and compact stack frames with absolute host paths stripped.
- **Secret-aware path jail & content redaction:** Blocks workspace escapes, Windows reserved devices/trailing dots/spaces/8.3 aliases, symlinks/reparse points (`openat` component walk on POSIX; `CreateFileW` + `GetFinalPathNameByHandleW` on Windows), 20 canonical secret filenames (case-insensitive), and internal metadata (`.git`, `.mnai-stage`); redacts recognized token prefixes and PEM blocks on read/search/query/diff; streams large files in `guard --json` (batched up to 16 paths via CLI or MCP `paths[]`).
- **Atomic non-destructive edit staging & multi-hunk review:** `stage` writes UTF-8 proposals up to 1 MiB (inline, via `--from-file`, or over MCP via compact `edits[]` line-range or exact `old_text`/`new_text` patches) into `.mnai-stage/` with an immutable base-revision sidecar without modifying live files — supporting optional pre-stage optimistic concurrency checks (`--expected-base-sha256 HEX|absent` / `expected_base_sha256`), replay-verified diffs + post-stage `live_untouched` checks (`--include-diff`), and atomic `.mnai-stage/checkpoint.json` updates (`--checkpoint`) in a single call. `diff` renders secret-redacted multi-hunk unified review diffs or SHA-256-verified compact edit reviews (`--compact`, `--max-bytes`, `--compare BASE TARGET`) and fails closed (`ERR_STALE_REVISION`) on post-stage drift.
- **Deterministic workspace checkpoints:** `checkpoint --workspace` performs two consecutive scans across regular workspace files and staged proposals, verifies they match identically, and writes aggregate counts and SHA-256 digests to `.mnai-stage/checkpoint.json`.
- **Format 1B compact containers:** `fold` and `unfold` pack/unpack strict UTF-8 payloads into a minimal 40-byte-header binary container (`MN\x01\x00` + length + raw SHA-256 + payload), refusing secret-bearing payloads in both directions and independently verifiable with the pure-Python `reference_decoder.py`.
- **Headless stdio MCP server:** `mcp-serve` exposes 8 zero-write read-only tools (`--read-only`) or 10 workspace tools (default mode allows `workspace_checkpoint` writes and `dry_run: true` stage previews; `--allow-stage` permits staged proposals) over newline-delimited JSON-RPC 2.0 (`protocolVersion: "2025-11-25"`) with a 64 KiB request frame, batched `reads[]`/`queries[]`/`paths[]`, atomic `workspace_stage_edit(edits[], include_diff, checkpoint)`, persistent sessions (optional `--max-calls N`), and compact `initialize.instructions`.

---

## How `mnai` Fits Together

```text
  Human / Script / AI Agent Host
        │
        ├──► Direct CLI (./mnai <command> ...)
        │       │
        │       ├──► Path Jail & Content Redaction ──► Read / Search / List / Query / Guard
        │       │                                  ──► Diagnostics / Sanitizer Trace Reducers
        │       │                                  ──► Staged Proposals, Multi-Hunk Diff & Checkpoints (.mnai-stage/)
        │       └──► Format 1B Store (fold / unfold / text checkpoint)
        │                ▲
        │                └── Independent verification: reference_decoder.py (Python 3 stdlib)
        │
        └──► Stdio MCP Server (./mnai mcp-serve --workspace DIR [--read-only | --allow-stage] [--max-calls N])
                │
                ▼
             6-Predicate MCP Gate (allowed tool · path · no symlinks · clean frame · call budget · mode)
                │
                ├──► 8 Read-Only Tools (Read/Batch · Search · List · Query/Batch · Diff · Guard · Diagnostics · Sanitizer)
                └──► 2 Staging/Checkpoint Tools (Stage Proposals & Workspace Checkpoint in .mnai-stage/; live files untouched)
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
| [Security Boundaries and Design](https://github.com/jamese24/mnai/wiki/Security-Boundaries-and-Design) | 20-name path jail, OS no-follow opens, content redaction, explicit threat-model limits, origin/AI disclosure, and licensing |
| [Benchmarks](https://github.com/jamese24/mnai/wiki/Benchmarks) | Reproducible Tier 1 deterministic benchmarks (`B1`–`B7`) across macOS `arm64` and Linux `x86_64`, plus Tier 2 paired live-agent A/B benchmarks (`S1`–`S5` + `NC`, `N=10`, `420` trials + immutable `v0.3.0` archive) |

---

## Quick Links

- **Repository:** [jamese24/mnai](https://github.com/jamese24/mnai)
- **Releases & Checksums:** [Releases](https://github.com/jamese24/mnai/releases)
- **Security Policy:** [SECURITY.md](https://github.com/jamese24/mnai/blob/main/SECURITY.md)
- **Format 1B Specification (`CC0-1.0`):** [FORMAT_SPEC.md](https://github.com/jamese24/mnai/blob/main/FORMAT_SPEC.md)
- **License & Attribution:** [LICENSE](https://github.com/jamese24/mnai/blob/main/LICENSE) · [NOTICE](https://github.com/jamese24/mnai/blob/main/NOTICE)
