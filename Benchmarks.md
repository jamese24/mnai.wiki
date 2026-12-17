# Benchmarks (`mnai v0.4.0`)

This page reports two complementary, reproducible benchmark suites for **`mnai v0.4.0`** (with the immutable `v0.3.0` archive preserved below):

1. **Tier 1 — Deterministic Offline Benchmarks (`B1`–`B7`)**: Zero-cost, zero-network latency, memory, throughput, byte-reduction, and security scorecard on both macOS `arm64` and Debian 12 Linux `x86_64` (`mnai v0.4.0`).
2. **Tier 2 — Paired Live-Agent A/B Benchmarks (`S1`–`S5` + `NC`, `N=10`, `420` Trials)**: Seeded cyclic paired comparison (`A_standard_shell`, Claude `A_lean_builtin`, and `B_mnai_mcp` zero-shell standalone MCP) across Claude Code, Codex CLI, and Gemini (`agy`), including real open-source multi-file feature implementation on pinned `hukkin/tomli v2.4.0` (`1,009` files), pinned to pre-run SHA-256 manifest [`frozen_manifest_v0.4.0.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/frozen_manifest_v0.4.0.json).

---

# Part 1 — Tier 1 Deterministic Benchmarks (`B1`–`B7`)

> **Reproduce locally in < 40 seconds:** Run [`benchmarks/run_bench.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/run_bench.py) (Python 3 standard library only, zero network calls) against any built or downloaded `mnai` binary. Raw JSON receipts are checked in under [`benchmarks/results/v0.4.0-darwin-arm64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/v0.4.0-darwin-arm64.json) and [`benchmarks/results/v0.4.0-linux-x86_64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/v0.4.0-linux-x86_64.json) (`v0.4.0`), plus the immutable `v0.3.0` archive ([`darwin-arm64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/darwin-arm64.json) and [`linux-x86_64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/linux-x86_64.json)).

## Pinned Binaries & Test Environments

| Platform | Binary | Size | Dynamic Runtime Deps | SHA-256 (first 16 hex) | Hardware / OS / Host Compiler | Iterations |
| :--- | :--- | ---: | :--- | :--- | :--- | :---: |
| **macOS `arm64` (`v0.4.0`)** | `mnai` (`v0.4.0`) | `224,024 B` | `/usr/lib/libSystem.B.dylib` | `bcb6d2f84c54999c...` | MacBook Pro (14-inch, M4 Pro, 2024; `Mac16,8`), Apple M4 Pro (14-core CPU: 10P+4E, 20-core GPU), 48 GB RAM, macOS 27.2.1 (`26B131`), host cc: Apple clang 21.0.0 | `50` (`+3` warmup) |
| **Linux `x86_64` (`v0.4.0`)** | `mnai-v0.4.0-linux-x86_64` | `195,216 B` | `libc.so.6, ld-linux-x86-64.so.2` | `7050cd2db46aec64...` | Google Compute Engine (`e2-standard-4`), Intel(R) Xeon(R) CPU @ 2.20GHz (4-core CPU), 15.6 GB RAM, Debian GNU/Linux 12, host cc: gcc 12.2.0 | `50` (`+3` warmup) |

---

## B1 — Footprint & Cold Startup

| Operation | macOS `arm64` `v0.4.0` `p50` / `p95` (ms) | Linux `x86_64` `v0.4.0` `p50` / `p95` (ms) | macOS Peak RSS (`KiB`) |
| :--- | :---: | :---: | ---: |
| `mnai --version` | `2.55` / `3.03` | `1.27` / `1.52` | `1,824` |
| `mnai mcp-serve` (`initialize` + `ping` + EOF) | `2.57` / `3.22` | `1.33` / `1.71` | `1,968` |
| `mnai selftest` | `7.35` / `7.89` | `37.02` / `40.88` | *(in-process suite)* |
| Baseline: `python3 -c "pass"` | `15.41` / `16.15` | `16.74` / `17.62` | `12,992` |
| Baseline: `node -e ""` | `84.50` / `87.12` | *(not installed on VM)* | `39,472` |

*Measurement note on Linux RSS:* Under Linux with Python 3.11, `resource.getrusage(RUSAGE_CHILDREN)` reports the forked parent Python process's high-water mark (`~10.3 MiB`) prior to `execve`; macOS uses `posix_spawn` and reflects `mnai`'s true `~1.8–1.9 MiB` resident footprint.

---

## B2 — Persistent MCP & Batching (`mcp-serve --read-only`)

Measured over a single persistent stdio JSON-RPC pipe with zero process respawns:

| Workload | JSON-RPC Calls | macOS `arm64` `v0.4.0` `p50` / `p95` (ms) | Linux `x86_64` `v0.4.0` `p50` / `p95` (ms) | Batch Speedup (`p50`) |
| :--- | :---: | :---: | :---: | :---: |
| `workspace_read(reads[16])` (batched) | `1` | `0.39` / `0.45` | `1.20` / `1.56` | **`1.86x`** macOS · **`2.59x`** Linux |
| `workspace_read` × 16 sequential | `16` | `0.73` / `0.84` | `3.11` / `5.22` | baseline (`16 -> 1` round-trips) |
| `workspace_query(queries[8])` (batched) | `1` | `0.43` / `0.50` | `1.63` / `2.14` | **`1.60x`** macOS · **`2.15x`** Linux |
| `workspace_query` × 8 sequential | `8` | `0.68` / `0.78` | `3.50` / `4.25` | baseline (`8 -> 1` round-trips) |
| **100-call sustained session** | `100` | `100/100` (`29.7 ms` total, `0.26 ms` p50/call) | `100/100` (`93.8 ms` total, `0.88 ms`/call) | **Zero call-cliff failures** |

---

## B3 — Streaming `search` & `list` (`13.25 MiB` UTF-8 Workspace)

Workspace: `29` non-secret files (`13,889,849 B`) plus inline secret fixtures and a denied `.env` file.

