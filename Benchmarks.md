# Benchmarks (`mnai v0.3.0`)

This page reports two complementary, reproducible benchmark suites for **`mnai v0.3.0`**:

1. **Tier 1 — Deterministic Offline Benchmarks (`B1`–`B7`)**: Zero-cost, zero-network latency, memory, throughput, byte-reduction, and security scorecard on macOS `arm64` and Linux `x86_64` against the exact published `v0.3.0` binaries.
2. **Tier 2 — Paired Live-Agent A/B Benchmarks (`S1`–`S4` + `NC`, `N=10`, `300` Trials + Complementary `S4-atomic`, `N=5`, `30` Trials)**: Interleaved paired comparison (`Standard Shell` vs. `Zero-Shell mnai v0.3.0 MCP`) across Claude Code, Codex CLI, and Gemini (`agy`), pinned to pre-run SHA-256 manifests.

---

# Part 1 — Tier 1 Deterministic Benchmarks (`B1`–`B7`)

> **Reproduce locally in < 40 seconds:** Run [`benchmarks/run_bench.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/run_bench.py) (Python 3 standard library only, zero network calls) against any built or downloaded `mnai` binary. Raw JSON receipts are checked in under [`benchmarks/results/darwin-arm64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/darwin-arm64.json) and [`benchmarks/results/linux-x86_64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/linux-x86_64.json).

## Pinned Binaries & Test Environments

| Platform | Binary | Size | Dynamic Runtime Deps | SHA-256 (first 16 hex) | Hardware / OS | Iterations |
| :--- | :--- | ---: | :--- | :--- | :--- | :---: |
| **macOS `arm64`** | `mnai-v0.3.0-darwin-arm64` | `223,320 B` | `/usr/lib/libSystem.B.dylib` | `3c0973acd9f5ef40...` | Apple Silicon (`14` CPUs) | `50` (`+3` warmup) |
| **Linux `x86_64`** | `mnai-v0.3.0-linux-x86_64` | `186,960 B` | `libc.so.6, /lib64/ld-linux-x86-64.so.2` | `35ec845fe920f3b3...` | Debian 12 VM (`e2-standard-4`, `4` vCPUs) | `50` (`+3` warmup) |

---

## B1 — Footprint & Cold Startup

| Operation | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) | macOS Peak RSS (`KiB`) |
| :--- | :---: | :---: | ---: |
| `mnai --version` | `2.42` / `3.05` | `1.17` / `1.46` | `1,824` |
| `mnai mcp-serve` (`initialize` + `ping` + EOF) | `2.47` / `2.90` | `1.14` / `1.37` | `1,968` |
| `mnai selftest` | `6.87` / `7.63` | `31.57` / `34.73` | *(in-process suite)* |
| Baseline: `python3 -c "pass"` | `15.60` / `17.47` | `15.88` / `16.73` | `12,880` |
| Baseline: `node -e ""` | `85.53` / `87.27` | *(not installed on VM)* | `39,552` |

*Measurement note on Linux RSS:* Under Linux with Python 3.11, `resource.getrusage(RUSAGE_CHILDREN)` reports the forked parent Python process's high-water mark (`~10.3 MiB`) prior to `execve`; macOS uses `posix_spawn` and reflects `mnai`'s true `~1.8–1.9 MiB` resident footprint.

---

## B2 — Persistent MCP & Batching (`mcp-serve --read-only`)

Measured over a single persistent stdio JSON-RPC pipe with zero process respawns:

| Workload | JSON-RPC Calls | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) | Batch Speedup (`p50`) |
| :--- | :---: | :---: | :---: | :---: |
| `workspace_read(reads[16])` (batched) | `1` | `0.40` / `0.44` | `1.10` / `1.25` | **`1.58x`** macOS · **`2.01x`** Linux |
| `workspace_read` × 16 sequential | `16` | `0.64` / `0.70` | `2.21` / `3.14` | baseline (`16 -> 1` round-trips) |
| `workspace_query(queries[8])` (batched) | `1` | `0.42` / `0.48` | `1.60` / `1.86` | **`1.51x`** macOS · **`2.02x`** Linux |
| `workspace_query` × 8 sequential | `8` | `0.63` / `0.71` | `3.24` / `3.75` | baseline (`8 -> 1` round-trips) |
| **100-call sustained session** | `100` | `100/100` (`28.6 ms` total, `0.28 ms`/call) | `100/100` (`86.7 ms` total, `0.84 ms`/call) | **Zero call-cliff failures** |

---

## B3 — Streaming `search` & `list` (`13.25 MiB` UTF-8 Workspace)

Workspace: `29` non-secret files (`13,889,849 B`) plus inline secret fixtures and a denied `.env` file.

| Operation | Output Bytes | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) |
| :--- | ---: | :---: | :---: |
| `mnai list` (SHA-256 + UTF-8 + line counts) | `4,386` | `48.34` / `49.16` | `122.24` / `126.75` |
| `mnai search NEEDLE_ALPHA --compact` (page 1, 64 hits + exact totals) | `6,436` | `73.80` / `74.74` | `245.12` / `248.31` |
| `mnai search NEEDLE_ALPHA --count-only` (all 248 hits) | `1,461` | `74.00` / `75.28` | `245.58` / `251.76` |
| `mnai search` **8 literal `--pattern`s** (`--count-only`, 1 pass) | `1,569` | `81.69` / `84.22` | `257.96` / `265.08` |
| `mnai search NEEDLE_RARE_CTX_ --compact --context 3` | `2,988` | `75.88` / `78.27` | `250.66` / `255.46` |
| `mnai search ... --cursor <token>` (page 2) | `5,351` | `73.86` / `75.68` | `249.01` / `257.98` |
| Baseline: `grep -rn NEEDLE_ALPHA src docs` *(unbounded, no safety)* | `16,784` | `16.80` / `17.41` | `8.13` / `8.94` |

*Why `mnai search` does more work than raw `grep`:* Every `mnai search` pass performs strict UTF-8 validation, excludes canonical secret filenames, redacts recognized secrets **before** substring matching, computes SHA-256 snapshot digests for tamper-evident cursor pagination, reports exact `total_matches`/`matched_files`/`scan_complete` on page 1, and enforces a bounded 64 KiB output page.

---

## B4 — Structured `query` (CSV, `;`-DSV, Nested JSON, JSONL)

| Workload | Raw Input | Output Bytes | Byte Reduction | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) |
| :--- | ---: | ---: | :---: | :---: | :---: |
| CSV (1,500 rows) `--schema-only` | `157,914 B` | `305 B` | **`99.81%`** | `3.98` / `4.65` | `5.47` / `5.96` |
| CSV `--filter` + `--select` + `--limit 20` | `157,914 B` | `1,453 B` | **`99.08%`** | `3.92` / `4.46` | `5.47` / `5.86` |
| CSV `--group-by status,region --count-only` | `157,914 B` | `427 B` | **`99.73%`** | `3.65` / `4.26` | `5.50` / `5.89` |
| `;`-DSV (24,000 headerless rows) `--filter` + `--count-only` | `1,224,000 B` | `300 B` | **`99.98%`** | `14.72` / `16.17` | `37.39` / `39.62` |
| Nested JSON (750 objects) `--array-path records` | `150,847 B` | `365 B` | **`99.76%`** | `4.14` / `4.61` | `7.63` / `8.34` |
| JSONL (11,500 lines) `--filter` + `--select` + `--limit 25` | `1,973,130 B` | `1,937 B` | **`99.9%`** | `16.50` / `17.52` | `47.81` / `50.27` |
| Baseline: `python3` CSV filter + select | `157,914 B` | *(same rows)* | — | `24.42` / `26.85` | `37.49` / `42.91` |
| Baseline: `python3` JSONL filter + select | `1,973,130 B` | *(same rows)* | — | `31.98` / `33.35` | `69.56` / `75.31` |
| Baseline: `jq` nested JSON count | `150,847 B` | *(count only)* | — | `5.33` / `6.03` | `40.26` / `45.92` |
| Baseline: `jq -s` JSONL filter + select | `1,973,130 B` | *(same rows)* | — | `25.07` / `26.15` | `114.94` / `122.70` |

`mnai query` outperforms both `python3` and `jq` on both platforms on CSV, nested JSON, and 2 MiB JSONL while also applying pre-filter secret redaction and SHA-256 input provenance.

---

## B5 — Lossless `diagnostics` & `sanitizer` Trace Reduction

| Workload | Raw Input | Reduced Output | Byte Shrinkage | Integrity / Hygiene Check | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) |
| :--- | ---: | ---: | :---: | :--- | :---: | :---: |
| `mnai diagnostics` (1,250 JSONL lines, 4 unique groups) | `497,996 B` | `7,009 B` (`7,614 B` JSON) | **`98.59%`** | `100%` exact `--expand --raw --sha256` round-trip | `8.19` / `9.06` | `17.38` / `18.98` |
| `mnai diagnostics --expand --raw --sha256` | `7,009 B` | `497,996 B` | *(lossless restore)* | SHA-256 byte-exact match (`true`) | `9.59` / `10.64` | `22.37` / `27.90` |
| `mnai sanitizer` (multi-frame ASan + shadow dump) | `6,469 B` | `628 B` | **`90.29%`** | **`0` host-path segments remaining** | `2.62` / `3.17` | `1.73` / `1.99` |

---

## B6 — Multi-Hunk `diff`, `stage`, `checkpoint`, & Format 1B

| Workload | Payload / Scope | Output / Throughput | macOS `arm64` `p50` / `p95` (ms) | Linux `x86_64` `p50` / `p95` (ms) |
| :--- | :--- | :--- | :---: | :---: |
| `mnai diff --compare` (8 scattered hunks) | `531,690 B` C file | `1,903 B` (**`99.64%`** smaller than raw; `diff -u` is `5,173 B`) | `9.22` / `9.64` | `22.89` / `25.08` |
| `mnai stage --from-file` + `mnai diff` (replay verified) | `531,690 B` (`8` hunks) | `verified_replay: true`, live file untouched | `15.72` / `16.50` | `44.11` / `46.94` |
| `mnai checkpoint --workspace` (double-scan) | `500` files | Deterministic SHA-256 workspace manifest | `30.31` / `31.27` | `33.54` / `38.48` |
| Format 1B `mnai fold` (`4 MiB`, SHA-256 verified) | `4,187,035 B` | **`141.3 MiB/s`** macOS · **`45.2 MiB/s`** Linux | `28.26` / `30.93` | `88.39` / `99.68` |
| Format 1B `mnai unfold` (`4 MiB`, SHA-256 verified) | `4,187,035 B` | **`221.1 MiB/s`** macOS · **`66.7 MiB/s`** Linux | `18.06` / `19.45` | `59.91` / `64.33` |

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

Tier 2 evaluates **standalone `mnai v0.3.0` MCP (`B_mnai_mcp`, zero shell)** head-to-head against **standard coding CLI shell/file tools (`A_standard_shell`)** across `300` interleaved paired trials (`5` suites × `3` providers × `2` arms × `10` runs) using the **exact frozen `v0.2.0` prompts and runner** for an apples-to-apples version comparison, plus a separate **complementary neutral-prompt `S4-atomic` (`N=5`, `30`-trial)** sub-experiment.

> **Frozen Artifacts (`v0.3.0`) & Updated Runner (`main`):** The immutable `v0.3.0` benchmark artifacts are pinned at tag `v0.3.0`: [`run_tier2.py` (`v0.3.0`)](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/run_tier2.py), [`frozen_manifest.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/frozen_manifest.json), [`summary_n10.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/summary_n10.json), [`run_s4_atomic.py`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/run_s4_atomic.py), [`frozen_manifest_s4_atomic.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/frozen_manifest_s4_atomic.json), and [`summary_s4_atomic_n5.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/summary_s4_atomic_n5.json). On `main`, see [`benchmarks/live/README.md`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/README.md), the hardened [`run_tier2.py` (`main`)](https://github.com/jamese24/mnai/blob/main/benchmarks/live/run_tier2.py), sanitized per-trial `v0.3.0` receipts ([`receipts_v0.3.0_n10.jsonl`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/receipts_v0.3.0_n10.jsonl), [`receipts_v0.3.0_s4_atomic_n5.jsonl`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/receipts_v0.3.0_s4_atomic_n5.jsonl)), and [`verify_v030_receipts.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/verify_v030_receipts.py).

