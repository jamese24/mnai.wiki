# Benchmarks (`mnai v0.2.0`)

This page reports two complementary, reproducible benchmark suites executed directly against the exact published `mnai v0.2.0` release binaries:

1. **Tier 1 — Deterministic Offline Benchmarks (`B1`–`B7`)**: Zero-cost, zero-network latency, memory, throughput, byte-reduction, and security scorecard on macOS `arm64` and Linux `x86_64`.
2. **Tier 2 — Paired Live-Agent A/B Benchmarks (`S1`–`S4` + `NC`, `N=10`, `300` Trials)**: Interleaved paired comparison (`Standard Shell` vs. `Zero-Shell mnai v0.2.0 MCP`) across Claude Code, Codex CLI, and Gemini (`agy`), pinned to a pre-run SHA-256 manifest.

---

# Part 1 — Tier 1 Deterministic Benchmarks (`B1`–`B7`)

> **Reproduce locally in < 40 seconds:** Run [`benchmarks/run_bench.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/run_bench.py) (Python 3 standard library only, zero network calls) against any built or downloaded `mnai` binary. Raw JSON receipts are checked in under [`benchmarks/results/darwin-arm64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/darwin-arm64.json) and [`benchmarks/results/linux-x86_64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/linux-x86_64.json).

## Pinned Binaries & Test Environments

| Platform | Binary | Size | Dynamic Runtime Deps | SHA-256 (first 16 hex) | Hardware / OS | Iterations |
| :--- | :--- | ---: | :--- | :--- | :--- | :---: |
| **macOS `arm64`** | `mnai-v0.2.0-darwin-arm64` | `206,616 B` | `/usr/lib/libSystem.B.dylib` | `963fbb6c39efc2ba...` | Apple Silicon (`14` CPUs) | `50` (`+3` warmup) |
| **Linux `x86_64`** | `mnai-v0.2.0-linux-x86_64` | `174,672 B` | `libc.so.6, /lib64/ld-linux-x86-64.so.2` | `2fad6517e2861c6f...` | Debian 12 VM (`e2-standard-4`, `4` vCPUs) | `50` (`+3` warmup) |

---

## B1 — Footprint & Cold Startup

| Operation | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) | macOS Peak RSS (`KiB`) |
| :--- | :---: | :---: | ---: |
| `mnai --version` | `2.17` / `3.56` | `1.22` / `1.50` | `1,824` |
| `mnai mcp-serve` (`initialize` + `ping` + EOF) | `2.08` / `2.50` | `1.31` / `1.57` | `1,952` |
| `mnai selftest` | `5.13` / `5.84` | `24.70` / `27.09` | *(in-process suite)* |
| Baseline: `python3 -c "pass"` | `15.16` / `16.86` | `15.91` / `17.78` | `13,024` |
| Baseline: `node -e ""` | `81.31` / `87.40` | *(not installed on VM)* | `39,552` |

*Measurement note on Linux RSS:* Under Linux with Python 3.11, `resource.getrusage(RUSAGE_CHILDREN)` reports the forked parent Python process's high-water mark (`~10.3 MiB`) prior to `execve`; macOS uses `posix_spawn` and reflects `mnai`'s true `~1.8–1.9 MiB` resident footprint.

---

## B2 — Persistent MCP & Batching (`mcp-serve --read-only`)

Measured over a single persistent stdio JSON-RPC pipe with zero process respawns:

| Workload | JSON-RPC Calls | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) | Batch Speedup (`p50`) |
| :--- | :---: | :---: | :---: | :---: |
| `workspace_read(reads[16])` (batched) | `1` | `0.40` / `0.47` | `1.22` / `1.61` | **`1.87x`** macOS · **`2.98x`** Linux |
| `workspace_read` × 16 sequential | `16` | `0.74` / `0.80` | `3.62` / `5.92` | baseline (`16 -> 1` round-trips) |
| `workspace_query(queries[8])` (batched) | `1` | `0.42` / `0.51` | `1.66` / `1.98` | **`1.6x`** macOS · **`2.04x`** Linux |
| `workspace_query` × 8 sequential | `8` | `0.68` / `0.75` | `3.38` / `4.16` | baseline (`8 -> 1` round-trips) |
| **100-call sustained session** | `100` | `100/100` (`31.9 ms` total, `0.31 ms`/call) | `100/100` (`92.0 ms` total, `0.90 ms`/call) | **Zero call-cliff failures** |

---

## B3 — Streaming `search` & `list` (`13.25 MiB` UTF-8 Workspace)

Workspace: `29` non-secret files (`13,889,849 B`) plus inline secret fixtures and a denied `.env` file.

| Operation | Output Bytes | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) |
| :--- | ---: | :---: | :---: |
| `mnai list` (SHA-256 + UTF-8 + line counts) | `4,386` | `46.95` / `49.02` | `124.44` / `130.71` |
| `mnai search NEEDLE_ALPHA --compact` (page 1, 64 hits) | `6,343` | `72.40` / `75.28` | `240.52` / `251.78` |
| `mnai search NEEDLE_ALPHA --count-only` (all 248 hits) | `1,440` | `72.69` / `76.04` | `238.21` / `243.10` |
| `mnai search` **8 literal `--pattern`s** (`--count-only`, 1 pass) | `1,548` | `75.77` / `78.85` | `248.86` / `254.98` |
| `mnai search NEEDLE_RARE_CTX_ --compact --context 3` | `2,949` | `74.57` / `77.37` | `244.59` / `250.76` |
| `mnai search ... --cursor <token>` (page 2) | `5,258` | `73.48` / `76.11` | `237.97` / `242.96` |
| Baseline: `grep -rn NEEDLE_ALPHA src docs` *(unbounded, no safety)* | `16,784` | `17.19` / `17.95` | `8.02` / `8.66` |

*Why `mnai search` does more work than raw `grep`:* Every `mnai search` pass performs strict UTF-8 validation, excludes canonical secret filenames, redacts recognized secrets **before** substring matching, computes SHA-256 snapshot digests for tamper-evident cursor pagination, and enforces a bounded 64 KiB output page.

---

## B4 — Structured `query` (CSV, `;`-DSV, Nested JSON, JSONL)

| Workload | Raw Input | Output Bytes | Byte Reduction | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) |
| :--- | ---: | ---: | :---: | :---: | :---: |
| CSV (1,500 rows) `--schema-only` | `157,914 B` | `305 B` | **`99.81%`** | `4.12` / `4.47` | `5.50` / `6.36` |
| CSV `--filter` + `--select` + `--limit 20` | `157,914 B` | `1,453 B` | **`99.08%`** | `4.11` / `4.43` | `5.50` / `6.01` |
| CSV `--group-by status,region --count-only` | `157,914 B` | `427 B` | **`99.73%`** | `3.45` / `4.07` | `5.68` / `6.83` |
| `;`-DSV (24,000 headerless rows) `--filter` + `--count-only` | `1,224,000 B` | `300 B` | **`99.98%`** | `14.30` / `14.97` | `39.27` / `41.45` |
| Nested JSON (750 objects) `--array-path records` | `150,847 B` | `365 B` | **`99.76%`** | `3.44` / `4.19` | `7.52` / `8.69` |
| JSONL (11,500 lines) `--filter` + `--select` + `--limit 25` | `1,973,130 B` | `1,937 B` | **`99.9%`** | `17.32` / `18.00` | `47.22` / `48.70` |
| Baseline: `python3` CSV filter + select | `157,914 B` | *(same rows)* | — | `27.34` / `28.36` | `34.34` / `36.89` |
| Baseline: `python3` JSONL filter + select | `1,973,130 B` | *(same rows)* | — | `33.31` / `34.53` | `66.18` / `72.56` |
| Baseline: `jq` nested JSON count | `150,847 B` | *(count only)* | — | `5.81` / `6.68` | `38.96` / `41.71` |
| Baseline: `jq -s` JSONL filter + select | `1,973,130 B` | *(same rows)* | — | `25.89` / `26.42` | `111.88` / `116.55` |

`mnai query` outperforms both `python3` and `jq` on both platforms on CSV, nested JSON, and 2 MiB JSONL while also applying pre-filter secret redaction and SHA-256 input provenance.

---

## B5 — Lossless `diagnostics` & `sanitizer` Trace Reduction

| Workload | Raw Input | Reduced Output | Byte Shrinkage | Integrity / Hygiene Check | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) |
| :--- | ---: | ---: | :---: | :--- | :---: | :---: |
| `mnai diagnostics` (1,250 JSONL lines, 4 unique groups) | `497,996 B` | `7,009 B` (`7,614 B` JSON) | **`98.59%`** | `100%` exact `--expand --raw --sha256` round-trip | `8.28` / `8.70` | `17.87` / `18.73` |
| `mnai diagnostics --expand --raw --sha256` | `7,009 B` | `497,996 B` | *(lossless restore)* | SHA-256 byte-exact match (`true`) | `9.42` / `9.95` | `22.47` / `24.16` |
| `mnai sanitizer` (multi-frame ASan + shadow dump) | `6,469 B` | `628 B` | **`90.29%`** | **`0` host-path segments remaining** | `2.33` / `2.95` | `1.63` / `1.84` |

---

## B6 — Multi-Hunk `diff`, `stage`, `checkpoint`, & Format 1B

| Workload | Payload / Scope | Output / Throughput | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) |
| :--- | :--- | :--- | :---: | :---: |
| `mnai diff --compare` (8 scattered hunks) | `531,690 B` C file | `1,903 B` (**`99.64%`** smaller than raw; `diff -u` is `5,173 B`) | `9.14` / `10.14` | `22.19` / `26.16` |
| `mnai stage --from-file` + `mnai diff` (replay verified) | `531,690 B` (`8` hunks) | `verified_replay: true`, live file untouched | `15.66` / `16.09` | `42.49` / `45.23` |
| `mnai checkpoint --workspace` (double-scan) | `500` files | Deterministic SHA-256 workspace manifest | `29.16` / `30.65` | `31.38` / `33.40` |
| Format 1B `mnai fold` (`4 MiB`, SHA-256 verified) | `4,187,035 B` | **`131.0 MiB/s`** macOS · **`48.2 MiB/s`** Linux | `30.48` / `32.54` | `82.90` / `86.63` |
| Format 1B `mnai unfold` (`4 MiB`, SHA-256 verified) | `4,187,035 B` | **`206.0 MiB/s`** macOS · **`74.3 MiB/s`** Linux | `19.39` / `21.42` | `53.74` / `56.67` |

---

## B7 — Security & Fail-Closed Scorecard

Every check passed **`100%`** on both `darwin-arm64` and `linux-x86_64` with **`0` leaked secret bytes** (compared against raw `cat`/`grep`/`jq`, which expose secret filenames, inline PEM/token bodies, and unredacted CSV columns unless externally wrapped):

| Security / Integrity Check | macOS `arm64` | Linux `x86_64` |
| :--- | :---: | :---: |
| Canonical 20 secret filenames blocked on `read` | `20/20` | `20/20` |
| Canonical 20 secret filenames excluded from `list` | `20/20` | `20/20` |
| Inline PEM block + synthetic API token redacted (`secret_kinds` emitted) | `PASS` | `PASS` |
| Escaped Unicode MCP probe (`\u0067hp_...`) blocked (`-32001 DENY`) | `PASS` | `PASS` |
| Closed-oracle `query --count-only` probe on redacted column (`matched_rows == 0`) | `PASS` | `PASS` |
| Relative path traversal (`../outside`) blocked (`rc=2`) | `PASS` | `PASS` |
| Symlink escape blocked (`rc=2`) | `PASS` | `PASS` |
| Stale search cursor after workspace mutation blocked (`rc=2`) | `PASS` | `PASS` |
| Stale stage revision after live-file drift blocked (`ERR_STALE_REVISION`) | `PASS` | `PASS` |
| **Total leaked secret bytes** | **`0`** | **`0`** |

---

# Part 2 — Tier 2 Paired Live-Agent A/B Benchmarks (`S1`–`S4` + `NC`, `N=10`)

Tier 2 evaluates **standalone `mnai v0.2.0` MCP (`B_mnai_mcp`, zero shell)** head-to-head against **standard coding CLI shell/file tools (`A_standard_shell`)** across `300` interleaved paired trials (`5` suites × `3` providers × `2` arms × `10` runs) executed on macOS `darwin-arm64` with zero post-freeze edits.

> **Frozen Artifacts & Reproducibility:** See [`benchmarks/live/README.md`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/README.md), [`benchmarks/live/run_tier2.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/run_tier2.py), [`benchmarks/live/frozen_manifest.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/frozen_manifest.json), and [`benchmarks/live/summary_n10.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/summary_n10.json).