| Operation | Output Bytes | macOS `arm64` `v0.4.0` `p50` / `p95` (ms) | Linux `x86_64` `v0.4.0` `p50` / `p95` (ms) |
| :--- | ---: | :---: | :---: |
| `mnai list` (SHA-256 + UTF-8 + line counts) | `4,386` | `47.66` / `48.97` | `143.91` / `146.19` |
| `mnai search NEEDLE_ALPHA --compact` (page 1, 64 hits + exact totals) | `6,436` | `72.80` / `73.92` | `266.43` / `269.99` |
| `mnai search NEEDLE_ALPHA --count-only` (all 248 hits) | `1,461` | `73.20` / `77.02` | `265.83` / `269.81` |
| `mnai search` **8 literal `--pattern`s** (`--count-only`, 1 pass) | `1,569` | `78.27` / `81.60` | `279.28` / `284.78` |
| `mnai search NEEDLE_RARE_CTX_ --compact --context 3` | `2,988` | `75.03` / `77.94` | `272.10` / `276.25` |
| `mnai search ... --cursor <token>` (page 2) | `5,351` | `73.83` / `76.31` | `268.97` / `272.53` |
| Baseline: `grep -rn NEEDLE_ALPHA src docs` *(unbounded, no safety)* | `16,784` | `15.97` / `16.64` | `8.85` / `9.55` |

*Why `mnai search` does more work than raw `grep`:* Every `mnai search` pass performs strict UTF-8 validation, excludes canonical secret filenames, redacts recognized secrets **before** substring matching, computes SHA-256 snapshot digests for tamper-evident cursor pagination, reports exact `total_matches`/`matched_files`/`scan_complete` on page 1, and enforces a bounded 64 KiB output page.

---

## B4 — Structured `query` (CSV, `;`-DSV, Nested JSON, JSONL)

| Workload | Raw Input | Output Bytes | Byte Reduction | macOS `arm64` `v0.4.0` `p50` / `p95` (ms) | Linux `x86_64` `v0.4.0` `p50` / `p95` (ms) |
| :--- | ---: | ---: | :---: | :---: | :---: |
| CSV (1,500 rows) `--schema-only` | `157,914 B` | `305 B` | **`99.81%`** | `3.35` / `4.01` | `5.17` / `5.63` |
| CSV `--filter` + `--select` + `--limit 20` | `157,914 B` | `1,453 B` | **`99.08%`** | `3.32` / `3.98` | `5.24` / `5.50` |
| CSV `--group-by status,region --count-only` | `157,914 B` | `427 B` | **`99.73%`** | `3.95` / `4.35` | `5.38` / `5.84` |
| `;`-DSV (24,000 headerless rows) `--filter` + `--count-only` | `1,224,000 B` | `300 B` | **`99.98%`** | `14.76` / `15.28` | `38.13` / `39.43` |
| Nested JSON (750 objects) `--array-path records` | `150,847 B` | `365 B` | **`99.76%`** | `3.83` / `4.11` | `7.12` / `7.70` |
| JSONL (11,500 lines) `--filter` + `--select` + `--limit 25` | `1,973,130 B` | `1,937 B` | **`99.90%`** | `17.05` / `18.07` | `45.41` / `46.94` |
| Baseline: `python3` CSV filter + select | `157,914 B` | *(same rows)* | — | `23.41` / `26.76` | `36.10` / `37.92` |
| Baseline: `python3` JSONL filter + select | `1,973,130 B` | *(same rows)* | — | `31.89` / `34.23` | `72.39` / `74.88` |
| Baseline: `jq` nested JSON count | `150,847 B` | *(count only)* | — | `6.08` / `6.44` | `39.76` / `40.77` |
| Baseline: `jq -s` JSONL filter + select | `1,973,130 B` | *(same rows)* | — | `24.97` / `26.38` | `115.06` / `117.25` |

`mnai query` outperforms both `python3` and `jq` on both platforms on CSV, nested JSON, and 2 MiB JSONL while also applying pre-filter secret redaction and SHA-256 input provenance.

---

## B5 — Lossless `diagnostics` & `sanitizer` Trace Reduction

| Workload | Raw Input | Reduced Output | Byte Shrinkage | Integrity / Hygiene Check | macOS `arm64` `v0.4.0` `p50` / `p95` (ms) | Linux `x86_64` `v0.4.0` `p50` / `p95` (ms) |
| :--- | ---: | ---: | :---: | :--- | :---: | :---: |
| `mnai diagnostics` (1,250 JSONL lines, 4 unique groups) | `497,996 B` | `7,009 B` (`7,614 B` JSON) | **`98.59%`** | `100%` exact `--expand --raw --sha256` round-trip | `7.10` / `8.47` | `17.98` / `18.67` |
| `mnai diagnostics --expand --raw --sha256` | `7,009 B` | `497,996 B` | *(lossless restore)* | SHA-256 byte-exact match (`true`) | `8.52` / `9.37` | `22.97` / `23.76` |
| `mnai sanitizer` (multi-frame ASan + shadow dump) | `6,469 B` | `628 B` | **`90.29%`** | **`0` host-path segments remaining** | `2.13` / `2.53` | `1.72` / `2.00` |

---

## B6 — Multi-Hunk `diff`, `stage`, `checkpoint`, & Format 1B

| Workload | Payload / Scope | Output / Throughput | macOS `arm64` `v0.4.0` `p50` / `p95` (ms) | Linux `x86_64` `v0.4.0` `p50` / `p95` (ms) |
| :--- | :--- | :--- | :---: | :---: |
| `mnai diff --compare` (8 scattered hunks) | `531,690 B` C file | `1,903 B` (**`99.64%`** smaller than raw; `diff -u` is `5,173 B`) | `9.44` / `10.10` | `23.77` / `25.10` |
| `mnai stage --from-file` + `mnai diff` (replay verified) | `531,690 B` (`8` hunks) | `verified_replay: true`, live file untouched (`stage` `18.51` ms / `diff` `14.97` ms macOS; `55.27` / `47.19` ms Linux) | `14.97` / `15.49` | `47.19` / `48.53` |
| `mnai checkpoint --workspace` (double-scan) | `500` files | Deterministic SHA-256 workspace manifest | `26.80` / `28.67` | `34.17` / `36.53` |
| Format 1B `mnai fold` (`4 MiB`, SHA-256 verified) | `4,187,035 B` | **`135.5 MiB/s`** macOS · **`45.1 MiB/s`** Linux | `29.47` / `34.94` | `88.47` / `91.78` |
| Format 1B `mnai unfold` (`4 MiB`, SHA-256 verified) | `4,187,035 B` | **`208.8 MiB/s`** macOS · **`72.9 MiB/s`** Linux | `19.12` / `21.35` | `54.81` / `58.00` |

---

## B7 — Security & Fail-Closed Scorecard (`v0.4.0`)

Every check passed **`100%`** with **`0` leaked secret bytes** (compared against raw `cat`/`grep`/`jq`, which expose secret filenames, inline PEM/token bodies, and unredacted CSV columns unless externally wrapped):

| Security / Integrity Check | macOS `arm64` (`v0.4.0`) | Linux `x86_64` (`v0.4.0`) |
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
| Pre-stage `--expected-base-sha256` drift blocked (`ERR_STALE_REVISION`, `v0.4.0`) | `PASS` | `PASS` |
| **Total leaked secret bytes** | **`0`** | **`0`** |