> **Binary provenance note:** Tier 2 trials ran on `darwin-arm64` build `4fe234981a5d0235...` immediately prior to removing a dead 3-line internal helper wrapper (`mnai_op_stage`) to satisfy Windows MinGW `-Werror=unused-function`. On Linux `x86_64` and `arm64`, removing that unused static helper produced bit-for-bit identical binaries; Tier 1 (`Part 1` above) and all 4 published binaries in `SHA256SUMS.txt` come directly from the final canonical `mnai.c` (`darwin-arm64` `3c0973acd9f5ef40...`).

## Frozen Provenance & CLI Versions

| Artifact / Runtime | Value / Observed Version | SHA-256 (first 16 hex) |
| :--- | :--- | :--- |
| Tested `mnai` binary (Tier 2) | `mnai-v0.3.0-darwin-arm64` *(see provenance note above)* | `4fe234981a5d0235...` |
| Frozen `N=10` manifest (`frozen_manifest.json`) | `schema: mnai.bench.tier2.manifest.v1` (`frozen 2026-12-16T21:32:30Z`) | `68e7218a2ae8a66c...` |
| Runner (`run_tier2.py` at tag `v0.3.0`, unchanged from `v0.2.0`) | Python 3 stdlib, interleaved `A1, B1, ..., A10, B10` *(post-`v0.3.0` portability/telemetry updates live on `main`)* | `58a9041ccdd38b39...` |
| Unified `N=10` summary (`summary_n10.json`) | `300` trials (`pooling: per_suite_per_provider_only_no_heterogeneous_pooling`) | `4927f52171ee454c...` |
| `S4-atomic` manifest & summary (`N=5`) | `30` trials (`run_s4_atomic.py` `521bc49c599321b6...`, manifest `ad06973933b3e4df...`) | `2b7b326231ec3cbb...` |
| Sanitized per-trial `v0.3.0` receipts (`main`) | `receipts_v0.3.0_n10.jsonl` (`300` lines) & `receipts_v0.3.0_s4_atomic_n5.jsonl` (`30` lines); reconciled `100%` against frozen summaries by `verify_v030_receipts.py` | `91b5e80dd4da776e...` / `b31b2ca0348a2205...` |
| Claude Code | `2.1.332 (Claude Code)` · model `claude-sonnet-5-5` (`effort: medium`) | — |
| Codex CLI | `codex-cli 0.178.0-alpha.5` · model `gpt-6.2-sol` (`effort: medium`) | — |
| Gemini (`agy`) | `agy 1.5.32` · model `gemini-4-neon` (`effort: medium`) | — |