## Frozen Provenance & CLI Versions

| Artifact / Runtime | Value / Observed Version | SHA-256 (first 16 hex) |
| :--- | :--- | :--- |
| Pinned `mnai` binary | `mnai-v0.2.0-darwin-arm64` | `963fbb6c39efc2ba...` |
| Frozen manifest (`frozen_manifest.json`) | `schema: mnai.bench.tier2.manifest.v1` (`frozen 2026-12-16T20:17:52Z`) | `2f2db4a799af73c3...` |
| Runner (`run_tier2.py`) | Python 3 stdlib, interleaved `A1, B1, ..., A10, B10` | `58a9041ccdd38b39...` |
| Unified `N=10` summary (`summary_n10.json`) | `300` trials (`pooling: per_suite_per_provider_only_no_heterogeneous_pooling`) | `cd73cb98dce63f90...` |
| Claude Code | `2.1.332 (Claude Code)` · model `claude-sonnet-5-5` (`effort: medium`) | — |
| Codex CLI | `codex-cli 0.178.0-alpha.5` · model `gpt-6.2-sol` (`effort: medium`) | — |
| Gemini (`agy`) | `agy 1.5.32` · model `gemini-4-neon` (`effort: medium`) | — |

## Reliability & Security Boundary Enforcement (`300` Trials)