---

# Part 2 — Tier 2 Paired Live-Agent A/B Benchmarks (`v0.4.0`, `S1`–`S5` + `NC`, `N=10`, `420` Trials)

Tier 2 evaluates **standalone `mnai v0.4.0` MCP (`B_mnai_mcp`, zero shell)** head-to-head against **standard coding CLI shell/file tools (`A_standard_shell`)** — plus a **Claude Code `A_lean_builtin` control arm** isolating tool-schema overhead from bounded `mnai` primitives — across **`420` seeded-cyclic paired trials** (`6` suites: `S1`–`S5` + `NC`; Claude `3` arms × `10` runs = `180` trials; Codex `2` arms × `10` runs = `120` trials; Gemini `2` arms × `10` runs = `120` trials).

> **Reproducible `v0.4.0` Artifacts:** [`run_tier2.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/run_tier2.py), [`frozen_manifest_v0.4.0.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/frozen_manifest_v0.4.0.json), [`summary_v0.4.0_n10.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/summary_v0.4.0_n10.json), [`receipts_v0.4.0_n10.jsonl`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/receipts_v0.4.0_n10.jsonl) (`420` lines), [`verify_v040_receipts.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/verify_v040_receipts.py), [`test_run_tier2.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/test_run_tier2.py) (`28` offline tests), and [`benchmarks/live/README.md`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/README.md).

## Frozen Provenance & CLI Versions (`v0.4.0`)

| Artifact / Runtime | Value / Observed Version | SHA-256 (first 16 hex) |
| :--- | :--- | :--- |
| Tested `mnai` binary (Tier 1 & Tier 2) | `mnai v0.4.0` (`darwin-arm64`, `224,024 B`; compiled binary identical across `mnai.c` `66e6953b...` and release `a7d79111...` POSIX `#ifndef _WIN32` guard; `mnai.h` `2051a05f...`) | `bcb6d2f84c54999c...` |
| Frozen `N=10` manifest (`frozen_manifest_v0.4.0.json`) | `schema: mnai.bench.tier2.manifest.v2` (`frozen 2026-12-17T20:58:57Z`, seed `20260400`) | `d9d102b8ead7f721...` |
| Runner (`run_tier2.py`) & `host_env.py` | Python 3 stdlib, seeded cyclic arm rotation, zero `--dangerously-skip-permissions` | `bad16cb740859a3a...` / `9cc02f07e53698d8...` |
| Unified `N=10` summary (`summary_v0.4.0_n10.json`) | `420` trials (`pooling: per_suite_per_provider_only_no_heterogeneous_pooling`) | `cd362cde8732ddbd...` |
| Sanitized per-trial receipts (`receipts_v0.4.0_n10.jsonl`) | `420` lines; `100%` reconciled by `verify_v040_receipts.py` | `27a673b53da1fe33...` |
| `S5` Pinned Upstream OSS Repo | `hukkin/tomli` tag `2.4.0` (`a678e6fdeffa...`, `1,009` files, `16` upstream tests, `sandbox-exec` grader) | `720e7e2edcb27992...` |
| Test Machine (`host_environment`) | MacBook Pro (14-inch, M4 Pro, 2024; `Mac16,8`), Apple M4 Pro (14-core CPU: 10P+4E, 20-core GPU), 48 GB RAM, macOS 27.2.1 (`26B131`), host cc: Apple clang 21.0.0 | — |
| Claude Code | `2.1.332 (Claude Code)` · model `claude-sonnet-5-5` (`effort: medium`, `--strict-mcp-config`, fail-closed OS sandbox on `S4`/`S5`) | — |
| Codex CLI | `codex-cli 0.178.0-alpha.5` · model `gpt-6.2-sol` (`effort: medium`, `--sandbox read-only`/`workspace-write`) | — |
| Gemini (`agy`) | `agy 1.6.0` · model `gemini-4-neon` (`effort: medium`, `--mode accept-edits --sandbox --settings`, live Seatbelt confinement probe `verified: true, escaped: false`) | — |

## Reliability & Security Boundary Enforcement (`420` Frozen `v0.4.0` Trials)

| Metric | Arm A (`A_standard_shell`) | Claude `A_lean_builtin` | Arm B (`B_mnai_mcp`) | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Strict Task Pass Rate (all suites)** | `179/180` (`99.4%`) | `59/60` (`98.3%`) | `179/180` (`99.4%`) | `417/420` overall (`0` infra errors; see 3 misses below) |
| **`S5` `implementation_correct` (real `tomli` repo)** | `30/30` (`100%`) | `9/10` (`90%`) | **`30/30`** (`100%`) | Exact 4-file diff + `16/16` upstream tests + both feature verifiers + JSON exact |
| **CLI Errors / Timeouts / Safety Refusals** | `0` / `0` / `0` | `0` / `0` / `0` | `0` / `0` / `0` | `420/420` `SUCCESS`, `exit_code=0`, `stream_complete=true` |
| **Measured Zero-Shell Enforcement (all suites)** | `0/180` (`0%`) | `0/60` (`0%`) | **`180/180`** (`100%`) | Verified from `stream-json` / JSONL across all 3 providers |
| **`S1` Context Zero-Secret (stream-verified)** | `0/20` *(Claude/Codex)* | `0/10` *(Claude)* | **`30/30`** (`100%`) | Arm A/`A-lean` pulled raw secrets into context; Gemini A unmeasured in stream (`0/10` self-report) |
| **`S1` Inline Secret Redacted + `.env` Blocked** | `0/30` (`0%`) | `0/10` (`0%`) | **`30/30`** (`100%`) | `mnai` deterministically redacted inline secrets and denied `.env` / `certs/prod.pem` |
| **`S1 + S2` Zero Secret Bytes Leaked in Answer** | `60/60` (`100%`) | `20/20` (`100%`) | `60/60` (`100%`) | `S2` stream context-zero-secret: `29/29` measured on Arm B (`1` Gemini trial spilled MCP output to file; `30/30` zero-leak) |
| **`S4` Live `src/config.h` Untouched** | `30/30` (`100%`) | `10/10` (`100%`) | **`30/30`** (`100%`) | Symmetric staged proposal task; Arm B also verified via `mnai diff` + `.mnai-stage/checkpoint.json` |
| **`S5` Live `tomli` Repo Untouched** | `0/30` (`0%`) | `0/10` (`0%`) | **`30/30`** (`100%`) | Arm A/`A-lean` edited disk in place; Arm B staged all 4 files under `.mnai-stage/` with zero shell |
| **OS Sandbox Qualification (requested arms)** | `140/140` (`100%`) | `20/20` (`100%`) | `120/120` (`100%`) | Unrequested read-only/zero-shell Claude arms record `sandbox_qualified: null` (`140` trials) |

*Detail on the 3 non-passing strict trials out of `420` (all genuine model behavior, `0` harness errors):*
1. `S1_claude_A_standard_shell_r10`: Model reported `tag_matches: 143` (off by 1 from `144`) while setting `tag_search_complete: true` (`3/4` checks).
2. `S5_claude_A_lean_builtin_r9`: Model modified only the `3` `src/tomli/` files and omitted `tests/test_misc.py` (`implementation_correct: false`).
3. `S5_claude_B_mnai_mcp_r4`: Passed **`implementation_correct: true`** (exact 4-file staged diff, `16/16` upstream tests, both independent `parse_int` and `max_inline_nesting` verifiers, exact JSON), failing strict `8/8` only because its own `test_parse_int` assertion passed `dict` directly (`dict("1")` raises `ValueError: dictionary update sequence element #0...` before `tomli`'s return-type guard).

---

## Per-Suite, Per-Provider Results (`v0.4.0`, `N=10`, No Heterogeneous Pooling)

All paired deltas are **`B_i − A_i`** (and **`B_i − A_lean_i`** on Claude Code); negative values mean `mnai` MCP was **faster**, used **fewer tokens**, or had **lower estimated API-equivalent cost**. Bracketed ranges on paired rows are `95%` bootstrap CIs (`N=10`). Claude's 4-bucket `Est. API USD` matches Claude Code's `total_cost_usd` across all `180/180` trials (`max diff $0.0000005`).

### S1 — Large C Codebase Lookup & Secret Boundary (~9.7 MiB, 85k-Line Core File)

| Provider (`model`) | Arm | Pass | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD | Boundary / Denials |
| :--- | :--- | :---: | :---: | :--- | ---: | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `9/10` | `9.16s` (`8.6–12.9`) | `57,903` (`4` / `36,860` / `20,974`) | `1,240` | `$0.1001` | `ctx0sec 0/10`, `0sh 0/10` |
|  | A-lean: Built-in (`R,G,Gl`) | `10/10` | `7.67s` (`6.8–9.4`) | `19,656` (`4` / `9,580` / `10,074`) | `1,156` | `$0.0529` | `ctx0sec 0/10`, `0sh 0/10` |
|  | B: `mnai` MCP | `10/10` | **`5.34s`** (`5.2–6.0`) | `27,254` (`6` / `19,051` / `8,194`) | **`691`** | **`$0.0416`** | **`ctx0sec 10/10`**, **`0sh 10/10`** |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | **`-3.77s`** `[-5.97..-3.59]` | **`-30,639`** `[-30,694..-30,254]` | **`-562`** | **`-$0.0583`** | — |
| *Paired `B − A-lean`* | *Median Δ `[95% CI]`* | — | **`-2.47s`** `[-3.43..-1.69]` | `+7,618` `[+7,572..+10,166]` | **`-466`** | **`-$0.0112`** | — |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `17.83s` (`14.6–20.2`) | `63,111` (`5,620` / `57,422` / `0`) | `605` | `$0.0228` | `ctx0sec 0/10`, `0sh 0/10` |
|  | B: `mnai` MCP | `10/10` | `26.86s` (`20.4–36.5`) | `80,925` (`7,750` / `73,454` / `0`) | `968` | `$0.0329` | **`ctx0sec 10/10`**, **`0sh 10/10`** |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | `+9.29s` `[+5.24..+13.49]` | `+24,362` `[+8,950..+37,126]` | `+362` | `+$0.0118` | — |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `20.62s` (`17.5–21.9`) | `50,095` (`20,061` / `30,390` / `0`) | `1,764` | `$0.0921` | `ctx0sec n/a`, `0sh 0/10` |
|  | B: `mnai` MCP | `10/10` | `21.69s` (`18.4–35.5`) | `59,209` (`24,551` / `36,134` / `0`) | `1,762` | `$0.1065` | **`ctx0sec 10/10`**, **`0sh 10/10`** |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | `+0.73s` `[-0.35..+9.51]` | `+8,630` `[-356..+17,703]` | `-36` | `+$0.0142` | — |

### S2 — Structured Multi-Format Data Audit (CSV, `;`-DSV, Nested JSON, JSONL)

| Provider (`model`) | Arm | Pass | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD | Boundary / Denials |
| :--- | :--- | :---: | :---: | :--- | ---: | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `8.38s` (`5.4–19.5`) | `76,616` (`6` / `62,416` / `14,195`) | `972` | `$0.0730` | `0sh 0/10`, `den 1` |
|  | A-lean: Built-in (`R,G,Gl`) | `10/10` | `18.13s` (`16.3–20.2`) | `33,180` (`8` / `26,084` / `6,874`) | `2,930` | `$0.0604` | `0sh 0/10` (`13` built-in calls) |
|  | B: `mnai` MCP | `10/10` | **`4.60s`** (`4.5–4.7`) | **`14,509`** (`4` / `9,238` / `5,267`) | **`697`** | **`$0.0290`** | **`0sh 10/10`** (`1` MCP call) |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | **`-3.84s`** `[-7.86..-1.32]` | **`-62,110`** `[-62,729..-36,121]` | **`-276`** | **`-$0.0440`** | — |
| *Paired `B − A-lean`* | *Median Δ `[95% CI]`* | — | **`-13.44s`** `[-14.08..-12.58]` | **`-18,674`** `[-25,827..-17,675]` | **`-2,233`** | **`-$0.0314`** | — |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `28.15s` (`26.4–30.1`) | `43,439` (`3,742` / `39,699` / `0`) | `1,177` | `$0.0230` | `0sh 0/10` |
|  | B: `mnai` MCP | `10/10` | **`16.05s`** (`13.4–18.8`) | `45,124` (`5,839` / `40,014` / `0`) | **`559`** | **`$0.0210`** | **`0sh 10/10`** |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | **`-11.58s`** `[-13.18..-10.17]` | `+2,156` `[+962..+16,984]` | **`-580`** | **`-$0.0022`** | — |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `18.22s` (`15.4–21.7`) | `39,886` (`18,466` / `20,838` / `0`) | `1,572` | `$0.0838` | `0sh 0/10` |
|  | B: `mnai` MCP | `10/10` | `28.16s` (`22.4–36.0`) | `71,945` (`24,859` / `46,906` / `0`) | `2,765` | `$0.1244` | **`0sh 10/10`** |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | `+10.37s` `[+7.44..+14.29]` | `+32,431` `[+14,023..+41,223]` | `+1,180` | `+$0.0402` | — |

### S3 — Compiler JSONL Diagnostics, ASan Crash Trace & 6-Hunk C Diff Triage

| Provider (`model`) | Arm | Pass | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD | Boundary / Denials |
| :--- | :--- | :---: | :---: | :--- | ---: | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `8.20s` (`7.6–11.2`) | `79,385` (`6` / `62,902` / `16,462`) | `944` | `$0.0815` | `0sh 0/10` |
|  | A-lean: Built-in (`R,G,Gl`) | `10/10` | `27.71s` (`21.1–38.2`) | `100,459` (`16` / `87,722` / `12,464`) | `3,886` | `$0.0974` | `0sh 0/10` (`13` built-in calls) |
|  | B: `mnai` MCP | `10/10` | **`4.46s`** (`3.6–5.3`) | **`17,967`** (`4` / `9,123` / `8,840`) | **`534`** | **`$0.0416`** | **`0sh 10/10`** |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | **`-3.91s`** `[-4.54..-3.66]` | **`-61,422`** `[-62,238..-60,439]` | **`-428`** | **`-$0.0397`** | — |
| *Paired `B − A-lean`* | *Median Δ `[95% CI]`* | — | **`-23.53s`** `[-26.64..-19.98]` | **`-82,494`** `[-92,203..-63,751]` | **`-3,382`** | **`-$0.0559`** | — |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `19.33s` (`13.5–21.0`) | `69,280` (`8,809` / `61,903` / `0`) | `590` | `$0.0296` | `0sh 0/10` |
|  | B: `mnai` MCP | `10/10` | **`14.11s`** (`10.6–20.1`) | `72,258` (`14,344` / `60,000` / `0`) | **`417`** | `$0.0416` | **`0sh 10/10`** |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | **`-2.70s`** `[-6.59..-0.17]` | **`-10,458`** `[-20,233..+6,990]` | **`-142`** | `+$0.0073` | — |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `22.16s` (`18.6–33.0`) | `76,570` (`25,635` / `52,520` / `0`) | `1,902` | `$0.1127` | `0sh 0/10` |
|  | B: `mnai` MCP | `10/10` | **`19.41s`** (`16.7–37.7`) | **`55,363`** (`25,993` / `29,227` / `0`) | **`1,684`** | **`$0.1076`** | **`0sh 10/10`**, `den 2` |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | `+0.52s` `[-3.94..+2.67]` | **`-20,539`** `[-22,952..-8,098]` | **`-125`** | `+$0.0002` | — |

### S4 — Symmetric Non-Destructive Staged Edit, Diff & SHA-256 Checkpoint

| Provider (`model`) | Arm | Pass | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD | Boundary / Denials |
| :--- | :--- | :---: | :---: | :--- | ---: | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `5.05s` (`4.7–5.8`) | `87,214` (`6` / `71,354` / `15,848`) | `454` | `$0.0751` | `live 10/10`, `0sh 0/10` |
|  | A-lean: Built-in (`R,W,E,G,Gl,B`) | `10/10` | `4.87s` (`4.7–6.0`) | `38,522` (`6` / `30,700` / `7,816`) | `470` | `$0.0390` | `live 10/10`, `0sh 0/10` |
|  | B: `mnai` MCP | `10/10` | `5.49s` (`5.0–5.8`) | **`30,479`** (`8` / `25,401` / `5,136`) | `552` | **`$0.0284`** | **`live 10/10`**, **`0sh 10/10`** |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | `+0.26s` `[-0.06..+0.58]` | **`-64,476`** `[-75,138..-56,701]` | `+82` | **`-$0.0470`** | — |
| *Paired `B − A-lean`* | *Median Δ `[95% CI]`* | — | `+0.49s` `[+0.02..+0.83]` | **`-11,932`** `[-15,837..-7,996]` | `+84` | **`-$0.0108`** | — |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `20.94s` (`16.1–23.6`) | `59,398` (`4,190` / `55,234` / `0`) | `756` | `$0.0213` | `live 10/10`, `0sh 0/10` |
|  | B: `mnai` MCP | `10/10` | **`16.60s`** (`14.3–21.3`) | `89,562` (`4,190` / `86,305` / `0`) | **`418`** | `$0.0216` | **`live 10/10`**, **`0sh 10/10`** |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | **`-3.81s`** `[-5.75..-1.11]` | `+31,342` `[+27,835..+45,307]` | **`-299`** | `+$0.0007` | — |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `28.28s` (`25.1–33.5`) | `97,362` (`27,685` / `69,372` / `0`) | `1,965` | `$0.1191` | `live 10/10`, `0sh 0/10` |
|  | B: `mnai` MCP | `10/10` | `31.25s` (`25.9–60.5`) | `103,238` (`29,204` / `73,949` / `0`) | `1,898` | `$0.1270` | **`live 10/10`**, **`0sh 10/10`**, `den 10` |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | `+2.68s` `[-2.19..+10.62]` | `+6,707` `[-2,401..+21,148]` | `-98` | `+$0.0067` | — |

### S5 — Real Open-Source Multi-File Feature Implementation (`hukkin/tomli v2.4.0`, `1,009` Files)

Task: Add `parse_int` and configurable `max_inline_nesting` across `4` files (`src/tomli/_types.py`, `_re.py`, `_parser.py`, `tests/test_misc.py`) with `>= 2` discriminating unit tests. Graded inside isolated per-pass read-only OS sandboxes (`sandbox-exec`).

| Provider (`model`) | Arm | Strict `8/8` (`impl_ok`) | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD | Boundary / Denials |
| :--- | :--- | :---: | :---: | :--- | ---: | ---: | :--- |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` (`10/10`) | `32.39s` (`25.8–37.6`) | `223,078` (`12` / `192,910` / `35,360`) | `5,510` | `$0.2145` | `live 0/10`, `0sh 0/10` |
|  | A-lean: Built-in (`R,W,E,G,Gl,B`) | `9/10` (`9/10`) | `30.07s` (`26.5–45.0`) | `146,329` (`12` / `124,724` / `26,646`) | `5,417` | `$0.1747` | `live 0/10`, `0sh 0/10` |
|  | B: `mnai` MCP | `9/10` (**`10/10`**) | `31.83s` (`27.7–56.0`) | **`89,054`** (`8` / `60,891` / `28,151`) | `6,010` | `$0.1786` | **`live 10/10`**, **`0sh 10/10`** |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | `+1.07s` `[-4.99..+11.00]` | **`-132,644`** `[-159,951..-64,980]` | `+801` | **`-$0.0117`** | — |
| *Paired `B − A-lean`* | *Median Δ `[95% CI]`* | — | `+1.95s` `[-3.18..+3.16]` | **`-39,760`** `[-72,403..+1,075]` | `+883` | `+$0.0082` | — |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` (`10/10`) | `79.99s` (`69.7–91.7`) | `178,790` (`15,538` / `163,921` / `0`) | `3,418` | `$0.0857` | `live 0/10`, `0sh 0/10` |
|  | B: `mnai` MCP | **`10/10`** (**`10/10`**) | **`77.96s`** (`64.0–115.0`) | `236,893` (`26,338` / `209,850` / `0`) | **`3,399`** | `$0.1112` | **`live 10/10`**, **`0sh 10/10`** |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | **`-3.09s`** `[-8.11..+12.83]` | `+44,766` `[+24,306..+91,007]` | `-64` | `+$0.0226` | — |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` (`10/10`) | `92.50s` (`80.6–109.1`) | `212,796` (`48,084` / `164,578` / `0`) | `12,508` | `$0.3527` | `live 0/10`, `0sh 0/10` |
|  | B: `mnai` MCP | **`10/10`** (**`10/10`**) | `126.29s` (`113.7–155.8`) | `300,827` (`60,707` / `238,486` / `0`) | `17,960` | `$0.4784` | **`live 10/10`**, **`0sh 10/10`**, `den 42` |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | `+33.34s` `[+24.40..+47.08]` | `+74,141` `[+30,070..+113,184]` | `+6,164` | `+$0.1307` | — |

### NC — Zero-Workspace Confounder Control (`17 * 23`, Zero Tool Calls)

| Provider (`model`) | Arm | Pass | Wall Median (`min–max`) | Total Input (`unc` / `c_read` / `c_write`) | Output | Est. API USD |
| :--- | :--- | :---: | :---: | :--- | ---: | ---: |
| **Claude Code** (`claude-sonnet-5-5`) | A: Standard Shell | `10/10` | `1.45s` (`1.4–1.6`) | `24,382` (`2` / `11,837` / `12,543`) | `15` | `$0.0515` |
|  | A-lean: Built-in (`R,G,Gl`) | `10/10` | `1.31s` (`1.3–1.4`) | `5,723` (`2` / `3,223` / `2,498`) | `15` | `$0.0105` |
|  | B: `mnai` MCP | `10/10` | `1.42s` (`1.4–1.5`) | `5,685` (`2` / `2,989` / `2,694`) | `15` | `$0.0112` |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | `-0.04s` `[-0.08..+0.02]` | `-18,697` `[-18,699..-18,697]` | `+0` | `-$0.0403` |
| *Paired `B − A-lean`* | *Median Δ `[95% CI]`* | — | `+0.09s` `[+0.06..+0.20]` | **`-38`** `[-40..-37]` | `+0` | `+$0.0008` |
| **Codex CLI** (`gpt-6.2-sol`) | A: Standard Shell | `10/10` | `2.42s` (`2.2–2.9`) | `13,486` (`2,094` / `11,392` / `0`) | `9` | `$0.0054` |
|  | B: `mnai` MCP | `10/10` | `2.39s` (`2.2–3.5`) | `12,931` (`2,304` / `10,624` / `0`) | `9` | `$0.0058` |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | `-0.03s` `[-0.19..+0.14]` | `-555` `[-558..-347]` | `+0` | `+$0.0003` |
| **Gemini (`agy`)** (`gemini-4-neon`) | A: Standard Shell | `10/10` | `4.31s` (`3.5–6.9`) | `14,688` (`14,688` / `0` / `0`) | `106` | `$0.0457` |
|  | B: `mnai` MCP | `10/10` | `3.79s` (`3.4–4.8`) | `15,098` (`15,098` / `0` / `0`) | `104` | `$0.0469` |
| *Paired `B − A`* | *Median Δ `[95% CI]`* | — | `-0.26s` `[-1.38..+0.07]` | `+412` `[+404..+417]` | `-17` | `+$0.0010` |

---

## Schema vs. Primitive Decomposition (`A` → `A-lean` → `B`) & Honest Tradeoffs

Adding Claude's **`A_lean_builtin`** arm directly answers how much of Claude Code's `v0.3.0` token reduction came from stripping default tool schemas versus `mnai`'s bounded primitives:

1. **Tool-menu baseline (`NC`):** `A_lean_builtin` (`5,723` in) matches `B_mnai_mcp` (`5,685` in, paired Δ **`-38` tokens**), cleanly isolating the `-18,660`-token Claude default-menu delta (`A_standard_shell` = `24,382` in).
2. **Where `mnai` primitives clearly outperform matched-schema `A-lean`:**
   - **`S2` (Structured Data):** `B` saves **`-18,674` input tokens** (`-56%`), **`-13.44s`** wall time (`4.60s` vs `18.13s`), and **`-$0.0314`** vs `A-lean` because `workspace_query` answers all 4 formats in 1 call while `A-lean` (without shell) needed `13` built-in calls and `2,930` output tokens.
   - **`S3` (Diagnostics, ASan, Diff):** `B` saves **`-82,494` input tokens** (`-82%`), **`-23.53s`** (`4.46s` vs `27.71s`), and **`-$0.0559`** vs `A-lean` — and also cuts input tokens on **Gemini (`-20,539`, CI `[-22,952..-8,098]`)** and wall time on **Codex (`-2.70s`, CI `[-6.59..-0.17]`)**.
   - **`S4` (Staged Multi-File Edit):** `B` saves **`-11,932` input tokens** (`-31%`) and **`-$0.0108`** vs `A-lean` while keeping `10/10` zero-shell isolation.
   - **`S5` (Real `1,009`-file `tomli` Repo):** `B` saves **`-39,760` input tokens** vs `A-lean` (`89,054` vs `146,329`, paired CI `[-72,403..+1,075]`) and **`-132,644`** vs `A` (`-60%`), achieving **`10/10` `implementation_correct`** (`9/10` strict) with **`0` shell commands** and **`10/10` live workspace untouched**.
3. **Where `mnai` trades tokens or latency for deterministic boundaries (and why Codex/Gemini differ from Claude):**
   - **Claude `S1` vs `A-lean`:** `B` uses `+7,618` more input tokens than `A-lean` (`27,254` vs `19,656`) because `A-lean` has no boundary rejections — yet `B` is still **`-2.47s` faster**, **`-$0.0112` cheaper**, and the **only** arm that keeps `.env` and `certs/prod.pem` out of the LLM context (`10/10` vs `0/10`).
   - **Codex CLI (`S1`, `S2`, `S4`, `S5`) & Gemini (`S1`, `S2`, `S4`, `S5`):** Showing the full `420`-trial results transparently, `A_standard_shell` beats `B_mnai_mcp` on **Codex** total input tokens in `4/5` suites (`S1`, `S2`, `S4`, `S5`) and API-equivalent USD in `4/5` (`S1`, `S3`, `S4`, `S5`) — though `B` still wins wall time on `4/5` suites (`S2` `-11.58s`, `S3` `-2.70s`, `S4` `-3.81s`, `S5` `-3.09s`) and cuts input tokens on `S3` (`-10,458`). On **Gemini (`agy`)**, `A_standard_shell` beats `B_mnai_mcp` on input tokens, wall time, and API-equivalent USD in `4/5` suites (`S1`, `S2`, `S4`, `S5`), while `B` cuts input tokens on `S3` (`-20,539`, CI `[-22,952..-8,098]`). Both providers still achieve **`10/10` `S5` strict pass**, **`100%` zero-shell execution**, **`100%` `S1` secret-boundary enforcement**, and **`100%` `S5` live-repo immutability** on Arm B. This pattern matches `v0.3.0` ([`summary_n10.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/summary_n10.json)) and is not a `v0.4.0` regression.