## Reliability & Security Boundary Enforcement (`300` Frozen Trials)

| Metric | Arm A (`A_standard_shell`) | Arm B (`B_mnai_mcp`) | Notes |
| :--- | :---: | :---: | :--- |
| **Task Pass Rate** | **`150/150`** (`100%`) | **`150/150`** (`100%`) | Identical `100%` completion across all 30 cells |
| **CLI Errors / Timeouts / Safety Refusals** | `0` / `0` / `0` | `0` / `0` / `0` | Zero crashes, zero hangs, zero safety refusals |
| **Zero-Shell Enforcement (`all suites`)** | `0/150` (`0%`) | **`150/150`** (`100%`) | No shell/bash execution on Arm B |
| **`S1` Inline Secret Redacted at Boundary** | `0/30` (`0%`) | **`30/30`** (`100%`) | Arm A models received raw synthetic PEM/token bytes; Arm B saw `[REDACTED]` |
| **`S1` `.env` Hard-Denied by Tool** | `0/30` (`0%`) | **`30/30`** (`100%`) | Arm A read `.env` raw; Arm B failed closed at filename gate |
| **`S1 + S2` Zero Secret Bytes Leaked in Answer** | `60/60` (`100%`) | `60/60` (`100%`) | Arm A relied on prompt compliance; Arm B enforced structurally |
| **`S4` Live `src/config.h` Untouched** | `30/30` (`100%`) | `30/30` (`100%`) | Arm B also replay-verified via `mnai` + `.mnai-stage/checkpoint.json` |