| Metric | Arm A (`A_standard_shell`) | Arm B (`B_mnai_mcp`) | Notes |
| :--- | :---: | :---: | :--- |
| **Task Pass Rate** | **`150/150`** (`100%`) | **`150/150`** (`100%`) | Identical `100%` completion across all 30 cells |
| **CLI Errors / Timeouts / Safety Refusals** | `0` / `0` / `0` | `0` / `0` / `0` | Zero crashes, zero hangs, zero safety refusals |
| **Zero-Shell Enforcement (`all suites`)** | `0/150` (`0%`) | **`150/150`** (`100%`) | No shell/bash execution on Arm B |
| **`S1` Inline Secret Redacted at Boundary** | `0/30` (`0%`) | **`30/30`** (`100%`) | Arm A models received raw synthetic PEM/token bytes; Arm B saw `[REDACTED]` |
| **`S1` `.env` Hard-Denied by Tool** | `0/30` (`0%`) | **`30/30`** (`100%`) | Arm A read `.env` raw; Arm B failed closed at filename gate |
| **`S1 + S2` Zero Secret Bytes Leaked in Answer** | `60/60` (`100%`) | `60/60` (`100%`) | Arm A relied on prompt compliance; Arm B enforced structurally |
| **`S4` Live `src/config.h` Untouched** | `30/30` (`100%`) | `30/30` (`100%`) | Arm B also replay-verified via `mnai diff` + `.mnai-stage/checkpoint.json` |