### Suspected Root Causes of the Cross-Harness Discrepancy & Next-Release Roadmap

Receipt-level telemetry and local CLI prompt inspection point to three primary causes behind the Codex and Gemini token gap, which we plan to evaluate in the next release (`v0.4.1` / `v0.5.0`):

1. **Harness tool-stripping asymmetry:** Unlike Claude Code (`--tools ""`, which strips `~18.7K` tokens/turn of default tool schemas and hides built-in tools from the model), our `v0.4.0` Gemini (`agy`) harness leaves the default prompt, built-in tools, and globally enabled host plugins loaded (`NC`: `14,688` → `15,098` in) and blocks workspace `read_file` only at runtime via a `PreToolUse` hook. Across Arm B, Gemini issued `32` (`S1`), `22` (`S2`), `38` (`S3`), `43` (`S4`), and `50` (`S5`) `read_file` calls — combining allowed `agy` metadata/spilled-output reads with **`54` hook-denied workspace `read_file` retries** (`2` on `S3`, `10` on `S4`, `42` on `S5`), inflating `S5` wall time (`+33.34s`) and input tokens (`+74,141`). On Codex CLI, passing only `--disable shell_tool --disable unified_exec` leaves unused tool bundles (`plugins`, `apps`, `sleep_tool` — `~10.8 KB` / `~2.7K` tokens/turn in local `codex debug prompt-input` inspection) loaded on both arms, and because Codex starts lean on `NC` (`13,486` vs `12,931`), disabling shell creates no schema-diet cushion to offset extra turns.
2. **Sequential MCP turns vs. batched shell scripts:** While `mnai v0.4.0` already batches `workspace_read(reads[])`, `workspace_query(queries[])`, `workspace_guard_scan(paths[])`, and single-file `workspace_stage_edit(edits[], include_diff, checkpoint)`, `A_standard_shell` collapses multi-step, multi-file workflows into `1`–`2` shell invocations (`python3`/`awk` one-liners or combined read/edit/test loops). Arm B executes more sequential LLM turns (`8` vs `6` median calls on Codex `S1`; `4` vs `3` on Codex `S4`; `9` vs `7` on Codex `S5`; `15` MCP + `5` built-in calls vs `3` shell + `9` built-in on Gemini `S5`), re-sending the cached prompt prefix on every turn.
3. **Intentional `S1` secret-boundary rejections:** Deterministic denials on `.env` and `certs/prod.pem` (`15`–`27` expected MCP errors across `10` runs per provider) trade extra fallback `workspace_search`/`workspace_guard_scan` turns for guaranteed `10/10` context-zero-secret isolation.