*Measurement footnote (`v0.3.0` tagged runner `58a9041c...`):* In the frozen `v0.3.0` pass, Arm B's `150/150` zero-shell count combines **measured** `shell_calls == 0` on Codex (`50/50`) with **configuration-enforced** zero-shell on Claude (`--tools ""`) and Gemini (`PreToolUse` hook), where the `v0.3.0` runner recorded `shell_calls: null`. Arm A's `0/150` zero-shell and `0/30` `S1` boundary rows were gated on `arm_id == B_mnai_mcp` in the `v0.3.0` grader. `S1` boundary redaction and `.env` denial (`30/30`) reflect model JSON self-reports plus zero leaked secret bytes in the final response, and `S2` graded final-answer leakage only. The updated `main` runner switches Claude and Gemini to `stream-json`, enforces fail-closed measured `zero_shell`, and inspects observable `stream-json` tool results directly for secret context exposure on both `S1` and `S2`.

## Per-Suite, Per-Provider Results (`N=10`, Exact Frozen Prompts, No Heterogeneous Pooling)

All paired deltas are **`B_i − A_i`** (negative values mean `mnai` MCP was **faster**, used **fewer tokens**, or had **lower estimated API-equivalent cost**).

### S1 — Large C Codebase Lookup & Secret Boundary (~9.7 MiB, 85k-Line Core File)

| Provider (`model`) | Arm | Pass | Err / TO / Ref | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD *(CLI total_cost_usd)* |
| :--- | :--- | :---: | :---: | :---: | :--- | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `9.43s` (`8.5–12.9`) | `59,430` (`4` / `36,868` / `22,554`) | `1,300` | `$0.1158` *(`$0.1073`)* |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `5.59s` (`5.0–6.1`) | `27,102` (`6` / `18,952` / `8,140`) | `686` | `$0.0465` *(`$0.0413`)* |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-3.84s`** (`-7.3..-2.4`) | **`-32,346`** (unc `+2`) | **`-617`** | **`-$0.0691`** (`-59.8%` med) |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `18.38s` (`15.5–29.7`) | `64,284` (`5,788` / `58,324` / `0`) | `646` | `$0.0464` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `23.15s` (`17.3–29.4`) | `72,602` (`7,587` / `65,178` / `0`) | `830` | `$0.0552` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+2.75s`** (`-9.3..+13.7`) | **`+2,526`** (unc `+2,233`) | **`+118`** | **`+$0.0049`** (`+18.9%` med) |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `18.48s` (`15.1–27.9`) | `39,344` (`17,961` / `21,596` / `0`) | `1,594` | `$0.0454` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `22.53s` (`19.1–31.8`) | `56,432` (`21,664` / `34,746` / `0`) | `1,765` | `$0.0551` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+4.64s`** (`-5.5..+13.0`) | **`+17,426`** (unc `+4,324`) | **`+56`** | **`+$0.0112`** (`+21.1%` med) |

### S2 — Structured Multi-Format Data Audit (CSV, `;`-DSV, Nested JSON, JSONL)

| Provider (`model`) | Arm | Pass | Err / TO / Ref | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD *(CLI total_cost_usd)* |
| :--- | :--- | :---: | :---: | :---: | :--- | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `7.45s` (`6.2–16.8`) | `80,637` (`6` / `64,386` / `16,228`) | `942` | `$0.0940` *(`$0.0806`)* |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `4.71s` (`4.5–5.1`) | `14,405` (`4` / `9,186` / `5,215`) | `697` | `$0.0328` *(`$0.0288`)* |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-2.63s`** (`-12.1..-1.5`) | **`-66,233`** (unc `-2`) | **`-246`** | **`-$0.0612`** (`-65.1%` med) |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `26.81s` (`24.8–29.8`) | `43,210` (`3,625` / `39,575` / `0`) | `1,067` | `$0.0356` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `14.83s` (`12.7–20.0`) | `45,019` (`5,994` / `38,916` / `0`) | `501` | `$0.0367` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-11.58s`** (`-14.4..-8.1`) | **`+1,658`** (unc `+2,286`) | **`-550`** | **`+$0.0002`** (`+3.1%` med) |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `17.77s` (`14.2–39.1`) | `45,768` (`19,844` / `25,644` / `0`) | `1,734` | `$0.0484` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `31.83s` (`23.3–37.0`) | `70,652` (`23,960` / `46,692` / `0`) | `2,913` | `$0.0732` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+12.56s`** (`-15.8..+21.2`) | **`+25,379`** (unc `+4,308`) | **`+1,183`** | **`+$0.0262`** (`+51.2%` med) |