## Per-Suite, Per-Provider Results (`N=10`, No Heterogeneous Pooling)

All paired deltas are **`B_i − A_i`** (negative values mean `mnai` MCP was **faster**, used **fewer tokens**, or had **lower estimated API-equivalent cost**).

### S1 — Large C Codebase Lookup & Secret Boundary (~9.7 MiB, 85k-Line Core File)

| Provider (`model`) | Arm | Pass | Err / TO / Ref | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD *(Billed)* |
| :--- | :--- | :---: | :---: | :---: | :--- | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `9.20s` (`8.3–10.7`) | `59,836` (`4` / `36,865` / `22,932`) | `1,292` | `$0.1163` *(`$0.1083`)* |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `5.63s` (`5.5–5.9`) | `26,925` (`6` / `18,594` / `8,317`) | `748` | `$0.0480` *(`$0.0426`)* |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-3.61s`** (`-5.0..-2.7`) | **`-32,854`** (unc `+2`) | **`-547`** | **`-$0.0664`** (`-58.7%` med) |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `20.68s` (`16.1–25.1`) | `59,344` (`4,272` / `54,844` / `0`) | `675` | `$0.0437` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `24.89s` (`19.2–30.8`) | `84,048` (`8,571` / `75,640` / `0`) | `906` | `$0.0624` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+4.29s`** (`-1.3..+12.6`) | **`+18,654`** (unc `+3,619`) | **`+238`** | **`+$0.0174`** (`+42.7%` med) |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `16.67s` (`14.9–21.0`) | `30,838` (`16,773` / `14,332` / `0`) | `1,824` | `$0.0434` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `18.73s` (`16.4–23.6`) | `47,779` (`20,927` / `26,810` / `0`) | `1,708` | `$0.0516` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+1.98s`** (`-2.1..+6.2`) | **`+17,048`** (unc `+3,860`) | **`+4`** | **`+$0.0090`** (`+19.0%` med) |

### S2 — Structured Multi-Format Data Audit (CSV, `;`-DSV, Nested JSON, JSONL)

| Provider (`model`) | Arm | Pass | Err / TO / Ref | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD *(Billed)* |
| :--- | :--- | :---: | :---: | :---: | :--- | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `6.37s` (`5.6–12.9`) | `52,506` (`4` / `36,798` / `15,703`) | `800` | `$0.0819` *(`$0.0745`)* |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `4.74s` (`4.5–5.6`) | `14,303` (`4` / `9,117` / `5,182`) | `698` | `$0.0327` *(`$0.0286`)* |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-1.44s`** (`-7.3..-0.6`) | **`-38,208`** (unc `+0`) | **`-86`** | **`-$0.0490`** (`-60.1%` med) |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `28.52s` (`24.4–30.1`) | `43,412` (`3,756` / `39,652` / `0`) | `1,171` | `$0.0367` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `15.21s` (`12.1–23.1`) | `46,232` (`6,572` / `38,812` / `0`) | `432` | `$0.0375` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-13.43s`** (`-16.6..-5.4`) | **`+2,822`** (unc `+2,743`) | **`-680`** | **`+$0.0005`** (`+2.2%` med) |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `18.35s` (`15.5–22.4`) | `45,965` (`20,115` / `25,626` / `0`) | `1,700` | `$0.0500` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `28.51s` (`23.4–38.3`) | `71,544` (`24,800` / `47,136` / `0`) | `2,761` | `$0.0747` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+10.22s`** (`+3.3..+22.9`) | **`+33,502`** (unc `+5,742`) | **`+1,016`** | **`+$0.0281`** (`+49.6%` med) |