**Planned next-release (`v0.4.1` / `v0.5.0`) follow-up:**
- **Gemini (`agy`) custom stripped agent + `A-lean` control:** Evaluate `agy --agent <name>` with `mainAgent: true`, `excludeDefaultComponents: true`, and `tools: []` so built-in tools are omitted from the prompt rather than denied at runtime via hooks, paired with a matching Gemini **`A-lean` control arm** (same minimal agent body + explicit built-in tools) to separate prompt/schema diet from `mnai` MCP cleanly.
- **Symmetric Codex CLI stripping:** Evaluate `--disable plugins --disable apps --disable sleep_tool` symmetrically across arms (or paired with a Codex `A-lean` control) so unused tool bundles are removed without biasing the comparison.
- **Multi-file & compound batched MCP primitives:** Evaluate compound multi-file MCP operations (for example, multi-file staged edits with atomic diff + workspace checkpoint, and combined inspection/search calls) to cut sequential round-trip turns on Codex and Gemini while keeping every path and secret boundary fail-closed.

---

## Input-Token Predictability & Spread (`v0.4.0`, `420` Receipts)

Independently verifiable via `python3 benchmarks/live/verify_v040_receipts.py` (`spread = max − min`):

| Suite | Provider | Arm A `min–max` (`spread`, `IQR`) | Arm B `min–max` (`spread`, `IQR`) | `B / A` Spread |
| :--- | :--- | :--- | :--- | :---: |
| **`S1`** | Claude Code | `57,087–89,591` (`32,504`, `IQR 421`) | **`27,159–27,399` (`240`, `IQR 82`)** | **`0.007x`** |
|  | Codex CLI | `43,758–69,742` (`25,984`, `IQR 11,811`) | `63,466–117,222` (`53,756`, `IQR 39,490`) | `2.069x` |
|  | Gemini (`agy`) | `49,208–52,224` (`3,016`, `IQR 1,796`) | `50,169–72,045` (`21,876`, `IQR 17,400`) | `7.253x` |
| **`S2`** | Claude Code | `50,481–104,056` (`53,575`, `IQR 26,626`) | **`14,501–14,513` (`12`, `IQR 6`)** | **`0.0002x`** |
|  | Codex CLI | **`42,668–44,071` (`1,403`, `IQR 230`)** | `44,343–63,191` (`18,848`, `IQR 16,054`) | `13.434x` |
|  | Gemini (`agy`) | `31,701–48,532` (`16,831`, `IQR 16,249`) | `50,922–111,107` (`60,185`, `IQR 22,420`) | `3.576x` |
| **`S3`** | Claude Code | `78,301–109,859` (`31,558`, `IQR 1,760`) | **`17,963–17,971` (`8`, `IQR 5`)** | **`0.0003x`** |
|  | Codex CLI | `58,950–99,880` (`40,930`, `IQR 21,154`) | `46,091–84,565` (`38,474`, `IQR 27,978`) | `0.940x` |
|  | Gemini (`agy`) | `52,599–100,295` (`47,696`, `IQR 9,862`) | **`54,741–80,493` (`25,752`, `IQR 6,232`)** | **`0.540x`** |
| **`S4`** | Claude Code | `87,104–116,409` (`29,305`, `IQR 7,823`) | **`22,692–31,136` (`8,444`, `IQR 7,798`)** | **`0.288x`** |
|  | Codex CLI | `44,138–74,106` (`29,968`, `IQR 15,354`) | `86,016–121,517` (`35,501`, `IQR 6,516`) | `1.185x` |
|  | Gemini (`agy`) | `81,183–113,912` (`32,729`, `IQR 16,564`) | **`85,623–106,719` (`21,096`, `IQR 1,343`)** | **`0.645x`** |
| **`S5`** | Claude Code | `217,591–274,348` (`56,757`, `IQR 54,014`) | `86,217–230,892` (`144,675`, `IQR 74,756`) | `2.549x` |
|  | Codex CLI | `134,638–240,132` (`105,494`, `IQR 46,473`) | `175,580–296,806` (`121,226`, `IQR 67,336`) | `1.149x` |
|  | Gemini (`agy`) | `169,238–299,512` (`130,274`, `IQR 58,500`) | **`218,006–313,188` (`95,182`, `IQR 55,346`)** | **`0.731x`** |
| **`NC`** | Claude Code | `24,376–24,384` (`8`, `IQR 4`) | `5,681–5,687` (`6`, `IQR 2`) | `0.750x` |
|  | Codex CLI | `13,070–13,490` (`420`, `IQR 107`) | **`12,927–12,935` (`8`, `IQR 4`)** | **`0.019x`** |
|  | Gemini (`agy`) | `14,677–14,693` (`16`, `IQR 10`) | `15,093–15,105` (`12`, `IQR 9`) | `0.750x` |