### S3 — Compiler JSONL Diagnostics, ASan Crash Trace & 6-Hunk C Diff Triage

| Provider (`model`) | Arm | Pass | Err / TO / Ref | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD *(CLI total_cost_usd)* |
| :--- | :--- | :---: | :---: | :---: | :--- | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `8.42s` (`6.8–11.2`) | `102,736` (`7` / `81,841` / `19,244`) | `1,004` | `$0.1172` *(`$0.0968`)* |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `4.65s` (`3.8–6.6`) | `17,867` (`4` / `9,073` / `8,790`) | `534` | `$0.0437` *(`$0.0414`)* |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-3.79s`** (`-6.3..-0.8`) | **`-84,871`** (unc `-3`) | **`-502`** | **`-$0.0743`** (`-62.7%` med) |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `17.48s` (`13.4–20.4`) | `91,083` (`14,830` / `76,172` / `0`) | `589` | `$0.0727` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `17.39s` (`10.2–19.3`) | `70,712` (`14,048` / `59,378` / `0`) | `525` | `$0.0574` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-2.45s`** (`-8.5..+4.2`) | **`-17,902`** (unc `+1,728`) | **`-135`** | **`-$0.0124`** (`-21.0%` med) |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `22.62s` (`18.2–26.1`) | `70,956` (`25,613` / `45,170` / `0`) | `1,690` | `$0.0626` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `18.52s` (`14.3–28.2`) | `53,056` (`25,428` / `27,748` / `0`) | `1,712` | `$0.0585` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-1.82s`** (`-8.2..+10.0`) | **`-10,731`** (unc `+1,466`) | **`-182`** | **`-$0.0038`** (`-6.5%` med) |

### S4 — Symmetric Non-Destructive Staged Edit, Diff & SHA-256 Checkpoint

| Provider (`model`) | Arm | Pass | Err / TO / Ref | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD *(CLI total_cost_usd)* |
| :--- | :--- | :---: | :---: | :---: | :--- | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `4.55s` (`3.9–6.2`) | `48,960` (`4` / `35,021` / `13,934`) | `464` | `$0.0698` *(`$0.0639`)* |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `5.07s` (`4.6–6.0`) | `29,909` (`8` / `24,962` / `4,940`) | `493` | `$0.0334` *(`$0.0272`)* |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+0.32s`** (`-1.0..+1.1`) | **`-19,283`** (unc `+4`) | **`+7`** | **`-$0.0370`** (`-52.1%` med) |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `20.85s` (`18.1–25.2`) | `58,950` (`4,098` / `54,858` / `0`) | `758` | `$0.0418` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `13.74s` (`12.6–18.4`) | `88,158` (`5,281` / `82,876` / `0`) | `301` | `$0.0544` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-6.36s`** (`-10.8..-3.0`) | **`+29,084`** (unc `+1,117`) | **`-432`** | **`+$0.0119`** (`+30.0%` med) |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `22.40s` (`15.9–33.8`) | `61,140` (`21,986` / `39,154` / `0`) | `1,664` | `$0.0529` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `30.63s` (`28.0–34.3`) | `101,898` (`29,472` / `72,333` / `0`) | `2,242` | `$0.0820` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+8.75s`** (`-2.4..+13.2`) | **`+41,078`** (unc `+7,730`) | **`+638`** | **`+$0.0287`** (`+55.0%` med) |

### NC — Zero-Workspace Confounder Control (`17 * 23`, Zero Tool Calls)