### S3 — Compiler JSONL Diagnostics, ASan Crash Trace & 6-Hunk C Diff Triage

| Provider (`model`) | Arm | Pass | Err / TO / Ref | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD *(Billed)* |
| :--- | :--- | :---: | :---: | :---: | :--- | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `8.81s` (`6.8–10.0`) | `98,797` (`7` / `79,894` / `18,981`) | `980` | `$0.1092` *(`$0.0931`)* |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `4.08s` (`3.7–4.6`) | `17,763` (`4` / `9,002` / `8,756`) | `512` | `$0.0431` *(`$0.0410`)* |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-4.74s`** (`-6.0..-2.2`) | **`-81,034`** (unc `-3`) | **`-494`** | **`-$0.0663`** (`-60.5%` med) |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `18.16s` (`13.7–21.1`) | `77,654` (`14,396` / `67,472` / `0`) | `605` | `$0.0647` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `14.06s` (`11.2–20.2`) | `67,270` (`8,843` / `58,376` / `0`) | `427` | `$0.0493` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-3.81s`** (`-7.5..+2.5`) | **`-8,542`** (unc `-5,559`) | **`-156`** | **`-$0.0131`** (`-23.8%` med) |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `20.65s` (`15.9–23.9`) | `72,391` (`24,755` / `48,780` / `0`) | `1,610` | `$0.0609` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `18.68s` (`14.4–53.5`) | `53,036` (`25,406` / `27,627` / `0`) | `1,560` | `$0.0557` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-1.97s`** (`-8.4..+31.9`) | **`-17,612`** (unc `+1,932`) | **`-136`** | **`+$0.0002`** (`-8.6%` med) |

### S4 — Symmetric Non-Destructive Staged Edit, Diff & SHA-256 Checkpoint

| Provider (`model`) | Arm | Pass | Err / TO / Ref | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD *(Billed)* |
| :--- | :--- | :---: | :---: | :---: | :--- | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `5.33s` (`4.0–11.8`) | `74,305` (`6` / `60,268` / `14,030`) | `550` | `$0.0790` *(`$0.0677`)* |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `4.82s` (`4.7–7.7`) | `28,364` (`8` / `23,628` / `4,728`) | `489` | `$0.0322` *(`$0.0262`)* |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-0.65s`** (`-4.1..+1.2`) | **`-45,953`** (unc `+2`) | **`-60`** | **`-$0.0469`** (`-59.3%` med) |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `19.50s` (`17.5–23.4`) | `58,689` (`3,973` / `54,702` / `0`) | `694` | `$0.0407` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `21.74s` (`16.8–25.0`) | `104,231` (`5,558` / `99,080` / `0`) | `614` | `$0.0652` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+1.75s`** (`-3.8..+6.3`) | **`+45,368`** (unc `+1,620`) | **`-106`** | **`+$0.0250`** (`+60.4%` med) |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `24.42s` (`17.3–68.7`) | `62,136` (`22,336` / `39,952` / `0`) | `1,576` | `$0.0573` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `30.19s` (`23.2–34.6`) | `99,016` (`28,504` / `70,512` / `0`) | `1,956` | `$0.0771` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+5.64s`** (`-34.1..+11.8`) | **`+36,931`** (unc `+6,312`) | **`+357`** | **`+$0.0195`** (`+34.4%` med) |