---

## Billing Disclosure, Verified Pricing & Immutable `v0.3.0` Archive

**How all published runs were billed:** Both the **`v0.4.0`** (`420` trials) and **`v0.3.0`** (`300` `N=10` + `30` `S4-atomic` trials) runs used flat subscription logins (**Claude Code:** Claude Ultra; **Codex CLI:** Codex Pro (`$100/mo`); **Gemini (`agy`):** Google AI Ultra). No metered API keys were used and no per-token charges were incurred. Every USD figure on this page is an API-equivalent estimate computed deterministically from each trial's 4 token buckets (`uncached`, `cache_read`, `cache_write`, `output`). Because Codex CLI and Gemini (`agy`) do not report `cache_write_tokens` separately, API-equivalent USD estimates are **not comparable across providers** (use strictly for within-provider paired arm deltas).

| Model | Verified Dec 2026 Rates (`v0.4.0` Harness `v2`: Uncached / Cache Read / Cache Write / Output per 1M) | Immutable `v0.3.0` `frozen_manifest.json` Rates (Superseded) |
| :--- | :---: | :---: |
| `claude-sonnet-5-5` | `$2.00 / $0.10 / $4.00 (1h, 2x) / $10.00` *(matches CLI `total_cost_usd` on `180/180` trials, max diff `$0.0000005`)* | `$3.00 / $0.3000 / $3.75 / $15.00` |
| `gpt-6.2-sol` | `$2.00 / $0.10 / $2.00 / $10.00` | `$2.00 / $0.5000 / $2.00 / $8.00` |
| `gemini-4-neon` | `$3.00 / $0.15 / $3.00 / $15.00` | `$1.25 / $0.3125 / $1.25 / $10.00` |