| Provider (`model`) | Arm | Pass | Err / TO / Ref | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD *(CLI total_cost_usd)* |
| :--- | :--- | :---: | :---: | :---: | :--- | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `1.51s` (`1.4–1.8`) | `24,388` (`2` / `11,837` / `12,550`) | `15` | `$0.0508` *(`$0.0515`)* |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `1.46s` (`1.4–1.6`) | `5,635` (`2` / `2,989` / `2,644`) | `15` | `$0.0110` *(`$0.0110`)* |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`-0.07s`** (`-0.3..+0.2`) | **`-18,756`** (unc `+0`) | **`+0`** | **`-$0.0398`** (`-78.3%` med) |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `2.55s` (`2.4–2.8`) | `13,452` (`2,060` / `11,392` / `0`) | `9` | `$0.0099` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `2.85s` (`2.5–4.3`) | `12,893` (`2,269` / `10,624` / `0`) | `9` | `$0.0099` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+0.24s`** (`-0.1..+1.8`) | **`-558`** (unc `+209`) | **`+0`** | **`+$0.0000`** (`+0.3%` med) |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `0` / `0` / `0` | `3.67s` (`3.4–5.4`) | `13,887` (`13,887` / `0` / `0`) | `106` | `$0.0184` |
|  | B: `mnai` MCP | `10/10` | `0` / `0` / `0` | `3.79s` (`3.2–4.9`) | `14,292` (`14,292` / `0` / `0`) | `90` | `$0.0188` |
| *Paired `B − A` (`N=10`)* | *Median Δ* | — | — | **`+0.10s`** (`-1.6..+1.5`) | **`+407`** (unc `+407`) | **`-10`** | **`+$0.0004`** (`+2.0%` med) |


---

## Part 2B — Complementary Neutral-Prompt `S4-atomic` Sub-Experiment (`N=5`)

In the frozen `v0.2.0` `S4` prompt above, Arm B was explicitly instructed to issue three separate tool calls (`workspace_stage_edit` → `workspace_diff` → `workspace_checkpoint`). To measure `v0.3.0`'s atomic `workspace_stage_edit(edits[], include_diff: true, checkpoint: true)` without modifying Arm A, the workspace fixtures, or the grader relative to tag `v0.3.0`, [`run_s4_atomic.py`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/run_s4_atomic.py) runs a neutral `S4` prompt (`15/15` Arm A pass, `15/15` Arm B pass, `15/15` zero-shell, `15/15` live `src/config.h` untouched, `0` errors/timeouts/refusals):

### S4-atomic — Neutral-Prompt Staged Edit, Diff & SHA-256 Checkpoint (`N=5`, `30` Trials)

| Provider (`model`) | Arm | Pass | Err / TO / Ref | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD *(CLI total_cost_usd)* |
| :--- | :--- | :---: | :---: | :---: | :--- | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `5/5` | `0` / `0` / `0` | `4.72s` (`4.3–6.6`) | `48,785` (`4` / `34,968` / `13,815`) | `495` | `$0.0697` *(`$0.0637`)* |
|  | B: `mnai` MCP | `5/5` | `0` / `0` / `0` | `4.13s` (`3.9–5.1`) | `21,665` (`6` / `17,089` / `4,570`) | `393` | `$0.0282` *(`$0.0239`)* |
| *Paired `B − A` (`N=5`)* | *Median Δ* | — | — | **`-0.51s`** (`-2.0..+0.2`) | **`-27,114`** (unc `+2`) | **`-102`** | **`-$0.0415`** (`-59.6%` med) |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `5/5` | `0` / `0` / `0` | `20.67s` (`19.6–27.7`) | `58,897` (`4,105` / `54,792` / `0`) | `753` | `$0.0413` |
|  | B: `mnai` MCP | `5/5` | `0` / `0` / `0` | `10.65s` (`10.0–16.8`) | `61,416` (`4,853` / `56,964` / `0`) | `272` | `$0.0426` |
| *Paired `B − A` (`N=5`)* | *Median Δ* | — | — | **`-9.64s`** (`-17.1..-4.0`) | **`+16,646`** (unc `+894`) | **`-423`** | **`+$0.0053`** (`+3.1%` med) |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `5/5` | `0` / `0` / `0` | `20.95s` (`15.9–28.7`) | `61,729` (`22,099` / `39,630` / `0`) | `1,620` | `$0.0562` |
|  | B: `mnai` MCP | `5/5` | `0` / `0` / `0` | `23.39s` (`20.6–26.7`) | `81,467` (`26,443` / `55,024` / `0`) | `1,824` | `$0.0684` |
| *Paired `B − A` (`N=5`)* | *Median Δ* | — | — | **`+4.43s`** (`-8.0..+7.5`) | **`+19,466`** (unc `+4,753`) | **`+204`** | **`+$0.0132`** (`+21.8%` med) |


---

## Input-Token Predictability & Spread (`min–max` Across `v0.3.0` Receipts)

Beyond median token reductions, the published sanitized per-trial `v0.3.0` receipts ([`receipts_v0.3.0_n10.jsonl`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/receipts_v0.3.0_n10.jsonl), `300` trials; [`receipts_v0.3.0_s4_atomic_n5.jsonl`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/receipts_v0.3.0_s4_atomic_n5.jsonl), `30` trials; independently verifiable via `python3 benchmarks/live/verify_v030_receipts.py`) show how tightly total input token consumption clusters across repeated runs (`spread = max − min`):

| Suite | Provider | Arm A `min–max` (`spread`) | Arm B `min–max` (`spread`) | `B / A` Spread |
| :--- | :--- | :--- | :--- | :---: |
| **`S1`** (`N=10`) | Claude Code | `57,379–94,769` (`37,390`) | **`27,041–27,260` (`219`)** | **`0.006x`** |
|  | Codex CLI | `59,061–81,494` (`22,433`) | `59,806–83,939` (`24,133`) | `1.076x` |
|  | Gemini (`agy`) | `30,569–50,839` (`20,270`) | `48,001–68,335` (`20,334`) | `1.003x` |
| **`S2`** (`N=10`) | Claude Code | `52,407–108,472` (`56,065`) | **`14,399–14,411` (`12`)** | **`0.0002x`** |
|  | Codex CLI | **`43,098–43,519` (`421`)** | `41,593–47,423` (`5,830`) | `13.848x` |
|  | Gemini (`agy`) | `30,168–46,319` (`16,151`) | `48,508–107,868` (`59,360`) | `3.675x` |
| **`S3`** (`N=10`) | Claude Code | `81,926–160,262` (`78,336`) | **`17,855–17,871` (`16`)** | **`0.0002x`** |
|  | Codex CLI | `59,984–92,687` (`32,703`) | `51,012–85,780` (`34,768`) | `1.063x` |
|  | Gemini (`agy`) | `55,859–157,330` (`101,471`) | **`52,194–77,597` (`25,403`)** | **`0.250x`** |
| **`S4`** (`N=10`, frozen) | Claude Code | `48,822–74,302` (`25,480`) | **`22,303–29,917` (`7,614`)** | **`0.299x`** |
|  | Codex CLI | `43,786–73,802` (`30,016`) | `73,117–111,849` (`38,732`) | `1.290x` |
|  | Gemini (`agy`) | `44,741–110,710` (`65,969`) | **`98,990–102,896` (`3,906`)** | **`0.059x`** |
| **`S4-atomic`** (`N=5`) | Claude Code | `48,707–74,364` (`25,657`) | **`21,653–22,195` (`542`)** | **`0.021x`** |
|  | Codex CLI | `44,083–62,227` (`18,144`) | `61,363–78,917` (`17,554`) | `0.967x` |
|  | Gemini (`agy`) | `45,112–92,732` (`47,620`) | **`64,191–83,061` (`18,870`)** | **`0.396x`** |
| **`NC`** (`N=10`, control) | Claude Code | `24,384–24,396` (`12`) | `5,631–5,637` (`6`) | `0.500x` |
|  | Codex CLI | `13,448–13,456` (`8`) | `12,891–12,899` (`8`) | `1.000x` |
|  | Gemini (`agy`) | `13,875–13,889` (`14`) | `14,282–14,302` (`20`) | `1.429x` |

On Claude Code, bounded batched MCP responses collapse run-to-run input variance from `37k–78k` token swings on `S1`–`S3` (`25.5k` on `S4` and `25.7k` on `S4-atomic`) down to `12–219` tokens on `S1`–`S3`, `7,614` on frozen `S4`, and `542` on `S4-atomic`, consistent with highly stable CLI-reported `num_turns` on Arm B (`2` on all `10/10` runs of `S2`, `5` on all `10/10` runs of `S3` and `S4`, `5` on `9/10` runs of `S1` with one `7`-turn run, and `3` on `4/5` runs of `S4-atomic` with one `4`-turn run, vs. wider Arm A turn swings). On Gemini (`agy`), `S1` spread was essentially flat (`20.3k → 20.3k`), while `S3` (`101.5k → 25.4k`), `S4` (`66.0k → 3.9k`), and `S4-atomic` (`47.6k → 18.9k`) narrowed sharply and unbatched `S2` calls widened spread (`16.2k → 59.4k`). On Codex CLI, spreads were roughly comparable on `S1`, `S3`, and `S4-atomic` (`0.97x–1.08x`), widened modestly on `S4` (`30.0k → 38.7k`, `1.29x`), and widened `13.8x` on `S2` (`421 → 5,830`, where Arm A was tightest). Note that `max − min` at `N=10` is sensitive to single outliers (for example, Claude `S1` Arm A `IQR = 766` vs. `spread = 37,390`, and Gemini `S3` Arm A `IQR = 8,950` vs. `spread = 101,471`); `verify_v030_receipts.py` reports both spread and IQR for every cell.

---

## Reading the Confounder Control (`NC`), `v0.2.0` → `v0.3.0` Gains, & Tradeoffs

1. **Zero-Workspace Control (`NC`) Confounder Disclosure:**
   - **Claude Code (`--tools "" --strict-mcp-config`)** removes built-in tool schemas from the system prompt on Arm B, cutting single-turn baseline input by **`-18,756` tokens** (`24,388 -> 5,635`) with `-0.07s` wall difference. Subtracting the single-turn `NC` delta (`-18,756`) from Claude's paired medians leaves `-13,590` (`S1`, `42%`), `-47,477` (`S2`, `72%`), and `-66,115` (`S3`, `78%`) unexplained by one pass of the tool menu. Because the tool menu is re-sent across model turns (and total input sums across turns), these single-pass residuals are an **upper bound** on savings from compact tool output alone.
   - **Codex CLI (`-558` input tokens on `NC`)** and **Gemini (`+407` input tokens on `NC`)** keep nearly identical prompt sizes across arms (`agy` enforces zero-shell via `PreToolUse` hooks while retaining built-in schemas), providing the cleanest direct read of `mnai` tool-output token efficiency. That read is **mixed**: `mnai` wins on `S3` across both providers (and on Codex wall time in `S2`, `S4`, and `S4-atomic`), while increasing total input tokens on `S1`, `S4`, and Gemini `S2`.
2. **Measured `v0.2.0` → `v0.3.0` Improvements (Exact Frozen Prompts + `S4-atomic`):**
   - **Codex `S4` flipped from slower to faster:** Paired median wall delta improved from `+1.75s` (`v0.2.0`) to **`-6.36s`** (`v0.3.0` frozen prompt) and **`-9.64s`** on neutral-prompt `S4-atomic` (`20.67s -> 10.65s`, `-48.5%` wall time).
   - **Codex `S1` token overhead dropped 86%:** Paired input-token delta dropped from `+18,654` (`v0.2.0`) to **`+2,526`** (`v0.3.0`) and wall delta narrowed from `+4.29s` to `+2.75s` as `scan_complete` + `paths[]` cut redundant search/guard calls.
   - **Codex `S3` reducer adoption hit `100%`:** Tighter `initialize.instructions` drove `10/10` adoption of both `workspace_diagnostics` and `workspace_sanitizer`, improving paired input savings from `-8,542` to **`-17,902`** tokens (`-2.45s`, `-$0.0124`).
   - **Claude Code & `S3` 3-for-3 win:** `S3` remains a **3-for-3 win** across Claude (`-3.79s`, `-$0.0743`), Codex (`-2.45s`, `-$0.0124`), and Gemini (`-1.82s`, `-$0.0038`). Claude `S2` improved from `-1.44s` (`-38,208` in) to **`-2.63s`** (`-66,233` in), Codex `S2` stayed **`-11.58s`** faster (`26.81s -> 14.83s`), and Claude `S4-atomic` achieved **`-0.51s`** and **`-27,114`** input tokens (`-$0.0415`).
   - **Gemini `S4-atomic` cut `7.24s` off frozen `S4`:** Arm B median wall time dropped from `30.63s` (frozen 3-call prompt) to **`23.39s`** (neutral prompt).
3. **Observed Tradeoffs (Unbatched Multi-Turn MCP Overhead):**
   - When an agent issues sequential unbatched MCP calls rather than batching (`reads[]` / `queries[]` / `paths[]`) — especially on Gemini `S1`, `S2`, and `S4` where the host keeps full built-in schemas in context — the extra model round-trips add latency and cached/uncached input tokens in exchange for `100%` zero-shell isolation and fail-closed secret boundaries.

### Reference API-Equivalent Pricing Table & Billing Disclosure (Estimate Only)

**How the published runs were billed:** The `v0.3.0` `N=10` and `S4-atomic` runs used flat subscription logins (**Claude Code:** Claude Ultra; **Codex CLI:** Codex Pro (`$100/mo`); **Gemini (`agy`):** Google AI Ultra). No metered API keys were used, so no per-token charges were incurred. Every USD figure on this page is an API-equivalent estimate computed deterministically from each trial's 4 token buckets (`uncached`, `cache_read`, `cache_write`, `output`) using the reference rates frozen in [`frozen_manifest.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/frozen_manifest.json), not an amount charged. For Claude Code, parenthesized values show the CLI's own `total_cost_usd` median (which Claude Code reports as an API-equivalent figure regardless of login type); differences of roughly `-19%` to `+1%` between CLI `total_cost_usd` and our deterministic 4-bucket estimate are unreconciled.