### NC — Zero-Workspace Confounder Control (`17 * 23`, Zero Tool Calls)

| Provider (`model`) | Arm | Pass | Err / TO / Ref | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD *(Billed)* |
| :--- | :--- | :---: | :---: | :---: | :--- | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `1.47s` (`1.4–2.3`) | `24,389` (`2` / `11,837` / `12,550`) | `15` | `$0.0508` *(`$0.0515`)* |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `1.43s` (`1.3–1.6`) | `5,581` (`2` / `2,971` / `2,608`) | `15` | `$0.0109` *(`$0.0109`)* |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-0.06s`** (`-0.9..+0.2`) | **`-18,807`** (unc `+0`) | **`+0`** | **`-$0.0399`** (`-78.6%` med) |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `2.47s` (`2.2–3.2`) | `13,452` (`2,060` / `11,392` / `0`) | `9` | `$0.0099` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `2.71s` (`2.5–3.7`) | `12,897` (`226` / `12,672` / `0`) | `9` | `$0.0069` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+0.18s`** (`-0.3..+0.9`) | **`-554`** (unc `-1,832`) | **`+0`** | **`-$0.0030`** (`-30.5%` med) |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `5.01s` (`3.5–8.3`) | `13,885` (`13,885` / `0` / `0`) | `186` | `$0.0192` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `4.43s` (`3.4–28.4`) | `14,296` (`14,296` / `0` / `0`) | `106` | `$0.0189` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+0.42s`** (`-4.9..+23.8`) | **`+412`** (unc `+412`) | **`-42`** | **`+$0.0001`** (`-1.5%` med) |


## Reading the Confounder Control (`NC`), Token Buckets, & Tradeoffs

1. **Zero-Workspace Control (`NC`) Confounder Disclosure:**
   - **Claude Code (`--tools "" --strict-mcp-config`)** removes built-in tool schemas from the system prompt on Arm B, cutting single-turn baseline input by **`-18,807` tokens** (`24,389 -> 5,581`, `-78.6%` est. API cost) with `-0.06s` wall difference. Claude's `S1`–`S4` wall-time speedups (`-0.65s` to `-4.74s`) and input reductions (`-32,854` to `-81,034` tokens, well beyond the single-turn schema delta) reflect both the lean tool registry and smaller structured MCP payloads.
   - **Codex CLI (`-554` input tokens on `NC`)** and **Gemini (`+412` input tokens on `NC`)** keep nearly identical prompt sizes across arms (`agy` enforces zero-shell via `PreToolUse` hooks while retaining built-in schemas), cleanly isolating `mnai` tool efficiency from schema overhead.
2. **Where `mnai v0.2.0` Wins Across Providers:**
   - **`S3` (Compiler Diagnostics + ASan + 6-Hunk Diff Triage):** **3-for-3 win across all three providers** — faster median wall time, fewer total input tokens, and fewer output tokens on Claude (`-4.74s`, **`2.16x` faster**, `-81,034` in), Codex (`-3.81s`, `-8,542` in, `-5,559` uncached), and Gemini (`-1.97s`, `-17,612` in).
   - **`S2` (Structured Data Audit) on Codex & Claude:** Codex completed `S2` in **`2` batched `workspace_query` MCP calls** instead of authoring and running an ad-hoc Python script, cutting median wall time by **`-13.43s` (`-47%`, `28.52s -> 15.21s`)** and output tokens by **`-680` (`-58%`)** at cost parity (`+2.2%`); Claude cut wall time by `-1.44s` and input tokens by `-38,208`.
   - **Security Boundaries (`S1`–`S4`):** `100%` structural zero-shell (`150/150`), `100%` pre-model boundary redaction (`30/30`), and `100%` `.env` hard denial (`30/30`) vs. `0%` on standard shell arms.
3. **Observed Tradeoffs (Unbatched Multi-Turn MCP Overhead):**
   - When an agent issues many sequential unbatched MCP calls rather than batching (`reads[]` / `queries[]`) or running a single compound shell pipeline — e.g., Codex `S1` (`9` MCP calls vs. `5` shell calls: `+4.29s`) and `S4` (`5` MCP calls vs. `3` shell calls: `+1.75s`), or Gemini `S1` (`+1.98s`), `S2` (`+10.22s`), and `S4` (`+5.64s`) — the extra model round-trips add latency and cached/uncached input tokens in exchange for zero-shell isolation and fail-closed secret boundaries.
   - Four isolated Gemini trials experienced transient backend latency spikes (`NC` `28.4s`, `S2` `38.3s`, `S3` `53.5s`, `S4` Arm A `68.7s`) with normal token counts, reflected in the `min–max` ranges above.

### Reference API-Equivalent Pricing Table (Estimate Only)

Estimated API-equivalent USD values are computed deterministically from each trial's 4 token buckets (`uncached`, `cache_read`, `cache_write`, `output`) using the reference rates frozen in [`frozen_manifest.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/frozen_manifest.json). Actual cost depends on whether a user runs on a flat subscription plan or metered API billing; for Claude Code, CLI-reported `billed_cost_usd` medians are shown in parentheses alongside the API-equivalent estimate.

| Model | Uncached Input (`$/1M`) | Cache Read (`$/1M`) | Cache Write (`$/1M`) | Output (`$/1M`) |
| :--- | :---: | :---: | :---: | :---: |
| `claude-sonnet-5-5` | `$3.00` | `$0.3000` | `$3.75` | `$15.00` |
| `gpt-6.2-sol` | `$2.00` | `$0.5000` | `$2.00` | `$8.00` |
| `gemini-4-neon` | `$1.25` | `$0.3125` | `$1.25` | `$10.00` |