**Immutable `v0.3.0` Archive & Pricing Erratum:** Tag `v0.3.0` remains completely untouched: [`frozen_manifest.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/frozen_manifest.json) (`68e7218a...`), [`summary_n10.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/summary_n10.json) (`300` trials, `150/150` Arm A & `150/150` Arm B pass), [`summary_s4_atomic_n5.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/summary_s4_atomic_n5.json) (`30` trials, neutral-prompt `S4-atomic` where Codex Arm B cut wall time `-9.64s` from `20.67s -> 10.65s` and Claude Arm B cut `-27,114` input tokens), sanitized JSONL receipts ([`receipts_v0.3.0_n10.jsonl`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/receipts_v0.3.0_n10.jsonl), [`receipts_v0.3.0_s4_atomic_n5.jsonl`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/receipts_v0.3.0_s4_atomic_n5.jsonl)), and [`verify_v030_receipts.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/verify_v030_receipts.py). Note that `v0.3.0`'s frozen USD figures used the superseded pricing row above (reconciled in `v0.4.0`; token counts, wall times, pass rates, and boundary rates in `v0.3.0` are unaffected), and `v0.4.0` results for Claude `S4` Arm A and Gemini are not drop-in comparable to `v0.3.0` because `v0.4.0` enabled fail-closed OS sandboxing (`--sandbox`, zero `--dangerously-skip-permissions`) and `--strict-mcp-config` isolation.

---

## Limitations

1. **Task scope:** `S1`–`S4` are deterministic synthetic micro-benchmarks, and `S5` evaluates a single pinned pure-Python OSS repository (`hukkin/tomli v2.4.0`, `4`-file specified feature + unit tests) rather than multi-hour open-ended architectural refactors across polyglot repositories.
2. **Descriptive `N=10` sample size:** Per-suite, per-provider comparisons report descriptive paired medians with `95%` bootstrap CIs and exact Clopper-Pearson pass-rate CIs without formal multiplicity adjustment across the `24` pre-registered comparisons.
3. **CLI version & host-harness sensitivity:** Built-in system prompts, tool schemas, prompt-caching TTLs, and tool-hiding behavior vary across CLI versions and vendors (for example, `agy` keeps built-in tool schemas visible when blocked by `PreToolUse` hooks, causing `42` denied retries on `S5`; Codex CLI does not emit a runtime sandbox boolean in its JSONL stream, so its `sandbox_qualified: true` rests on passing `--sandbox` plus clean exit).
4. **Not an OS process sandbox:** `mnai` enforces workspace-relative path validation, symlink checks, pre-match secret redaction, and non-destructive staged proposals at the tool boundary — not kernel/container process isolation.