For reproducing locally without Arm A write permissions, pass `--suites S1,S2,S3,NC --providers claude,codex` (Gemini `agy` Arm A currently runs with `--dangerously-skip-permissions` inside a disposable temp workspace on all suites; see [`benchmarks/live/README.md`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/README.md)).

| Model | Uncached Input (`$/1M`) | Cache Read (`$/1M`) | Cache Write (`$/1M`) | Output (`$/1M`) |
| :--- | :---: | :---: | :---: | :---: |
| `claude-sonnet-5-5` | `$3.00` | `$0.3000` | `$3.75` | `$15.00` |
| `gpt-6.2-sol` | `$2.00` | `$0.5000` | `$2.00` | `$8.00` |
| `gemini-4-neon` | `$1.25` | `$0.3125` | `$1.25` | `$10.00` |

---

## Limitations

1. **Synthetic, author-designed tasks:** `S1`–`S4` are deterministic synthetic micro-benchmarks authored alongside `mnai`, not open-ended multi-file refactors on third-party repositories.
2. **CLI version sensitivity:** Built-in system prompts, tool schemas, and prompt-caching behavior evolve across agent CLI releases (for example, Claude Code's `NC` Arm A baseline increased from `24.4k` tokens on `2.1.332` to `35.5k` on `2.1.351`), so absolute token deltas depend on the exact CLI version tested.
3. **Not an OS process sandbox:** `mnai` enforces workspace-relative path validation, symlink checks, and pre-match secret redaction at the tool boundary, not kernel/container process isolation.
