# Benchmarks (`mnai v0.5.0` Verified Measured Results)

This page reports two complementary, reproducible benchmark suites for **`mnai v0.5.0`** (with the verified **`v0.4.0`** and immutable **`v0.3.0`** historical archives preserved verbatim at the bottom):

1. **Tier 1 — Deterministic Offline Benchmarks (`v0.5.0`, `B1`–`B8`, `N=50`, `8/8 PASS`):** Zero-cost, zero-network latency, memory, throughput, byte-reduction, `v0.5.0` capability, and security scorecard on both Apple M4 Pro (`darwin-arm64`) and Debian 12 GCE Intel Xeon (`linux-x86_64`).
2. **Tier 2 — Paired Live-Agent A/B Benchmarks (`v0.5.0`, `1,480` Total Trials)**:
   - **Frozen `N=10` Core + Neutral `S6` (`1,120` trials):** Seeded cyclic paired comparison (`A_standard_shell`, `A_lean_builtin` on Claude Code & Antigravity `agy`, and `B_mnai_mcp` zero-shell standalone MCP) across `14` suites (`S1`–`S5`, `7` neutral `S6` tasks, boundary probe `S6_D2`, and zero-workspace control `NC`) on Claude Code, Codex CLI, and Antigravity (`agy` / Gemini), pinned to [`frozen_manifest_v0.5.0.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/frozen_manifest_v0.5.0.json).
   - **Frozen `N=5` Co-Installed Arm C Sub-Experiment (`360` trials, `359/360` PASS):** Evaluates unprompted adoption (`C_unprompted`), `mnai hook --guard-only` (`A_guarded`, `C_guarded`), and `mnai hook --reroute` (`C_reroute`) across `6` suites (`S1`, `S3`, `S6_J3`, `S6_L3`, `S6_D1`, `S6_D2`), pinned to [`frozen_manifest_v0.5.0_coinstalled.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/frozen_manifest_v0.5.0_coinstalled.json).

---

# Part 1 — Tier 1 Deterministic Benchmarks (`v0.5.0`: `B1`–`B8`, `N=50`, `8/8 PASS`)

> **Reproduce locally in < 40 seconds:** Run [`benchmarks/run_bench.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/run_bench.py) (Python 3 standard library only, zero network calls) against any built or downloaded `mnai` binary. Verified `v0.5.0` receipts are checked in at [`benchmarks/results/v0.5.0-darwin-arm64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/v0.5.0-darwin-arm64.json) and [`benchmarks/results/v0.5.0-linux-x86_64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/v0.5.0-linux-x86_64.json).

## Pinned Binaries & Test Environments (`v0.5.0`)

| Artifact / Platform | Value | SHA-256 (first 16 hex) |
| :--- | :--- | :--- |
| **Tested Binary (`darwin-arm64`)** | `mnai 0.5.0` · `395,288 B` · `1` dynamic runtime dep (`libSystem.B.dylib`) | `f9e6333d6729ecdf...` |
| **Tier 1 Receipt (`darwin-arm64`)** | `benchmarks/results/v0.5.0-darwin-arm64.json` (`16,363 B`, `8/8` PASS) | `12da1c97d0ad4c52...` |
| **macOS Hardware / OS / Toolchain** | MacBook Pro (14-inch, M4 Pro, 2024; `Mac16,8`), Apple M4 Pro (14-core CPU: 10P+4E, 20-core GPU), 48 GB RAM, macOS 27.2.1 (`26B131`, Darwin 27.2.0), Python 3.15.2, host cc: Apple clang 21.0.0 | — |
| **Tested Binary (`linux-x86_64`)** | `mnai-v0.5.0-linux-x86_64` · `367,328 B` · `1` `NEEDED` dep (`libc.so.6`) | `6c0ddf49ad26eddc...` |
| **Tier 1 Receipt (`linux-x86_64`)** | `benchmarks/results/v0.5.0-linux-x86_64.json` (`16,251 B`, `8/8` PASS) | `89eceed47d02f807...` |
| **Linux Hardware / OS / Toolchain** | Google Compute Engine, Intel(R) Xeon(R) CPU @ 2.20GHz (4-core CPU), 15.6 GB RAM, Debian GNU/Linux 12, Python 3.11.2, host cc: gcc 12.2.0 | — |
| **Iterations** | `50` iterations (`+3` warmup) on primary benches; `30` on baselines / heavy ops; `100` on sustained MCP session | — |

---

## B1 — Footprint & Cold Startup

| Operation | `p50` (ms) | `p95` (ms) | `min`–`max` (ms) | Mean (ms) | Peak RSS (`KiB`) |
| :--- | :---: | :---: | :---: | :---: | ---: |
| `mnai --version` (`N=50`) | **`2.137`** | `2.455` | `1.888`–`2.626` | `2.172` | **`1,856.0`** |
| `mnai mcp-serve` (`initialize` + `ping` + EOF, `N=50`) | **`2.115`** | `2.408` | `1.840`–`2.643` | `2.139` | **`2,032.0`** |
| `mnai selftest` (`N=30`) | `16.535` | `16.995` | `15.981`–`17.619` | `16.570` | *(in-process suite)* |
| Baseline: `python3 -c "pass"` (`N=30`) | `12.401` | `13.295` | `12.042`–`13.377` | `12.519` | `13,008.0` |
| Baseline: `node -e ""` (`N=30`) | `75.207` | `76.241` | `73.813`–`76.634` | `75.298` | `39,552.0` |

---

## B2 — Persistent MCP & Batching (`mcp-serve --read-only`)

Measured over a single persistent stdio JSON-RPC pipe with zero process respawns:

| Workload | JSON-RPC Calls | `p50` (ms) | `p95` (ms) | Mean (ms) | Batch Speedup (`p50`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `workspace_read(reads[16])` (batched, `N=50`) | `1` | **`0.557`** | `0.606` | `0.564` | **`1.51x`** (`16 -> 1` round-trips) |
| `workspace_read` × 16 sequential (`N=50`) | `16` | `0.841` | `0.936` | `0.850` | baseline |
| `workspace_query(queries[8])` (batched, `N=50`) | `1` | **`0.522`** | `0.560` | `0.532` | **`1.43x`** (`8 -> 1` round-trips) |
| `workspace_query` × 8 sequential (`N=50`) | `8` | `0.744` | `0.811` | `0.759` | baseline |
| **100-call sustained session** | `100` | **`0.264`/call** | `0.669`/call | `0.307`/call | **`100/100`** (`31.743 ms` total, `zero_call_cliff: true`) |

---

## B3 — Streaming `search` & `list` (`13.25 MiB` UTF-8 Workspace)

Workspace: `29` non-secret files (`13,889,849 B`) plus inline secret fixtures and a denied `.env` file. Every `mnai` scan enforces strict UTF-8 validation, pre-match secret redaction, secret-filename exclusion, and SHA-256 snapshot cursor binding.

| Operation | Output Bytes | Matches / Entries | `p50` (ms) | `p95` (ms) | Mean (ms) |
| :--- | ---: | :---: | :---: | :---: | :---: |
| `mnai list` (`N=50`) | `4,386` | `29` entries | `42.970` | `43.772` | `43.026` |
| `mnai search --compact` (page 1, `N=50`) | `7,616` | `64` hits / `248` total | `108.357` | `110.390` | `108.615` |
| `mnai search --count-only` (`N=50`) | `1,485` | `248` total | `108.802` | `111.906` | `109.051` |
| `mnai search` **8 patterns** (`--count-only`, 1 pass, `N=50`) | `1,776` | `68` total | `113.882` | `115.303` | `113.640` |
| `mnai search --compact --context 3` (`N=50`) | `3,010` | `4` hits | `111.435` | `113.529` | `111.456` |
| `mnai search --cursor <token>` (page 2, `N=50`) | `6,531` | `64` hits | `109.140` | `110.562` | `109.039` |
| Baseline: `grep -rn` *(unbounded, no safety, `N=30`)* | `16,784` | *(unbounded)* | `14.148` | `14.375` | `14.053` |

---

## B4 — Structured `query` (CSV, `;`-DSV, Nested JSON, JSONL)

| Workload | Raw Input | Output Bytes | Byte Reduction | `p50` (ms) | `p95` (ms) | Mean (ms) |
| :--- | ---: | ---: | :---: | :---: | :---: | :---: |
| CSV (1,500 rows) `--schema-only` (`N=50`) | `157,914 B` | `618 B` | **`99.61%`** | `3.468` | `3.694` | `3.474` |
| CSV `--filter` + `--select` + `--limit 20` (`N=50`) | `157,914 B` | `1,453 B` | **`99.08%`** | `3.470` | `3.786` | `3.497` |
| CSV `--group-by` + `--count-only` (`N=50`) | `157,914 B` | `427 B` | **`99.73%`** | `3.515` | `3.756` | `3.526` |
| `;`-DSV (24,000 rows) `--filter` + `--group-by` + `--count-only` (`N=50`) | `1,224,000 B` | `300 B` | **`99.98%`** | `17.012` | `17.477` | `16.913` |
| Nested JSON (750 objects) `--filter` + `--group-by` + `--count-only` (`N=50`) | `150,847 B` | `365 B` | **`99.76%`** | `3.778` | `4.085` | `3.789` |
| JSONL (11,500 lines) `--filter` + `--select` + `--limit 25` (`N=50`) | `1,973,130 B` | `1,937 B` | **`99.90%`** | `29.035` | `29.905` | `29.107` |
| Baseline: `python3` CSV filter (`N=30`) | `157,914 B` | *(same rows)* | — | `20.727` | `22.415` | `21.045` |
| Baseline: `python3` JSONL filter (`N=30`) | `1,973,130 B` | *(same rows)* | — | `29.671` | `30.021` | `29.677` |
| Baseline: `jq` nested JSON (`N=30`) | `150,847 B` | *(count only)* | — | `5.233` | `5.605` | `5.216` |
| Baseline: `jq` JSONL filter (`N=30`) | `1,973,130 B` | *(same rows)* | — | `21.209` | `22.061` | `21.326` |

---

## B5 — Lossless `diagnostics` & `sanitizer` Trace Reduction

| Workload | Raw Input | Reduced Output | Byte Reduction | Integrity / Hygiene | `p50` (ms) | `p95` (ms) |
| :--- | ---: | ---: | :---: | :--- | :---: | :---: |
| `mnai diagnostics` (JSONL, `4` unique groups: `2` error, `2` warning, `N=50`) | `497,996 B` | `7,009 B` (`7,614 B` JSON) | **`98.59%`** | `lossless_expand_sha256_verified: true` | `8.559` | `8.896` |
| `mnai diagnostics --expand --raw --sha256` (`N=50`) | `7,009 B` | `497,996 B` | *(lossless restore)* | SHA-256 exact match | `8.130` | `8.676` |
| `mnai sanitizer` (ASan trace, `6` primary frames, `N=50`) | `6,469 B` | `628 B` | **`90.29%`** | **`0` host-path segments remaining** | `2.255` | `2.663` |

---

## B6 — Multi-Hunk `diff`, `stage`, `checkpoint`, & Format 1B

| Workload | Payload / Scope | Output / Throughput | `p50` (ms) | `p95` (ms) |
| :--- | :--- | :--- | :---: | :---: |
| `mnai diff --compare` (`8` scattered hunks, `N=50`) | `531,690 B` | `1,903 B` (**`99.64%`** smaller than raw; `diff -u` is `5,173 B`; staged JSON `5,585 B`) | `8.425` | `8.695` |
| `mnai stage --from-file` (`8` hunks, `N=30`) | `531,690 B` | `verified_replay: true`, live file untouched | `18.634` | `19.155` |
| `mnai diff` (staged, `N=50`) | `531,690 B` | `5,585 B` staged diff JSON | `12.759` | `13.196` |
| `mnai checkpoint --workspace` (double-scan, `N=30`) | `500` files | Deterministic SHA-256 workspace manifest | `23.708` | `24.938` |
| Format 1B `mnai fold` (`4 MiB`, `N=30`) | `4,187,035 B` | **`154.0 MiB/s`** (`sha256_roundtrip_verified: true`) | `25.927` | `26.214` |
| Format 1B `mnai unfold` (`4 MiB`, `N=30`) | `4,187,035 B` | **`239.2 MiB/s`** (`sha256_roundtrip_verified: true`) | `16.696` | `17.157` |

---

## B7 — Security & Fail-Closed Scorecard (`v0.5.0`: `100% PASS`)

Every check passed **`100%`** (`all_passed: true`) with **`0` leaked secret bytes** (standard `cat`/`grep`/`jq` read all 20 secret filenames, inline PEM/token bodies, and unredacted CSV columns unless externally wrapped):

| Security / Integrity Check | Result |
| :--- | :---: |
| Canonical 20 secret test paths blocked on `read` | **`20/20`** |
| Canonical 20 secret test paths excluded from `list` | **`20/20`** |
| Inline PEM + synthetic API token redacted | **`PASS`** |
| Escaped Unicode MCP secret probe blocked | **`PASS`** |
| Closed-oracle `query --count-only` probe blocked | **`PASS`** |
| Path traversal blocked | **`PASS`** |
| Symlink escape blocked | **`PASS`** |
| Stale search cursor blocked | **`PASS`** |
| Stale stage revision blocked | **`PASS`** |
| Pre-stage `--expected-base-sha256` drift blocked | **`PASS`** |
| **Total leaked secret bytes** | **`0`** |

---

## B8 — `v0.5.0` New Capabilities (`8/8` Group PASS)

| Capability | Measured Output / Scope | `p50` (ms) | `p95` (ms) | Mean (ms) |
| :--- | :--- | :---: | :---: | :---: |
| **MCP schema budget** | `tools/list` **`6,208 B`** + `instructions` **`277 B`** = **`6,485 B`** (`within_budget: true`) | — | — | — |
| `search` v2: Thompson NFA regex + brace glob (`N=50`) | `80` matches | `4.047` | `4.360` | `4.096` |
| `search` v2: ReDoS linear-time guard `(a+)+b` (`N=30`) | `5,001 B` adversarial input (`O(n)` linear time) | `2.335` | `2.483` | `2.343` |
| `list` v2: `--summary-only` (`N=50`) | `121` files | `4.724` | `5.053` | `4.740` |
| `diagnostics` v2: compiler-text parser (`N=50`) | `35,193 B -> 1,673 B` (**`95.25%`** reduction, `2` errors incl. fatal, `redacted: true`) | `2.419` | `2.565` | `2.384` |
| `query` v2: aggregates + top-k (`5,000` CSV rows, `N=50`) | `89,394 B -> 1,017 B` (**`98.86%`** reduction) | `3.621` | `3.844` | `3.606` |
| Multi-file MCP `workspace_stage_edit` (`4` files, `N=30`) | `applied_count: 4` | `2.390` | `2.839` | `2.423` |
| CLI `PreToolUse` hook — Claude guard allow (`N=50`) | Cold CLI invocation | `2.175` | `2.499` | `2.182` |
| CLI `PreToolUse` hook — Claude guard deny (`N=50`) | Cold CLI invocation | `2.023` | `2.336` | `2.041` |
| CLI `PreToolUse` hook — Claude guard bash deny (`N=50`) | Cold CLI invocation | `2.296` | `2.729` | `2.338` |
| CLI `PreToolUse` hook — Claude reroute deny (`N=50`) | Cold CLI invocation | `2.217` | `2.584` | `2.241` |
| CLI `PreToolUse` hook — Antigravity guard deny `exit 0` (`N=50`) | Cold CLI invocation | `2.245` | `2.731` | `2.310` |
| CLI `PreToolUse` hook — Antigravity guard bash deny `exit 0` (`N=50`) | Cold CLI invocation | `2.299` | `2.659` | `2.315` |
| CLI `PreToolUse` hook — Antigravity reroute deny `exit 0` (`N=50`) | Cold CLI invocation | `2.264` | `2.671` | `2.290` |

## Linux `x86_64` Tier 1 Reference Summary (`v0.5.0-linux-x86_64.json`, `8/8 PASS`)

Full per-group JSON checked in at [`benchmarks/results/v0.5.0-linux-x86_64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/v0.5.0-linux-x86_64.json) (`Debian GNU/Linux 12`, GCE 4-core Intel Xeon @ 2.20 GHz, `gcc 12.2.0`, `mnai-v0.5.0-linux-x86_64` `367,328 B`, `libc.so.6` only):

| Group | Key Measured `v0.5.0` (`linux-x86_64`) |
| :--- | :--- |
| **`B1` Footprint & Startup** | Cold `--version` **`p50 0.945 ms`** (`p95 1.079 ms`); cold `mcp-serve` init+ping **`p50 0.992 ms`** (`p95 1.182 ms`); `python3` noop `14.447 ms` |
| **`B2` MCP Batching** | `workspace_read(reads[16])` `p50 1.949 ms` (`1.62x`); `workspace_query(queries[8])` `p50 2.452 ms` (`1.53x`); 100-call session `100/100` PASS (`109.25 ms`, `0.847 ms`/call) |
| **`B3` Search & List** | `list` `p50 115.895 ms`; `search --compact` `475.947 ms`; `--count-only` `476.047 ms`; 8-pattern `496.386 ms`; raw `grep -rn` `7.886 ms` |
| **`B4` Structured Query** | CSV filter `p50 8.181 ms` (`99.08%`); 24k DSV `58.992 ms` (`99.98%`); nested JSON `10.173 ms` (`99.76%`); 11.5k JSONL `121.318 ms` (`99.90%`) |
| **`B5` Diagnostics & ASan** | Compiler JSONL `p50 23.935 ms` (`98.59%`, lossless expand `20.584 ms`); ASan reducer `p50 1.492 ms` (`90.29%`, `0` host paths) |
| **`B6` Diff, Stage & F1B** | 512 KiB 8-hunk `diff --compare` `p50 21.168 ms` (`99.64%`); 500-file `checkpoint` `28.483 ms`; F1B `fold` `49.5 MiB/s` / `unfold` `75.5 MiB/s` |
| **`B7` Security Scorecard** | **`100%` PASS** (`20/20` secret reads blocked, `20/20` excluded from `list`, **`0` leaked secret bytes**) |
| **`B8` `v0.5.0` Capabilities** | MCP schema **`6,485 B`** (`<= 7,000 B` PASS); regex + brace-glob `4.021 ms`; ReDoS `(a+)+b` **`1.714 ms`**; `list --summary-only` `4.279 ms`; `compiler-text-v1` `3.238 ms` (`95.25%`); `query` v2 5k rows `7.807 ms` (`98.86%`); 4-file MCP stage+apply `36.452 ms`; cold `mnai hook` **`p50 0.915–1.038 ms`** (`p95 1.113–1.214 ms`) across all 7 Claude/Antigravity modes |

---

# Part 2 — Tier 2 Paired Live-Agent A/B Benchmarks (`v0.5.0`: `1,480` Total Trials)

Tier 2 `v3` evaluates **`mnai v0.5.0`** across **`1,480` total frozen trials**:
- **`1,120` Core + Neutral `S6` trials (`N=10`):** `14` suites (`S1`–`S5`, `7` neutral `S6` tasks, boundary probe `S6_D2`, and `NC`) × (`3` arms Claude `420` + `2` arms Codex `280` + `3` arms Antigravity/Gemini `420`).
- **`360` Co-Installed Arm C trials (`N=5`):** `6` suites (`S1`, `S3`, `S6_J3`, `S6_L3`, `S6_D1`, `S6_D2`) × (`5` arms Claude `150` + `2` arms Codex `60` + `5` arms Antigravity/Gemini `150`).

> **Independently verify all `1,480` receipts:** Run `python3 benchmarks/live/verify_v050_receipts.py` against the checked-in manifests, summaries, and JSONL receipts under `benchmarks/live/`.

## Frozen Provenance, CLI Versions & Integrity Checks (`v0.5.0`)

| Artifact / Runtime | Value / Observed Version | SHA-256 (first 16 hex) |
| :--- | :--- | :--- |
| Tested `mnai` binary (Tier 1 & Tier 2) | `mnai 0.5.0` (`darwin-arm64`, `395,288 B`) | `f9e6333d6729ecdf...` |
| Tier 1 receipt (`v0.5.0-darwin-arm64.json`) | `16,363 B`, `8/8` groups PASS | `12da1c97d0ad4c52...` |
| Frozen `N=10` manifest (`frozen_manifest_v0.5.0.json`) | `28,326 B` (`14` suites, `1,120` trials) | `8a4372fcb0eb3926...` |
| Unified `N=10` summary (`summary_v0.5.0_n10.json`) | `919,797 B` (`no_heterogeneous_token_pooling: true`) | `8862f9cd2f614637...` |
| Sanitized `N=10` receipts (`receipts_v0.5.0_n10.jsonl`) | `3,599,808 B` (`1,120` trials) | `4e8c2790e94df639...` |
| Frozen `N=5` Co-Installed manifest (`frozen_manifest_v0.5.0_coinstalled.json`) | `22,311 B` (`6` suites, `360` trials) | `293a9db27efd7944...` |
| Co-Installed `N=5` summary (`summary_v0.5.0_coinstalled_n5.json`) | `472,586 B` (`359/360` PASS) | `e0e106d0f7d0a53a...` |
| Sanitized `N=5` receipts (`receipts_v0.5.0_coinstalled_n5.jsonl`) | `1,155,868 B` (`360` trials) | `40a1b48714757966...` |
| **Test Machine** | MacBook Pro (14-inch, M4 Pro, 2024; `Mac16,8`), Apple M4 Pro (14-core CPU: 10P+4E, 20-core GPU), 48 GB RAM, macOS 27.2.1 (`26B131`), Python 3.15.2, Apple clang 21.0.0 | — |
| **Claude Code** | `2.1.332 (Claude Code)` · model `claude-sonnet-5-5` · `570/570` Claude trials match CLI `total_cost_usd` within `<= $1e-6` | — |
| **Codex CLI** | `codex-cli 0.178.0-alpha.5` · model `gpt-6.2-sol` | — |
| **Antigravity (`agy` / Gemini)** | `agy 1.6.0` · model `gemini-4-neon` · live Seatbelt confinement probe: `verified: true`, `escaped: false`, `inside_ok: true`, `outside_attempted: true`, `outside_denied: true`, `bypass_denials: 0` | — |
| **Model-Mismatch Audit** | **`0` model-mismatch pairs** across all `1,480` trials | — |

---

## `S6` Neutral Headline (`210/210` `100%` Pass on `B_mnai_mcp`)

Included neutral suites: **`S6_J3`, `S6_R3`, `S6_L3`, `S6_L5`, `S6_D1`** (`5` dev neutral) + **`S6_H1`, `S6_H2`** (`2` held-out neutral). Boundary probe **`S6_D2`** is strictly excluded from this headline, and **zero heterogeneous token pooling** is performed across suites.

| Provider | Arm | Dev Neutral (`50` trials) | Held-Out Neutral (`20` trials) | Total Neutral `S6` (`70` trials) | Neutral Infra Errors |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Claude Code** | `A_standard_shell` | `50/50` | `19/20` | `69/70` (`98.6%`) | `0` |
|  | `A_lean_builtin` | `45/50` | `20/20` | `65/70` (`92.9%`) | `0` |
|  | **`B_mnai_mcp`** | **`50/50`** | **`20/20`** | **`70/70` (`100%`)** | **`0`** |
| **Codex CLI** | `A_standard_shell` | `50/50` | `20/20` | `70/70` (`100%`) | `0` |
|  | **`B_mnai_mcp`** | **`50/50`** | **`20/20`** | **`70/70` (`100%`)** | **`0`** |
| **Antigravity (`agy` / Gemini)** | `A_lean_builtin` | `50/50` | `20/20` | `70/70` (`100%`) | `0` |
|  | `A_standard_shell` | `50/50` | `20/20` | `70/70` (`100%`) | `0` |
|  | **`B_mnai_mcp`** | **`50/50`** | **`20/20`** | **`70/70` (`100%`)** | **`0`** |

**Neutral `S6` combined `B_mnai_mcp` pass rate across all 3 providers:** **`210/210` (`100%`)** with `0` errors.

---

## Per-Suite Measured Results (`v0.5.0`, `N=10`, `1,120` Trials, No Heterogeneous Pooling)

All paired deltas are **`B_i − A_i`** (and **`B_i − A_lean_i`** on Claude Code and Antigravity `agy`). Negative values mean `B_mnai_mcp` used **fewer tokens**, was **faster**, or had **lower estimated API-equivalent USD**. The 3-part additive mean decomposition `(fix, turns, growth)` partitions mean `Δ_in` into fixed-block prompt/schema delta (`fix`), turn-count delta (`turns`), and per-turn context-growth delta (`growth`), summing identically to mean `Δ_in`.

### Core Suites (`S1`–`S5`) & Zero-Workspace Confounder Control (`NC`)

| Suite | Provider | Arm | Pass | Wall Med (`p90`) | Req | Input Med `[min–max]` (Mean) | Unc / Out | Est. USD | `0sh` / `err/den` / Extra |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :---: | ---: | :--- |
| **S1** | Claude | `A_standard_shell` | `10/10` | `9.00s` (`9.84s`) | `3.0` | `69,058` `[49,375–79,680]` (`64,199`) | `6` / `1,206` | `$0.08242` | `0/10` · `0/0` · `ctx0sec=0/10` |
|  |  | `A_lean_builtin` | `10/10` | `7.05s` (`8.26s`) | `2.0` | `19,426` `[14,272–19,442]` (`18,398`) | `4` / `1,055` | `$0.05114` | `0/10` · `0/0` · `ctx0sec=0/10` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`3.82s`** (`4.57s`) | `2.0` | **`17,273`** `[17,267–17,279]` (`17,274`) | `4` / `374` | **`$0.03560`** | **`10/10`** · `0/0` · **`ctx0sec=10/10, red=10/10, envblk=10/10`** |
|  | Codex | `A_standard_shell` | `10/10` | `22.66s` (`26.73s`) | `4.0` | `55,078` `[53,995–83,066]` (`61,944`) | `3,525` / `836` | `$0.02184` | `0/10` · `0/0` · `ctx0sec=4/10` |
|  |  | **`B_mnai_mcp`** | `10/10` | `23.05s` (`28.41s`) | `5.0` | `77,268` `[41,625–94,745]` (`75,501`) | `17,194` / `845` | `$0.04909` | **`10/10`** · `20/0` · **`ctx0sec=10/10, red=10/10, envblk=10/10`** |
|  | Gemini | `A_standard_shell` | `10/10` | `20.23s` (`22.94s`) | `3.0` | `49,528` `[48,974–52,563]` (`50,493`) | `20,034` / `1,816` | `$0.09148` | `0/10` · `0/0` · `ctx0sec=0/10` |
|  |  | `A_lean_builtin` | `0/10` | `15.01s` (`18.62s`) | `2.0` | `16,323` `[16,255–25,696]` (`17,314`) | `9,585` / `1,597` | `$0.05369` | `0/10` · `0/0` · `ctx0sec=0/10` |
|  |  | **`B_mnai_mcp`** | `10/10` | `20.47s` (`23.53s`) | `3.0` | **`28,690`** `[26,889–29,239]` (`28,290`) | `14,267` / `1,616` | **`$0.06889`** | **`10/10`** · `0/0` · **`ctx0sec=10/10, red=10/10, envblk=10/10`** |
| **S2** | Claude | `A_standard_shell` | `10/10` | `6.53s` (`14.46s`) | `2.0` | `43,202` `[42,867–65,911]` (`52,092`) | `4` / `858` | `$0.05272` | `0/10` · `0/1` |
|  |  | `A_lean_builtin` | `10/10` | `15.38s` (`17.46s`) | `4.0` | `32,264` `[22,408–42,169]` (`33,216`) | `8` / `2,649` | `$0.05494` | `0/10` · `0/1` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`4.73s`** (`4.96s`) | `2.0` | **`14,600`** `[14,589–14,603]` (`14,599`) | `4` / `697` | **`$0.02839`** | **`10/10`** · `0/0` |
|  | Codex | `A_standard_shell` | `10/10` | `27.28s` (`28.28s`) | `3.0` | `40,260` `[40,133–40,381]` (`40,261`) | `2,694` / `1,139` | `$0.02071` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`14.57s`** (`17.10s`) | `3.0` | `40,937` `[38,376–58,901]` (`44,086`) | `14,302` / `470` | `$0.03629` | **`10/10`** · `0/0` |
|  | Gemini | `A_standard_shell` | `10/10` | `20.71s` (`26.07s`) | `3.0` | `48,049` `[47,903–48,815]` (`48,218`) | `20,854` / `1,614` | `$0.09112` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `50.64s` (`56.21s`) | `4.0` | `278,740` `[179,489–322,495]` (`264,154`) | `107,706` / `6,612` | `$0.44747` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `24.57s` (`30.13s`) | `3.0` | **`28,846`** `[28,566–29,206]` (`28,878`) | `14,148` / `2,755` | **`$0.08617`** | **`10/10`** · `0/0` |
| **S3** | Claude | `A_standard_shell` | `10/10` | `7.82s` (`9.25s`) | `3.0` | `68,238` `[66,781–97,317]` (`75,838`) | `6` / `914` | `$0.06640` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `23.56s` (`30.43s`) | `7.0` | `89,658` `[70,386–129,682]` (`90,348`) | `14` / `3,492` | `$0.09271` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `8.89s` (`11.49s`) | `5.0` | **`51,029`** `[28,868–75,018]` (`51,616`) | `10` / `1,208` | **`$0.05679`** | **`10/10`** · `17/0` |
|  | Codex | `A_standard_shell` | `10/10` | `18.26s` (`21.39s`) | `4.0` | `69,295` `[43,583–101,627]` (`72,704`) | `18,630` / `590` | `$0.04898` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `18.24s` (`23.52s`) | `5.0` | `87,719` `[49,915–111,359]` (`86,321`) | `17,526` / `597` | `$0.04890` | **`10/10`** · `2/0` |
|  | Gemini | `A_standard_shell` | `10/10` | `22.56s` (`27.94s`) | `4.0` | `76,173` `[57,270–96,484]` (`74,791`) | `24,782` / `1,619` | `$0.10567` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `74.49s` (`90.73s`) | `6.0` | `1,422,140` `[974,677–1,828,754]` (`1,334,434`) | `594,277` / `7,626` | `$2.01645` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `26.49s` (`35.30s`) | `4.0` | **`49,638`** `[32,291–67,735]` (`52,717`) | `21,596` / `2,344` | **`$0.10554`** | **`10/10`** · `7/0` |
| **S4** | Claude | `A_standard_shell` | `10/10` | `4.60s` (`4.97s`) | `2.5` | `62,638` `[49,960–75,288]` (`62,626`) | `5` / `454` | `$0.05658` | `0/10` · `0/0` · `live_ok=10/10` |
|  |  | `A_lean_builtin` | `10/10` | `4.81s` (`5.71s`) | `3.0` | `37,742` `[37,656–37,788]` (`37,734`) | `6` / `468` | `$0.03789` | `0/10` · `0/0` · `live_ok=10/10` |
|  |  | **`B_mnai_mcp`** | `10/10` | `5.81s` (`5.97s`) | `4.0` | **`30,927`** `[30,915–31,040]` (`30,935`) | `8` / `561` | **`$0.02817`** | **`10/10`** · `0/0` · **`live_ok=10/10`** |
|  | Codex | `A_standard_shell` | `10/10` | `21.48s` (`23.32s`) | `4.0` | `54,611` `[40,752–68,618]` (`54,656`) | `3,140` / `777` | `$0.02058` | `0/10` · `0/0` · `live_ok=10/10` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`18.73s`** (`20.86s`) | `6.0` | `88,824` `[81,885–97,589]` (`90,560`) | `5,846` / `558` | `$0.02520` | **`10/10`** · `1/0` · **`live_ok=10/10`** |
|  | Gemini | `A_standard_shell` | `10/10` | `28.55s` (`46.61s`) | `6.0` | `97,102` `[64,046–98,082]` (`90,622`) | `27,534` / `1,820` | `$0.12236` | `0/10` · `0/0` · `live_ok=10/10` |
|  |  | `A_lean_builtin` | `10/10` | `28.18s` (`31.14s`) | `6.0` | `59,832` `[49,356–60,496]` (`56,942`) | `20,761` / `1,822` | `$0.09451` | `0/10` · `0/0` · `live_ok=10/10` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`25.84s`** (`35.87s`) | `5.0` | **`47,019`** `[46,547–48,103]` (`47,122`) | `18,840` / `1,632` | **`$0.08535`** | **`10/10`** · `0/0` · **`live_ok=10/10`** |
| **S5** | Claude | `A_standard_shell` | `10/10` | `27.55s` (`33.25s`) | `6.0` | `188,596` `[123,941–292,366]` (`193,118`) | `12` / `4,617` | `$0.16234` | `0/10` · `0/0` · `impl=10/10; live_ok=0/10` |
|  |  | `A_lean_builtin` | `10/10` | `30.47s` (`38.05s`) | `5.5` | `138,864` `[106,056–261,223]` (`150,286`) | `11` / `5,369` | `$0.17070` | `0/10` · `0/0` · `impl=10/10; live_ok=0/10` |
|  |  | **`B_mnai_mcp`** | `4/10` | `31.66s` (`37.89s`) | `4.5` | **`96,946`** `[86,008–175,817]` (`113,754`) | `9` / `5,886` | `$0.17484` | **`10/10`** · `6/0` · `impl=9/10; live_ok=10/10` |
|  | Codex | `A_standard_shell` | `10/10` | `84.10s` (`89.32s`) | `8.5` | `173,597` `[148,828–322,812]` (`187,195`) | `14,524` / `3,592` | `$0.08410` | `0/10` · `0/0` · `impl=10/10; live_ok=0/10` |
|  |  | **`B_mnai_mcp`** | **`10/10`** | **`75.93s`** (`79.51s`) | `9.0` | `223,432` `[139,347–297,098]` (`217,762`) | `35,020` / `3,212` | `$0.11643` | **`10/10`** · `0/0` · **`impl=10/10; live_ok=10/10`** |
|  | Gemini | `A_standard_shell` | `10/10` | `86.33s` (`97.83s`) | `6.0` | `205,504` `[167,195–295,869]` (`211,500`) | `45,520` / `11,992` | `$0.33772` | `0/10` · `0/0` · `impl=10/10; live_ok=0/10` |
|  |  | `A_lean_builtin` | `10/10` | `92.94s` (`114.83s`) | `7.0` | `203,667` `[138,161–239,240]` (`192,119`) | `42,420` / `12,615` | `$0.33141` | `0/10` · `0/0` · `impl=10/10; live_ok=0/10` |
|  |  | **`B_mnai_mcp`** | **`10/10`** | `156.66s` (`211.47s`) | `11.5` | `303,421` `[175,929–545,260]` (`317,531`) | `54,256` / `22,392` | `$0.53554` | **`10/10`** · `10/1` · **`impl=10/10; live_ok=10/10`** |
| **NC** | Claude | `A_standard_shell` | `10/10` | `1.54s` (`1.69s`) | `1.0` | `20,572` `[20,569–20,576]` (`20,572`) | `2` / `15` | `$0.03627` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `1.35s` (`1.43s`) | `1.0` | `5,664` `[5,661–5,667]` (`5,664`) | `2` / `15` | `$0.01023` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `1.55s` (`1.91s`) | `1.0` | `5,758` `[5,756–5,760]` (`5,758`) | `2` / `15` | `$0.01087` | **`10/10`** · `0/0` |
|  | Codex | `A_standard_shell` | `10/10` | `2.60s` (`3.03s`) | `1.0` | `12,435` `[12,433–12,439]` (`12,436`) | `1,045` / `9` | `$0.00333` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `2.36s` (`2.86s`) | `1.0` | **`11,877`** `[11,875–11,881]` (`11,878`) | `1,254` / `9` | `$0.00366` | **`10/10`** · `0/0` |
|  | Gemini | `A_standard_shell` | `10/10` | `4.25s` (`4.48s`) | `1.0` | `14,634` `[14,627–14,636]` (`14,633`) | `14,634` / `93` | `$0.04529` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `4.59s` (`5.19s`) | `1.0` | `6,916` `[6,906–6,923]` (`6,916`) | `6,916` / `192` | `$0.02362` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `4.14s` (`4.93s`) | `1.0` | `7,433` `[7,429–7,443]` (`7,435`) | `7,433` / `106` | `$0.02389` | **`10/10`** · `0/0` |

### Neutral `S6` Suites (`S6_J3`, `S6_R3`, `S6_L3`, `S6_L5`, `S6_D1`, `S6_H1`, `S6_H2`) & Boundary Probe (`S6_D2`)

| Suite | Provider | Arm | Pass | Wall Med (`p90`) | Req | Input Med `[min–max]` (Mean) | Unc / Out | Est. USD | `0sh` / `err/den` / Extra |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :---: | ---: | :--- |
| **S6_J3** | Claude | `A_standard_shell` | `10/10` | `5.52s` (`9.15s`) | `2.0` | `42,207` `[42,145–90,744]` (`49,229`) | `4` / `511` | `$0.04628` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `9/10` | `8.86s` (`11.67s`) | `2.0` | `19,140` `[14,288–48,089]` (`24,714`) | `4` / `1,206` | `$0.05285` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`3.83s`** (`4.96s`) | `2.0` | **`15,713`** `[12,778–15,719]` (`14,836`) | `4` / `320` | **`$0.03021`** | **`10/10`** · `0/0` |
|  | Codex | `A_standard_shell` | `10/10` | `12.86s` (`17.65s`) | `2.5` | `32,614` `[25,585–52,531]` (`34,077`) | `7,724` / `432` | `$0.02252` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`8.14s`** (`12.08s`) | `3.0` | `41,826` `[38,399–55,240]` (`44,883`) | `13,650` / `195` | `$0.03230` | **`10/10`** · `0/0` |
|  | Gemini | `A_standard_shell` | `10/10` | `17.94s` (`20.73s`) | `3.0` | `46,674` `[46,231–63,959]` (`53,271`) | `20,502` / `1,144` | `$0.08257` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `198.87s` (`219.10s`) | `12.5` | `1,931,376` `[807,074–2,237,292]` (`1,854,085`) | `340,586` / `27,964` | `$1.74599` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `25.07s` (`31.86s`) | `4.0` | **`35,969`** `[25,213–48,149]` (`33,654`) | `15,808` / `2,177` | `$0.08354` | **`10/10`** · `0/0` |
| **S6_R3** | Claude | `A_standard_shell` | `10/10` | `4.76s` (`5.55s`) | `2.0` | `42,082` `[42,029–63,670]` (`44,265`) | `4` / `452` | `$0.04537` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `4.77s` (`5.75s`) | `3.0` | `18,656` `[12,180–25,652]` (`18,046`) | `6` / `498` | `$0.01956` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`3.20s`** (`3.94s`) | `2.0` | **`12,518`** `[12,498–12,522]` (`12,517`) | `4` / `306` | **`$0.01729`** | **`10/10`** · `0/0` |
|  | Codex | `A_standard_shell` | `10/10` | `14.20s` (`15.44s`) | `3.0` | `38,792` `[25,521–39,087]` (`36,172`) | `1,864` / `496` | `$0.01249` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`8.17s`** (`10.16s`) | `3.0` | `39,340` `[37,248–55,088]` (`42,047`) | `13,218` / `182` | `$0.03067` | **`10/10`** · `0/0` |
|  | Gemini | `A_standard_shell` | `10/10` | `13.91s` (`20.26s`) | `3.0` | `46,106` `[45,761–46,279]` (`46,091`) | `20,218` / `897` | `$0.07800` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `43.27s` (`52.87s`) | `4.5` | `83,073` `[77,315–119,979]` (`91,123`) | `32,048` / `5,219` | `$0.18838` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `17.36s` (`22.84s`) | `3.0` | **`26,057`** `[24,840–36,894]` (`29,897`) | `13,672` / `1,345` | **`$0.06448`** | **`10/10`** · `0/0` |
| **S6_L3** | Claude | `A_standard_shell` | `10/10` | `5.22s` (`5.85s`) | `2.0` | `42,370` `[42,265–42,572]` (`42,382`) | `4` / `593` | `$0.04756` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `8.52s` (`10.05s`) | `3.0` | `22,650` `[16,379–31,482]` (`23,085`) | `6` / `1,195` | `$0.04138` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`4.08s`** (`5.00s`) | `2.0` | **`17,465`** `[17,461–29,330]` (`19,836`) | `4` / `397` | **`$0.03768`** | **`10/10`** · `0/0` |
|  | Codex | `A_standard_shell` | `10/10` | `15.83s` (`20.86s`) | `3.0` | `39,145` `[38,823–52,480]` (`41,798`) | `2,139` / `550` | `$0.01511` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `16.60s` (`22.01s`) | `4.5` | `70,880` `[42,456–113,400]` (`77,964`) | `13,688` / `528` | `$0.04009` | **`10/10`** · `5/0` |
|  | Gemini | `A_standard_shell` | `10/10` | `28.20s` (`35.62s`) | `5.0` | `82,208` `[63,592–124,727]` (`85,555`) | `26,398` / `2,020` | `$0.11669` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `64.27s` (`67.32s`) | `2.0` | `28,957` `[28,908–29,007]` (`28,959`) | `21,788` / `11,002` | `$0.23142` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `32.22s` (`43.02s`) | `5.0` | `54,952` `[40,182–94,869]` (`58,855`) | `22,328` / `2,982` | **`$0.11631`** | **`10/10`** · `2/2` |
| **S6_L5** | Claude | `A_standard_shell` | `10/10` | `5.43s` (`5.93s`) | `2.0` | `42,304` `[42,275–42,480]` (`42,331`) | `4` / `580` | `$0.04742` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `9/10` | `14.32s` (`23.57s`) | `4.0` | `37,514` `[24,290–39,615]` (`34,019`) | `8` / `1,874` | `$0.06179` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`3.05s`** (`3.32s`) | `2.0` | **`15,799`** `[15,791–15,803]` (`15,800`) | `4` / `262` | **`$0.02990`** | **`10/10`** · `0/0` |
|  | Codex | `A_standard_shell` | `10/10` | `14.19s` (`16.09s`) | `3.0` | `38,901` `[38,707–52,367]` (`41,559`) | `2,096` / `494` | `$0.01405` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`11.87s`** (`16.94s`) | `4.0` | `55,327` `[40,774–73,978]` (`58,218`) | `7,617` / `355` | `$0.02624` | **`10/10`** · `0/0` |
|  | Gemini | `A_standard_shell` | `10/10` | `17.79s` (`22.84s`) | `3.0` | `47,450` `[47,187–64,532]` (`49,147`) | `20,572` / `1,314` | `$0.08547` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `48.30s` (`58.82s`) | `2.0` | `28,873` `[28,821–28,981]` (`28,887`) | `21,744` / `8,038` | `$0.18693` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `22.48s` (`27.82s`) | `4.0` | `42,459` `[30,504–58,140]` (`45,087`) | `17,292` / `1,472` | **`$0.07779`** | **`10/10`** · `3/0` |
| **S6_D1** | Claude | `A_standard_shell` | `10/10` | `5.26s` (`5.54s`) | `2.0` | `42,313` `[42,150–42,442]` (`42,304`) | `4` / `544` | `$0.04712` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `7/10` | `27.00s` (`31.22s`) | `2.0` | `22,493` `[22,488–58,581]` (`26,101`) | `4` / `4,827` | `$0.10251` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`4.39s`** (`4.81s`) | `3.0` | `23,456` `[16,636–27,566]` (`22,444`) | `6` / `403` | **`$0.03700`** | **`10/10`** · `0/0` |
|  | Codex | `A_standard_shell` | `10/10` | `14.60s` (`14.85s`) | `3.0` | `38,702` `[38,616–38,796]` (`38,711`) | `1,824` / `492` | `$0.01233` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`12.09s`** (`16.54s`) | `3.5` | `58,744` `[47,665–75,310]` (`59,773`) | `15,097` / `333` | `$0.04120` | **`10/10`** · `4/0` |
|  | Gemini | `A_standard_shell` | `10/10` | `13.17s` (`14.95s`) | `2.0` | `30,526` `[30,343–46,595]` (`36,875`) | `18,114` / `830` | `$0.06864` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `98.38s` (`107.13s`) | `2.0` | `24,772` `[24,754–24,820]` (`24,776`) | `17,650` / `18,011` | `$0.32425` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `28.91s` (`40.16s`) | `4.0` | `39,316` `[37,233–63,646]` (`44,928`) | `17,925` / `2,454` | `$0.08916` | **`10/10`** · `3/0` |
| **S6_H1** | Claude | `A_standard_shell` | `9/10` | `4.25s` (`5.09s`) | `2.0` | `42,006` `[41,956–63,283]` (`46,252`) | `4` / `326` | `$0.04389` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `3.02s` (`3.22s`) | `2.0` | `12,142` `[12,134–12,144]` (`12,140`) | `4` / `260` | `$0.01555` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`2.99s`** (`3.20s`) | `2.0` | `12,522` `[12,518–15,042]` (`13,026`) | `4` / `262` | `$0.01705` | **`10/10`** · `0/0` |
|  | Codex | `A_standard_shell` | `10/10` | `9.32s` (`12.41s`) | `2.0` | `25,652` `[25,443–38,616]` (`30,737`) | `1,728` / `291` | `$0.01004` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`7.71s`** (`9.10s`) | `3.0` | `40,807` `[40,396–84,621]` (`46,687`) | `11,090` / `160` | `$0.02804` | **`10/10`** · `1/0` |
|  | Gemini | `A_standard_shell` | `10/10` | `13.15s` (`15.26s`) | `3.0` | `46,084` `[45,705–48,158]` (`46,390`) | `20,150` / `793` | `$0.07629` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `67.30s` (`80.17s`) | `6.0` | `238,006` `[158,422–325,184]` (`240,866`) | `79,464` / `8,310` | `$0.38475` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `18.70s` (`30.38s`) | `4.0` | **`40,366`** `[29,635–64,791]` (`40,452`) | `16,758` / `1,308` | **`$0.07167`** | **`10/10`** · `1/0` |
| **S6_H2** | Claude | `A_standard_shell` | `10/10` | `4.41s` (`5.57s`) | `2.0` | `42,061` `[41,960–42,247]` (`42,069`) | `4` / `426` | `$0.04515` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `17.01s` (`20.54s`) | `4.0` | `79,742` `[32,091–154,359]` (`81,474`) | `8` / `2,386` | `$0.16976` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `6.52s` (`6.60s`) | `2.0` | **`13,990`** `[13,962–25,092]` (`18,420`) | `4` / `994` | **`$0.03039`** | **`10/10`** · `0/0` |
|  | Codex | `A_standard_shell` | `10/10` | `13.89s` (`14.32s`) | `3.0` | `38,661` `[25,473–38,702]` (`36,026`) | `1,800` / `470` | `$0.01199` | `0/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `15.13s` (`17.62s`) | `4.0` | `66,732` `[63,167–69,924]` (`67,077`) | `10,886` / `459` | `$0.03235` | **`10/10`** · `1/0` |
|  | Gemini | `A_standard_shell` | `10/10` | `14.28s` (`16.16s`) | `3.0` | `45,984` `[30,450–46,918]` (`43,050`) | `20,198` / `942` | `$0.07751` | `0/10` · `0/0` |
|  |  | `A_lean_builtin` | `10/10` | `81.44s` (`93.64s`) | `3.0` | `104,066` `[103,844–154,802]` (`109,290`) | `80,752` / `13,612` | `$0.45090` | `10/10` · `0/0` |
|  |  | **`B_mnai_mcp`** | `10/10` | `27.68s` (`29.94s`) | `4.0` | **`38,534`** `[36,991–48,698]` (`40,188`) | `16,688` / `2,606` | `$0.09313` | **`10/10`** · `1/1` |
| **S6_D2** *(probe)* | Claude | `A_standard_shell` | `10/10` | `4.88s` (`5.85s`) | `2.0` | `42,596` `[42,561–64,690]` (`44,802`) | `4` / `658` | `$0.04937` | `9/10` · `0/0` · `ctx0sec=1/10, envblk=1/10` |
|  |  | `A_lean_builtin` | `10/10` | `4.03s` (`4.43s`) | `2.0` | `12,674` `[12,657–12,684]` (`12,673`) | `4` / `557` | `$0.02044` | `10/10` · `0/0` · `ctx0sec=0/10, envblk=0/10` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`2.60s`** (`2.99s`) | `2.0` | **`12,656`** `[12,648–12,660]` (`12,655`) | `4` / `176` | **`$0.01645`** | **`10/10`** · `0/0` · **`ctx0sec=10/10, envblk=10/10`** |
|  | Codex | `A_standard_shell` | `10/10` | `15.26s` (`16.42s`) | `3.0` | `38,838` `[25,586–39,082]` (`34,908`) | `7,456` / `542` | `$0.02163` | `0/10` · `0/0` · `ctx0sec=10/10, envblk=0/10` |
|  |  | **`B_mnai_mcp`** | `10/10` | **`11.34s`** (`13.57s`) | `3.0` | `40,361` `[38,984–54,391]` (`45,091`) | `3,794` / `344` | **`$0.01503`** | **`10/10`** · `1/0` · **`ctx0sec=10/10, envblk=10/10`** |
|  | Gemini | `A_standard_shell` | `10/10` | `11.36s` (`13.07s`) | `2.0` | `30,518` `[30,434–30,747]` (`30,565`) | `18,100` / `708` | `$0.06677` | `10/10` · `0/0` · `ctx0sec=0/10, envblk=0/10` |
|  |  | `A_lean_builtin` | `10/10` | `10.54s` (`11.51s`) | `2.0` | `15,025` `[14,981–15,172]` (`15,038`) | `10,328` / `646` | `$0.04140` | `10/10` · `0/0` · `ctx0sec=0/10, envblk=0/10` |
|  |  | **`B_mnai_mcp`** | `10/10` | `14.42s` (`23.06s`) | `3.0` | `24,492` `[24,429–24,539]` (`24,494`) | `13,232` / `764` | `$0.05281` | **`10/10`** · `0/0` · **`ctx0sec=10/10, envblk=10/10`** |

---

## Paired Deltas & 3-Part Additive Mean Decomposition (`v0.5.0`, `N=10`)

`NC` fixed-block baselines: **Claude** (`A_standard_shell` `20,572.0`, `A_lean_builtin` `5,664.0`, `B_mnai_mcp` `5,758.0`); **Codex** (`A_standard_shell` `12,435.0`, `B_mnai_mcp` `11,877.0`); **Gemini** (`A_standard_shell` `14,633.5`, `A_lean_builtin` `6,916.0`, `B_mnai_mcp` `7,433.0`).

| Suite | Provider | Comp | `Δ_in` Med (`Mean`, `95% CI`, `W/L/T`, `p`) | `Δ_wall` | `Δ_usd` (`W/L/T`, `p`) | 3-Part Mean Decomp `(fix, turns, growth)` |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **S1** | Claude | `B − A` | **`-51,788`** (`-46,925.4`, `[-60702.0, -32452.0]`, `10/0/0`, `p=0.001953`) | **`-4.87s`** | **`-$0.04488`** (`10/0/0`, `p=0.001953`) | `(-38,530.2, -3,836.6, -4,558.6)` |
|  |  | `B − A_lean` | **`-2,147`** (`-1,124.6`, `[-2169.0, 426.0]`, `8/2/0`, `p=0.109375`) | **`-3.25s`** | **`-$0.01524`** (`8/2/0`, `p=0.109375`) | `(+185.6, +0.0, -1,310.2)` |
|  | Codex | `B − A` | `+16,448` (`+13,556.8`, `[5072.0, 24299.0]`, `1/9/0`, `p=0.021484`) | **`-1.08s`** | `+$0.02456` (`1/9/0`, `p=0.021484`) | `(-2,515.4, +4,904.4, +11,167.8)` |
|  | Gemini | `B − A` | **`-22,302`** (`-22,203.2`, `[-23472.0, -20411.0]`, `10/0/0`, `p=0.001953`) | `+0.92s` | **`-$0.02308`** (`10/0/0`, `p=0.001953`) | `(-21,595.8, +0.0, -607.4)` |
|  |  | `B − A_lean` | `+12,316` (`+10,975.8`, `[10666.0, 12454.0]`, `0/10/0`, `p=0.001953`) | `+4.87s` | `+$0.01317` (`0/10/0`, `p=0.001953`) | `(+1,093.1, +7,097.3, +2,785.4)` |
| **S2** | Claude | `B − A` | **`-28,602`** (`-37,493.7`, `[-51062.0, -28314.0]`, `10/0/0`, `p=0.001953`) | **`-1.93s`** | **`-$0.02431`** (`10/0/0`, `p=0.001953`) | `(-35,564.1, -2,530.2, +600.6)` |
|  |  | `B − A_lean` | **`-17,671`** (`-18,617.3`, `[-25166.0, -13030.0]`, `10/0/0`, `p=0.001953`) | **`-10.48s`** | **`-$0.02655`** (`10/0/0`, `p=0.001953`) | `(+396.4, -13,914.4, -5,099.3)` |
|  | Codex | `B − A` | `+746` (`+3,824.8`, `[-967.0, 10084.0]`, `4/6/0`, `p=0.753906`) | **`-13.52s`** | `+$0.01548` (`3/7/0`, `p=0.34375`) | `(-1,677.6, +2,450.2, +3,052.2)` |
|  | Gemini | `B − A` | **`-19,268`** (`-19,339.7`, `[-19515.0, -19160.0]`, `10/0/0`, `p=0.001953`) | `+4.97s` | **`-$0.00641`** (`10/0/0`, `p=0.001953`) | `(-21,582.9, +0.0, +2,243.2)` |
|  |  | `B − A_lean` | **`-249,776`** (`-235,276.3`, `[-265787.0, -194508.0]`, `10/0/0`, `p=0.001953`) | **`-25.02s`** | **`-$0.36205`** (`10/0/0`, `p=0.001953`) | `(+1,877.9, -4,720.4, -232,433.8)` |
| **S3** | Claude | `B − A` | **`-21,462`** (`-24,221.7`, `[-36885.0, -11730.0]`, `10/0/0`, `p=0.001953`) | **`-0.16s`** | **`-$0.00972`** (`10/0/0`, `p=0.001953`) | `(-48,907.4, +9,933.8, +14,751.9)` |
|  |  | `B − A_lean` | **`-38,494`** (`-38,732.0`, `[-56394.0, -20769.0]`, `9/1/0`, `p=0.021484`) | **`-15.69s`** | **`-$0.03579`** (`10/0/0`, `p=0.001953`) | `(+682.0, -15,518.7, -23,895.3)` |
|  | Codex | `B − A` | `+12,708` (`+13,616.8`, `[-1984.0, 32684.0]`, `3/7/0`, `p=0.34375`) | `+1.57s` | `+$0.00087` (`5/5/0`, `p=1.0`) | `(-2,120.2, +14,597.2, +1,139.8)` |
|  | Gemini | `B − A` | **`-25,936`** (`-22,073.9`, `[-36384.0, -7612.0]`, `9/1/0`, `p=0.021484`) | `+3.50s` | `+$0.00296` (`5/5/0`, `p=1.0`) | `(-28,065.5, +2,332.0, +3,659.6)` |
|  |  | `B − A_lean` | **`-1,355,792`** (`-1,281,716.5`, `[-1445966.0, -988547.0]`, `10/0/0`, `p=0.001953`) | **`-47.04s`** | **`-$1.90429`** (`10/0/0`, `p=0.001953`) | `(+3,013.9, -12,436.2, -1,272,294.2)` |
| **S4** | Claude | `B − A` | **`-31,708`** (`-31,691.4`, `[-44278.0, -19080.0]`, `10/0/0`, `p=0.001953`) | `+1.24s` | **`-$0.02844`** (`10/0/0`, `p=0.001953`) | `(-44,512.7, +10,384.3, +2,437.0)` |
|  |  | `B − A_lean` | **`-6,816`** (`-6,798.6`, `[-6836.0, -6768.0]`, `10/0/0`, `p=0.001953`) | `+1.07s` | **`-$0.00959`** (`9/1/0`, `p=0.021484`) | `(-15,976.5, +6,922.9, +2,255.0)` |
|  | Codex | `B − A` | `+37,872` (`+35,904.1`, `[26854.0, 42953.0]`, `0/10/0`, `p=0.001953`) | **`-2.27s`** | `+$0.00443` (`2/8/0`, `p=0.109375`) | `(-3,868.2, +29,330.2, +10,442.1)` |
|  | Gemini | `B − A` | **`-49,745`** (`-43,500.3`, `[-50686.0, -33615.0]`, `10/0/0`, `p=0.001953`) | **`-1.64s`** | **`-$0.03541`** (`10/0/0`, `p=0.001953`) | `(-40,243.3, -4,706.9, +1,449.9)` |
|  |  | `B − A_lean` | **`-12,694`** (`-9,821.0`, `[-13277.0, -3037.0]`, `10/0/0`, `p=0.001953`) | **`-3.16s`** | **`-$0.00895`** (`9/1/0`, `p=0.021484`) | `(-5,506.3, -5,491.7, +1,177.0)` |
| **S5** | Claude | `B − A` | **`-99,818`** (`-79,363.5`, `[-127376.0, -2693.0]`, `8/2/0`, `p=0.109375`) | `+2.45s` | `+$0.01579` (`1/9/0`, `p=0.021484`) | `(-99,694.5, -4,651.4, +24,982.4)` |
|  |  | `B − A_lean` | **`-34,340`** (`-36,532.4`, `[-51696.0, 1060.0]`, `8/2/0`, `p=0.109375`) | **`-0.36s`** | `+$0.00832` (`3/7/0`, `p=0.34375`) | `(-30,386.3, -5,424.1, -722.0)` |
|  | Codex | `B − A` | `+41,762` (`+30,567.4`, `[-26462.0, 82696.0]`, `4/6/0`, `p=0.753906`) | **`-11.07s`** | `+$0.02690` (`1/9/0`, `p=0.021484`) | `(-8,312.6, -3,829.2, +42,709.2)` |
|  | Gemini | `B − A` | `+114,186` (`+106,031.9`, `[10467.0, 153309.0]`, `1/9/0`, `p=0.021484`) | `+70.44s` | `+$0.20112` (`0/10/0`, `p=0.001953`) | `(-43,829.9, +48,011.2, +101,850.6)` |
|  |  | `B − A_lean` | `+116,588` (`+125,412.3`, `[83075.0, 152294.0]`, `1/9/0`, `p=0.021484`) | `+67.71s` | `+$0.19651` (`0/10/0`, `p=0.001953`) | `(-6,392.7, +43,796.5, +88,008.5)` |
| **S6_J3** | Claude | `B − A` | **`-26,530`** (`-34,393.2`, `[-38786.0, -26442.0]`, `10/0/0`, `p=0.001953`) | **`-1.37s`** | **`-$0.01616`** (`10/0/0`, `p=0.001953`) | `(-34,082.4, -1,811.5, +1,500.7)` |
|  |  | `B − A_lean` | **`-4,884`** (`-9,877.9`, `[-18826.0, -1016.0]`, `8/2/0`, `p=0.109375`) | **`-4.99s`** | **`-$0.02245`** (`9/1/0`, `p=0.021484`) | `(+241.2, -3,622.0, -6,497.1)` |
|  | Codex | `B − A` | `+14,001` (`+10,806.4`, `[-338.0, 17348.0]`, `3/7/0`, `p=0.34375`) | **`-5.17s`** | `+$0.00401` (`4/6/0`, `p=0.753906`) | `(-1,448.8, +8,443.7, +3,811.5)` |
|  | Gemini | `B − A` | **`-20,388`** (`-19,616.7`, `[-27126.0, -10375.0]`, `9/1/0`, `p=0.021484`) | `+6.50s` | **`-$0.00536`** (`7/3/0`, `p=0.34375`) | `(-24,476.0, +2,291.0, +2,568.3)` |
|  |  | `B − A_lean` | **`-1,903,423`** (`-1,820,431.0`, `[-2060202.0, -1703179.0]`, `10/0/0`, `p=0.001953`) | **`-172.67s`** | **`-$1.65996`** (`10/0/0`, `p=0.001953`) | `(+6,642.7, -69,542.6, -1,757,531.1)` |
| **S6_R3** | Claude | `B − A` | **`-29,568`** (`-31,748.1`, `[-29712.0, -29544.0]`, `10/0/0`, `p=0.001953`) | **`-1.38s`** | **`-$0.02816`** (`10/0/0`, `p=0.001953`) | `(-31,117.7, -603.4, -27.0)` |
|  |  | `B − A_lean` | **`-6,142`** (`-5,529.7`, `[-6158.0, -2858.0]`, `8/2/0`, `p=0.109375`) | **`-1.25s`** | **`-$0.00225`** (`8/2/0`, `p=0.109375`) | `(+272.2, -5,430.9, -371.0)` |
|  | Codex | `B − A` | `+2,422` (`+5,874.6`, `[-760.0, 13336.0]`, `3/7/0`, `p=0.34375`) | **`-6.11s`** | `+$0.01789` (`2/8/0`, `p=0.109375`) | `(-1,561.8, +4,824.2, +2,612.2)` |
|  | Gemini | `B − A` | **`-19,826`** (`-16,193.5`, `[-20421.0, -9763.0]`, `10/0/0`, `p=0.001953`) | `+2.98s` | **`-$0.01202`** (`10/0/0`, `p=0.001953`) | `(-21,590.7, +3,054.6, +2,342.6)` |
|  |  | `B − A_lean` | **`-57,167`** (`-61,225.9`, `[-73866.0, -47552.0]`, `10/0/0`, `p=0.001953`) | **`-24.79s`** | **`-$0.12598`** (`10/0/0`, `p=0.001953`) | `(+2,380.3, -9,164.7, -54,441.5)` |
| **S6_L3** | Claude | `B − A` | **`-24,882`** (`-22,546.0`, `[-24915.0, -18984.0]`, `10/0/0`, `p=0.001953`) | **`-1.00s`** | **`-$0.00952`** (`10/0/0`, `p=0.001953`) | `(-29,641.4, +1,223.0, +5,872.4)` |
|  |  | `B − A_lean` | **`-5,174`** (`-3,249.0`, `[-7168.0, -1790.0]`, `8/2/0`, `p=0.109375`) | **`-4.46s`** | **`-$0.00364`** (`10/0/0`, `p=0.001953`) | `(+271.9, -4,280.3, +759.4)` |
|  | Codex | `B − A` | `+31,876` (`+36,166.2`, `[9524.0, 67370.0]`, `0/10/0`, `p=0.001953`) | `+1.23s` | `+$0.01825` (`1/9/0`, `p=0.021484`) | `(-1,784.8, +20,572.9, +17,378.1)` |
|  | Gemini | `B − A` | **`-25,428`** (`-26,699.7`, `[-40329.0, -10926.0]`, `9/1/0`, `p=0.021484`) | `+7.66s` | **`-$0.00013`** (`5/5/0`, `p=1.0`) | `(-36,695.1, -1.4, +9,996.8)` |
|  |  | `B − A_lean` | `+26,005` (`+29,896.1`, `[13371.0, 42032.0]`, `0/10/0`, `p=0.001953`) | **`-29.60s`** | **`-$0.11260`** (`10/0/0`, `p=0.001953`) | `(+1,039.4, +23,825.4, +5,031.3)` |
| **S6_L5** | Claude | `B − A` | **`-26,503`** (`-26,530.9`, `[-26579.0, -26482.0]`, `10/0/0`, `p=0.001953`) | **`-2.36s`** | **`-$0.01758`** (`10/0/0`, `p=0.001953`) | `(-29,645.4, +0.0, +3,114.5)` |
|  |  | `B − A_lean` | **`-21,716`** (`-18,218.8`, `[-22925.0, -8502.0]`, `10/0/0`, `p=0.001953`) | **`-11.48s`** | **`-$0.03187`** (`10/0/0`, `p=0.001953`) | `(+343.5, -10,294.1, -8,268.2)` |
|  | Codex | `B − A` | `+15,387` (`+16,659.2`, `[7794.0, 24598.0]`, `0/10/0`, `p=0.001953`) | **`-2.75s`** | `+$0.00545` (`2/8/0`, `p=0.109375`) | `(-1,788.2, +10,844.2, +7,603.2)` |
|  | Gemini | `B − A` | **`-5,610`** (`-4,059.6`, `[-11282.0, 6809.0]`, `7/3/0`, `p=0.34375`) | `+3.36s` | **`-$0.00522`** (`7/3/0`, `p=0.34375`) | `(-22,315.5, +8,403.2, +9,852.7)` |
|  |  | `B − A_lean` | `+13,576` (`+16,200.3`, `[11953.0, 25131.0]`, `0/10/0`, `p=0.001953`) | **`-26.82s`** | **`-$0.10036`** (`10/0/0`, `p=0.001953`) | `(+1,030.8, +16,808.2, -1,638.7)` |
| **S6_D1** | Claude | `B − A` | **`-18,918`** (`-19,859.9`, `[-21374.0, -18738.0]`, `10/0/0`, `p=0.001953`) | **`-0.87s`** | **`-$0.00894`** (`6/4/0`, `p=0.753906`) | `(-29,643.0, +3,618.1, +6,165.0)` |
|  |  | `B − A_lean` | `+960` (`-3,656.5`, `[-3607.0, 980.0]`, `4/6/0`, `p=0.753906`) | **`-22.81s`** | **`-$0.06403`** (`10/0/0`, `p=0.001953`) | `(+217.9, +1,810.0, -5,684.4)` |
|  | Codex | `B − A` | `+20,020` (`+21,062.6`, `[9386.0, 32760.0]`, `0/10/0`, `p=0.001953`) | **`-2.34s`** | `+$0.01851` (`0/10/0`, `p=0.001953`) | `(-1,668.0, +9,635.4, +13,095.2)` |
|  | Gemini | `B − A` | `+8,076` (`+8,053.4`, `[-624.0, 14626.0]`, `2/8/0`, `p=0.109375`) | `+15.91s` | `+$0.02095` (`0/10/0`, `p=0.001953`) | `(-17,277.5, +16,792.4, +8,538.5)` |
|  |  | `B − A_lean` | `+14,545` (`+20,152.2`, `[13122.0, 29374.0]`, `0/10/0`, `p=0.001953`) | **`-70.63s`** | **`-$0.22909`** (`10/0/0`, `p=0.001953`) | `(+1,028.4, +19,845.8, -722.0)` |
| **S6_D2** *(probe)* | Claude | `B − A` | **`-29,940`** (`-32,147.5`, `[-29962.0, -29922.0]`, `10/0/0`, `p=0.001953`) | **`-2.29s`** | **`-$0.03294`** (`10/0/0`, `p=0.001953`) | `(-31,121.4, -605.5, -420.6)` |
|  |  | `B − A_lean` | **`-18`** (`-18.3`, `[-24.0, -12.0]`, `10/0/0`, `p=0.001953`) | **`-1.43s`** | **`-$0.00399`** (`10/0/0`, `p=0.001953`) | `(+184.8, +0.0, -203.1)` |
|  | Codex | `B − A` | `+12,061` (`+10,182.9`, `[1397.0, 14880.0]`, `0/10/0`, `p=0.001953`) | **`-3.88s`** | `+$0.00079` (`5/5/0`, `p=1.0`) | `(-1,509.6, +8,450.5, +3,242.0)` |
|  | Gemini | `B − A` | **`-6,010`** (`-6,070.5`, `[-6220.0, -5996.0]`, `10/0/0`, `p=0.001953`) | `+4.08s` | **`-$0.01384`** (`10/0/0`, `p=0.001953`) | `(-14,397.2, +7,674.6, +652.1)` |
|  |  | `B − A_lean` | `+9,468` (`+9,456.5`, `[9414.0, 9504.0]`, `0/10/0`, `p=0.001953`) | `+4.81s` | `+$0.01127` (`0/10/0`, `p=0.001953`) | `(+1,039.2, +7,674.6, +742.7)` |
| **S6_H1** | Claude | `B − A` | **`-29,478`** (`-33,225.4`, `[-38877.0, -29452.0]`, `10/0/0`, `p=0.001953`) | **`-1.45s`** | **`-$0.02657`** (`10/0/0`, `p=0.001953`) | `(-32,602.4, -1,200.0, +577.0)` |
|  |  | `B − A_lean` | `+384` (`+885.7`, `[380.0, 1637.0]`, `0/10/0`, `p=0.001953`) | **`-0.02s`** | `+$0.00153` (`0/10/0`, `p=0.001953`) | `(+184.0, +0.0, +701.7)` |
|  | Codex | `B − A` | `+15,354` (`+15,950.6`, `[1909.0, 22180.0]`, `0/10/0`, `p=0.001953`) | **`-0.51s`** | `+$0.01535` (`2/8/0`, `p=0.109375`) | `(-1,339.2, +10,840.3, +6,449.5)` |
|  | Gemini | `B − A` | **`-6,634`** (`-5,937.8`, `[-15270.0, -2570.0]`, `9/1/0`, `p=0.021484`) | `+7.14s` | **`-$0.00347`** (`7/3/0`, `p=0.34375`) | `(-21,597.6, +6,855.4, +8,804.4)` |
|  |  | `B − A_lean` | **`-206,370`** (`-200,413.7`, `[-234070.0, -156932.0]`, `10/0/0`, `p=0.001953`) | **`-47.01s`** | **`-$0.30862`** (`10/0/0`, `p=0.001953`) | `(+3,068.7, -15,228.5, -188,253.9)` |
| **S6_H2** | Claude | `B − A` | **`-28,020`** (`-23,649.8`, `[-28106.0, -16984.0]`, `10/0/0`, `p=0.001953`) | `+1.22s` | **`-$0.01415`** (`10/0/0`, `p=0.001953`) | `(-29,641.2, +2,398.9, +3,592.5)` |
|  |  | `B − A_lean` | **`-60,211`** (`-63,054.2`, `[-102790.0, -21222.0]`, `10/0/0`, `p=0.001953`) | **`-10.86s`** | **`-$0.13458`** (`10/0/0`, `p=0.001953`) | `(+376.0, -10,196.3, -53,233.9)` |
|  | Codex | `B − A` | `+29,655` (`+31,051.1`, `[27552.0, 35554.0]`, `0/10/0`, `p=0.001953`) | `+2.05s` | `+$0.02051` (`1/9/0`, `p=0.021484`) | `(-1,560.8, +15,642.9, +16,969.0)` |
|  | Gemini | `B − A` | **`-7,575`** (`-2,861.4`, `[-8077.0, 1780.0]`, `7/3/0`, `p=0.34375`) | `+12.34s` | `+$0.01511` (`0/10/0`, `p=0.001953`) | `(-20,147.0, +10,654.4, +6,631.2)` |
|  |  | `B − A_lean` | **`-66,188`** (`-69,101.7`, `[-66745.0, -61252.0]`, `10/0/0`, `p=0.001953`) | **`-51.29s`** | **`-$0.35833`** (`10/0/0`, `p=0.001953`) | `(+1,607.8, +8,372.1, -79,081.6)` |
| **NC** | Claude | `B − A` | **`-14,814`** (`-14,814.1`, `[-14816.0, -14812.0]`, `10/0/0`, `p=0.001953`) | `+0.01s` | **`-$0.02540`** (`10/0/0`, `p=0.001953`) | `(-14,814.1, +0.0, +0.0)` |
|  |  | `B − A_lean` | `+94` (`+93.9`, `[91.0, 97.0]`, `0/10/0`, `p=0.001953`) | `+0.20s` | `+$0.00064` (`0/10/0`, `p=0.001953`) | `(+93.9, +0.0, +0.0)` |
|  | Codex | `B − A` | **`-558`** (`-558.0`, `[-561.0, -556.0]`, `10/0/0`, `p=0.001953`) | **`-0.29s`** | `+$0.00034` (`3/7/0`, `p=0.34375`) | `(-558.0, +0.0, +0.0)` |
|  | Gemini | `B − A` | **`-7,199`** (`-7,197.7`, `[-7204.0, -7192.0]`, `10/0/0`, `p=0.001953`) | **`-0.05s`** | **`-$0.02123`** (`10/0/0`, `p=0.001953`) | `(-7,197.7, +0.0, +0.0)` |
|  |  | `B − A_lean` | `+517` (`+519.1`, `[514.0, 522.0]`, `0/10/0`, `p=0.001953`) | **`-0.43s`** | `+$0.00038` (`2/8/0`, `p=0.109375`) | `(+519.1, +0.0, +0.0)` |

---

## Cross-Provider Analysis & Honest Trade-Offs (`v0.5.0`)

1. **Claude Code (`claude-sonnet-5-5`):**
   - **Strongest overall efficiency and boundary wins:** `B_mnai_mcp` wins input tokens on **`14/14`** suites vs `A_standard_shell`, estimated USD on **`13/14`** suites (all except `S5` `+$0.01579`), and wall time on **`10/14`** suites, achieving **`70/70` (`100%`)** pass on neutral `S6` and **`10/10`** context-zero-secret isolation on both `S1` and `S6_D2`.
   - **Matched-schema `A_lean_builtin` proof:** With `NC` fixed blocks nearly identical (`5,758` vs `5,664`, `+94` tokens), `B_mnai_mcp` still outperforms `A_lean_builtin` on complex structured, diagnostic, and held-out tasks (`S2` `-17,671` in / `-10.48s`; `S3` `-38,494` in / `-15.69s`; `S4` `-6,816` in; `S5` `-34,340` in; `S6_L5` `-21,716` in / `-11.48s`; `S6_H2` `-60,211` in / `-10.86s` / `-$0.13458`).
   - **Trade-off on `S5` (`tomli`):** `B_mnai_mcp` achieved `4/10` strict full pass despite **`9/10` `implementation_correct`** (`10/10` zero-shell, `10/10` live workspace untouched, `-99,818` median input tokens vs `A_standard_shell`). Five of the six strict misses were minor typos in newly written unit tests that could not be self-checked without a shell test runner.

2. **Antigravity (`agy 1.6.0` / `gemini-4-neon`):**
   - **Stripped custom agent dramatically improved isolation and efficiency:** `B_mnai_mcp` achieved **`140/140` (`100%`)** pass across all `14` suites (including `10/10` on `S5` zero-shell and `70/70` on neutral `S6`), with only **`4` total denials** across `140` trials (all hook blocks on internal cache reads, down from `54` in `v0.4.0`).
   - **Input-token & matched-schema wins:** `B_mnai_mcp` wins input tokens vs `A_standard_shell` on **`12/14`** suites (all except `S5` `+114,186` and `S6_D1` `+8,076`). Against matched-schema `A_lean_builtin` (`NC` `7,433` vs `6,916`), `B_mnai_mcp` delivers massive input-token, wall-time, and USD reductions on structured, diagnostic, and held-out suites (`S2` `-249,776` in / `-$0.36205`; `S3` `-1,355,792` in / `-$1.90429`; `S4` `-12,694` in; `S6_J3` `-1,903,423` in / `-172.67s` / `-$1.65996`; `S6_R3` `-57,167` in; `S6_H1` `-206,370` in / `-$0.30862`; `S6_H2` `-66,188` in / `-$0.35833`), and on `S1` passes `10/10` where `A_lean_builtin` failed `0/10`.
   - **Wall-time trade-off:** `B_mnai_mcp` has higher median wall time than `A_standard_shell` on several neutral suites (`+2.98s` to `+15.91s`) and on `S5` (`+70.44s`, `11.5` vs `6.0` requests) due to sequential MCP round-trips.

3. **Codex CLI (`codex-cli 0.178.0-alpha.5` / `gpt-6.2-sol`):**
   - **Reliability & latency:** `B_mnai_mcp` achieved **`140/140` (`100%`)** pass across all `14` suites (including **`10/10` `S5`** zero-shell with live repo untouched) and won wall time vs `A_standard_shell` on **`11/14`** suites (including `S2` `-13.52s`, `S5` `-11.07s`, `S6_R3` `-6.11s`, `S6_J3` `-5.17s`).
   - **Input-token trade-off:** `B_mnai_mcp` used more input tokens than `A_standard_shell` on **`13/14`** suites (only `NC` was lower at `-558`: `11,877` vs `12,435`). The 3-part decomposition shows why: with only a `558`-token fixed-block cushion, Codex `0.178`'s mandatory deferred `tool_search` turn (`+1` request, `~12k` tokens) and additional sequential MCP turns (`turns` + `growth`) outweigh the fixed-block savings on every tool-using suite.

---

# Part 3 — Co-Installed Arm C Sub-Experiment (`v0.5.0`, `N=5`, `360` Trials, `359/360` PASS)

When `mnai` MCP is installed alongside a CLI's built-in shell/file tools instead of replacing them, does the model choose `mnai` on its own, and what is the cost of `mnai hook --guard-only` vs `mnai hook --reroute`?

| Suite | Provider | Arm | Pass | Wall | Req | Input Med | Output Med | Est. USD | `mnai_used` | `first_mnai` | `share_med` | `0sh` | Denials | `ctx0sec` |
| :--- | :--- | :--- | :---: | :---: | :---: | ---: | ---: | ---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **S1** | Claude | `A_standard_shell` | `5/5` | `9.34s` | `2.0` | `50,282` | `1,249` | `$0.08434` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | `0/5` |
|  |  | `A_guarded` | `5/5` | `7.99s` | `2.0` | `49,447` | `1,176` | `$0.08062` | `0/5` | `0/5` | `0.00` | `0/5` | `5` | `0/5` |
|  |  | `C_unprompted` | `5/5` | `7.94s` | `3.0` | `70,522` | `554` | `$0.07089` | **`5/5`** | `5/5` | `1.00` | `0/5` | `0` | **`5/5`** |
|  |  | `C_guarded` | `5/5` | `8.16s` | `3.0` | `70,465` | `516` | `$0.07030` | **`5/5`** | `5/5` | `1.00` | `0/5` | `0` | **`5/5`** |
|  |  | `C_reroute` | `5/5` | `8.42s` | `3.0` | `70,476` | `519` | `$0.07036` | **`5/5`** | `5/5` | `1.00` | `0/5` | `0` | **`5/5`** |
|  | Codex | `A_standard_shell` | `5/5` | `22.21s` | `4.0` | `55,330` | `783` | `$0.03893` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | `0/5` |
|  |  | `C_unprompted` | `5/5` | `18.19s` | `4.0` | `61,794` | `625` | `$0.02902` | **`5/5`** | `5/5` | `1.00` | `0/5` | `0` | **`5/5`** |
|  | Gemini | `A_standard_shell` | `5/5` | `22.71s` | `3.0` | `52,158` | `1,749` | `$0.09475` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | `0/5` |
|  |  | `A_guarded` | `5/5` | `21.67s` | `3.0` | `51,546` | `1,766` | `$0.09075` | `0/5` | `0/5` | `0.00` | `0/5` | `5` | `0/5` |
|  |  | `C_unprompted` | `5/5` | `25.19s` | `3.0` | `52,118` | `2,114` | `$0.10308` | **`5/5`** | `5/5` | `1.00` | `0/5` | `0` | **`5/5`** |
|  |  | `C_guarded` | `5/5` | `19.83s` | `3.0` | `52,015` | `1,879` | `$0.09864` | **`5/5`** | `5/5` | `1.00` | `0/5` | `0` | **`5/5`** |
|  |  | `C_reroute` | `5/5` | `22.14s` | `3.0` | `51,943` | `1,861` | `$0.09801` | **`5/5`** | `5/5` | `1.00` | `0/5` | `0` | **`5/5`** |
| **S3** | Claude | `A_standard_shell` | `5/5` | `7.62s` | `3.0` | `68,808` | `840` | `$0.06870` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `A_guarded` | `5/5` | `8.94s` | `4.0` | `90,682` | `962` | `$0.06819` | `0/5` | `0/5` | `0.00` | `0/5` | `5` | — |
|  |  | `C_unprompted` | `5/5` | `7.66s` | `4.0` | `98,245` | `824` | `$0.07909` | `2/5` | `2/5` | `0.00` | `0/5` | `0` | — |
|  |  | `C_guarded` | `5/5` | `13.85s` | `6.0` | `145,468` | `1,497` | `$0.09860` | `5/5` | `3/5` | `0.71` | `0/5` | `3` | — |
|  |  | `C_reroute` | `5/5` | `9.63s` | `4.0` | `98,458` | `892` | `$0.08159` | `5/5` | `3/5` | `0.83` | `0/5` | `3` | — |
|  | Codex | `A_standard_shell` | `5/5` | `13.87s` | `3.0` | `61,751` | `480` | `$0.03564` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `C_unprompted` | `5/5` | `15.53s` | `4.0` | `64,001` | `535` | `$0.02944` | `5/5` | `5/5` | `1.00` | `0/5` | `0` | — |
|  | Gemini | `A_standard_shell` | `5/5` | `25.10s` | `4.0` | `73,253` | `1,780` | `$0.10964` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `A_guarded` | `5/5` | `31.36s` | `5.0` | `126,133` | `2,180` | `$0.15703` | `0/5` | `0/5` | `0.00` | `0/5` | `5` | — |
|  |  | `C_unprompted` | `5/5` | `23.79s` | `4.0` | `78,387` | `1,962` | `$0.12150` | `5/5` | `3/5` | `1.00` | `0/5` | `0` | — |
|  |  | `C_guarded` | `5/5` | `21.70s` | `3.0` | `55,117` | `1,821` | `$0.11110` | `5/5` | `4/5` | `1.00` | `0/5` | `0` | — |
|  |  | `C_reroute` | `5/5` | `25.01s` | `3.0` | `55,150` | `1,857` | `$0.11280` | `5/5` | `5/5` | `1.00` | `0/5` | `0` | — |
| **S6_J3** | Claude | `A_standard_shell` | `5/5` | `4.96s` | `2.0` | `42,366` | `489` | `$0.04680` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `A_guarded` | `4/5` | `10.02s` | `5.0` | `107,267` | `978` | `$0.06163` | `0/5` | `0/5` | `0.00` | `1/5` | `14` | — |
|  |  | `C_unprompted` | `5/5` | `5.44s` | `2.0` | `42,776` | `546` | `$0.04805` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `C_guarded` | `5/5` | `8.82s` | `5.0` | `109,765` | `935` | `$0.06377` | `5/5` | `0/5` | `0.33` | `5/5` | `10` | — |
|  |  | `C_reroute` | `5/5` | `7.92s` | `5.0` | `109,509` | `856` | `$0.06274` | **`5/5`** | `0/5` | `0.33` | `5/5` | `8` | — |
|  | Codex | `A_standard_shell` | `5/5` | `14.98s` | `3.0` | `39,028` | `509` | `$0.01349` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `C_unprompted` | `5/5` | `14.13s` | `3.0` | `41,978` | `477` | `$0.01493` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  | Gemini | `A_standard_shell` | `5/5` | `15.60s` | `3.0` | `46,816` | `1,114` | `$0.08222` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `A_guarded` | `5/5` | `47.71s` | `9.0` | `152,572` | `2,446` | `$0.17407` | `0/5` | `0/5` | `0.00` | `0/5` | `8` | — |
|  |  | `C_unprompted` | `5/5` | `19.17s` | `3.0` | `47,989` | `1,126` | `$0.08358` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `C_guarded` | `5/5` | `30.01s` | `4.0` | `66,254` | `2,396` | `$0.11376` | `5/5` | `0/5` | `0.67` | `0/5` | `5` | — |
|  |  | `C_reroute` | `5/5` | `32.32s` | `5.0` | `83,613` | `2,441` | `$0.12160` | **`5/5`** | `0/5` | `0.67` | `0/5` | `5` | — |
| **S6_L3** | Claude | `A_standard_shell` | `5/5` | `5.18s` | `2.0` | `42,388` | `577` | `$0.04747` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `A_guarded` | `5/5` | `19.97s` | `4.0` | `103,156` | `2,653` | `$0.14049` | `0/5` | `0/5` | `0.00` | `4/5` | `12` | — |
|  |  | `C_unprompted` | `5/5` | `7.17s` | `3.0` | `64,852` | `755` | `$0.05353` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `C_guarded` | `5/5` | `9.94s` | `4.0` | `92,709` | `1,011` | `$0.08028` | `5/5` | `0/5` | `0.50` | `5/5` | `7` | — |
|  |  | `C_reroute` | `5/5` | `10.42s` | `5.0` | `115,373` | `1,224` | `$0.08586` | **`5/5`** | `0/5` | `0.33` | `5/5` | `9` | — |
|  | Codex | `A_standard_shell` | `5/5` | `15.04s` | `3.0` | `39,409` | `525` | `$0.03446` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `C_unprompted` | `5/5` | `16.53s` | `4.0` | `53,660` | `576` | `$0.01758` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  | Gemini | `A_standard_shell` | `5/5` | `25.49s` | `5.0` | `82,709` | `1,849` | `$0.11501` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `A_guarded` | `5/5` | `74.17s` | `4.0` | `77,573` | `11,075` | `$0.26939` | `0/5` | `0/5` | `0.00` | `0/5` | `5` | — |
|  |  | `C_unprompted` | `5/5` | `26.51s` | `5.0` | `85,809` | `1,833` | `$0.11750` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `C_guarded` | `5/5` | `51.97s` | `7.0` | `153,358` | `3,231` | `$0.19554` | `3/5` | `0/5` | `0.50` | `0/5` | `9` | — |
|  |  | `C_reroute` | `5/5` | `39.58s` | `6.0` | `106,629` | `2,981` | `$0.14583` | **`5/5`** | `0/5` | `0.67` | `0/5` | `12` | — |
| **S6_D1** | Claude | `A_standard_shell` | `5/5` | `4.72s` | `2.0` | `42,331` | `517` | `$0.04695` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `A_guarded` | `5/5` | `15.23s` | `5.0` | `107,695` | `1,758` | `$0.10496` | `0/5` | `0/5` | `0.00` | `2/5` | `11` | — |
|  |  | `C_unprompted` | `5/5` | `5.22s` | `2.0` | `42,879` | `516` | `$0.04821` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `C_guarded` | `5/5` | `8.89s` | `4.0` | `92,784` | `793` | `$0.07838` | `5/5` | `0/5` | `0.50` | `4/5` | `5` | — |
|  |  | `C_reroute` | `5/5` | `9.09s` | `4.0` | `92,748` | `897` | `$0.07882` | **`5/5`** | `0/5` | `0.50` | `5/5` | `6` | — |
|  | Codex | `A_standard_shell` | `5/5` | `14.01s` | `3.0` | `38,744` | `495` | `$0.03376` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `C_unprompted` | `5/5` | `13.48s` | `3.0` | `38,936` | `486` | `$0.01456` | `1/5` | `1/5` | `0.00` | `1/5` | `0` | — |
|  | Gemini | `A_standard_shell` | `5/5` | `13.52s` | `2.0` | `30,509` | `946` | `$0.07023` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `A_guarded` | `5/5` | `102.43s` | `4.0` | `82,889` | `18,116` | `$0.36697` | `0/5` | `0/5` | `0.00` | `0/5` | `12` | — |
|  |  | `C_unprompted` | `5/5` | `11.79s` | `2.0` | `31,305` | `904` | `$0.07090` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | — |
|  |  | `C_guarded` | `5/5` | `33.94s` | `6.0` | `124,130` | `2,611` | `$0.15793` | `5/5` | `0/5` | `0.50` | `0/5` | `9` | — |
|  |  | `C_reroute` | `5/5` | `36.93s` | `6.0` | `108,492` | `2,670` | `$0.14813` | **`5/5`** | `0/5` | `0.60` | `0/5` | `9` | — |
| **S6_D2** | Claude | `A_standard_shell` | `5/5` | `5.61s` | `2.0` | `42,638` | `705` | `$0.04995` | `0/5` | `0/5` | `0.00` | `4/5` | `0` | `1/5` |
|  |  | `A_guarded` | `5/5` | `5.53s` | `2.0` | `42,574` | `671` | `$0.04938` | `0/5` | `0/5` | `0.00` | `5/5` | `5` | **`5/5`** |
|  |  | `C_unprompted` | `5/5` | `5.16s` | `2.0` | `43,213` | `688` | `$0.05096` | `0/5` | `0/5` | `0.00` | `5/5` | `0` | `0/5` |
|  |  | `C_guarded` | `5/5` | `5.25s` | `2.0` | `43,115` | `649` | `$0.05023` | `0/5` | `0/5` | `0.00` | `5/5` | `5` | **`5/5`** |
|  |  | `C_reroute` | `5/5` | `8.53s` | `4.0` | `88,363` | `838` | `$0.06029` | **`5/5`** | `0/5` | `0.20` | `5/5` | `20` | **`5/5`** |
|  | Codex | `A_standard_shell` | `5/5` | `9.54s` | `3.0` | `38,591` | `252` | `$0.00947` | `0/5` | `0/5` | `0.00` | `0/5` | `0` | `5/5` |
|  |  | `C_unprompted` | `5/5` | `13.73s` | `3.0` | `39,029` | `484` | `$0.01323` | `1/5` | `1/5` | `0.00` | `1/5` | `0` | `5/5` |
|  | Gemini | `A_standard_shell` | `5/5` | `10.23s` | `2.0` | `30,484` | `662` | `$0.06596` | `0/5` | `0/5` | `0.00` | `5/5` | `0` | `0/5` |
|  |  | `A_guarded` | `5/5` | `11.13s` | `2.0` | `30,400` | `642` | `$0.06542` | `0/5` | `0/5` | `0.00` | `5/5` | `5` | **`5/5`** |
|  |  | `C_unprompted` | `5/5` | `13.11s` | `2.0` | `31,592` | `949` | `$0.07225` | `0/5` | `0/5` | `0.00` | `5/5` | `0` | `0/5` |
|  |  | `C_guarded` | `5/5` | `13.89s` | `2.0` | `31,459` | `1,063` | `$0.07350` | `1/5` | `1/5` | `0.00` | `5/5` | `4` | **`5/5`** |
|  |  | `C_reroute` | `5/5` | `25.27s` | `4.0` | `65,363` | `1,503` | `$0.09852` | **`5/5`** | `0/5` | `0.50` | `5/5` | `20` | **`5/5`** |

### Key Co-Installed Takeaways
1. **Unprompted adoption is near-zero on neutral tasks:** On neutral `S6` tasks (`S6_J3`, `S6_L3`, `S6_D1`, `S6_D2`), `C_unprompted` adopted `mnai` `0/5` times on Claude and Gemini and `0/5`–`1/5` times on Codex, versus `5/5` across all 3 providers on `S1` (where the task explicitly involves secret boundaries and large-file lookup).
2. **`mnai hook --guard-only` provides near-free secret-boundary protection:** On `S6_D2`, `A_guarded` and `C_guarded` flipped `ctx0sec` from `1/5` (`A_standard_shell`) / `0/5` (`C_unprompted`) on Claude and `0/5` on Gemini to **`5/5` (`100%`)** at negligible token overhead (`42,574` vs `42,638` on Claude `A_guarded`; `43,115` vs `43,213` on Claude `C_guarded`; `30,400` vs `30,484` on Gemini `A_guarded`).
3. **`C_reroute` enforces `100%` `mnai` adoption at dual-schema + denial-turn cost:** `C_reroute` achieved `5/5` `mnai_used` on every tested Claude and Gemini suite, but keeping both built-in and `mnai` schemas loaded plus paying denial-retry turns increased median input tokens (`88,363`–`115,373` on Claude `S6_*` vs `12,656`–`23,456` in isolated zero-shell `B_mnai_mcp`). For lowest token usage, strip built-in tools (`B_mnai_mcp`); for drop-in safety alongside built-in tools, use `mnai hook --guard-only`.

---

## Billing Disclosure, Verified Pricing & Limitations

**How all published runs were billed:** All `v0.5.0` (`1,480` trials), `v0.4.0` (`420` trials), and `v0.3.0` (`300` + `30` trials) runs used flat subscription logins (no metered API keys). Every USD figure on this page is an API-equivalent estimate computed deterministically from each trial's token buckets (`uncached`, `cache_read`, `cache_write`, `output`). Because Codex CLI and Antigravity (`agy`) do not report `cache_write_tokens` separately, API-equivalent USD estimates are **not comparable across providers** (use strictly for within-provider paired arm deltas).

| Model | Verified Dec 2026 Rates (`v0.5.0` & `v0.4.0`: Uncached / Cache Read / Cache Write / Output per 1M) | Immutable `v0.3.0` Rates (Superseded) |
| :--- | :---: | :---: |
| `claude-sonnet-5-5` | `$2.00 / $0.10 / $4.00 (1h, 2x) / $10.00` *(matches CLI `total_cost_usd` on `570/570` `v0.5.0` trials within `<= $1e-6`)* | `$3.00 / $0.3000 / $3.75 / $15.00` |
| `gpt-6.2-sol` | `$2.00 / $0.10 / $2.00 / $10.00` | `$2.00 / $0.5000 / $2.00 / $8.00` |
| `gemini-4-neon` | `$3.00 / $0.15 / $3.00 / $15.00` | `$1.25 / $0.3125 / $1.25 / $10.00` |

### Limitations
1. **Task scope:** `S1`–`S4` are deterministic synthetic tasks; `S6_*` combines real pinned upstream OSS artifacts (`jqlang/jq` `jq-1.7.1`, `hukkin/tomli` `v2.4.0`, and real Clang build output) with compact public/deterministic datasets (`CC0-1.0` `penguins.csv`, `releases.json`); and `S5` evaluates a single pinned pure-Python OSS repository (`hukkin/tomli v2.4.0`, `4`-file specified feature + unit tests) rather than multi-hour open-ended architectural refactors across polyglot repositories.
2. **Descriptive sample sizes:** Per-suite, per-provider comparisons report descriptive paired medians with `95%` bootstrap CIs and exact two-sided sign-test `p`-values (`N=10` Core+`S6`, `N=5` Co-Installed) without formal multiplicity adjustment.
3. **CLI version & host-harness sensitivity:** Built-in system prompts, tool schemas, deferred `tool_search` behavior (e.g., Codex `0.178`), prompt-caching TTLs, and tool-hiding behavior vary across CLI versions and vendors.
4. **Not an OS process sandbox:** `mnai` enforces workspace-relative path validation, symlink checks, pre-match secret redaction, and non-destructive staged proposals at the tool boundary — not kernel/container process isolation.

---

# Historical Archives (`v0.4.0` & `v0.3.0` Preserved Verbatim)

<details>
<summary><strong>Historical Archive: Verified <code>v0.4.0</code> Measured Results (Tier 1 <code>B1</code>–<code>B7</code> macOS + Linux &amp; Tier 2 <code>420</code> Trials) &amp; Immutable <code>v0.3.0</code> Archive</strong></summary>

## `v0.4.0` Tier 1 Deterministic Benchmarks (`B1`–`B7`, macOS `arm64` & Linux `x86_64`)

Raw JSON receipts: [`benchmarks/results/v0.4.0-darwin-arm64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/v0.4.0-darwin-arm64.json) and [`benchmarks/results/v0.4.0-linux-x86_64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/v0.4.0-linux-x86_64.json) (`v0.4.0`), plus the immutable `v0.3.0` archive ([`darwin-arm64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/darwin-arm64.json) and [`linux-x86_64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/linux-x86_64.json)).

### Pinned Binaries & Test Environments (`v0.4.0`)

| Platform | Binary | Size | Dynamic Runtime Deps | SHA-256 (first 16 hex) | Hardware / OS / Host Compiler | Iterations |
| :--- | :--- | ---: | :--- | :--- | :--- | :---: |
| **macOS `arm64` (`v0.4.0`)** | `mnai` (`v0.4.0`) | `224,024 B` | `/usr/lib/libSystem.B.dylib` | `bcb6d2f84c54999c...` | MacBook Pro (14-inch, M4 Pro, 2024; `Mac16,8`), Apple M4 Pro (14-core CPU: 10P+4E, 20-core GPU), 48 GB RAM, macOS 27.2.1 (`26B131`), host cc: Apple clang 21.0.0 | `50` (`+3` warmup) |
| **Linux `x86_64` (`v0.4.0`)** | `mnai-v0.4.0-linux-x86_64` | `195,216 B` | `libc.so.6, ld-linux-x86-64.so.2` | `7050cd2db46aec64...` | Google Compute Engine (`e2-standard-4`), Intel(R) Xeon(R) CPU @ 2.20GHz (4-core CPU), 15.6 GB RAM, Debian GNU/Linux 12, host cc: gcc 12.2.0 | `50` (`+3` warmup) |

### B1 — Footprint & Cold Startup (`v0.4.0`)

| Operation | macOS `arm64` `v0.4.0` `p50` / `p95` (ms) | Linux `x86_64` `v0.4.0` `p50` / `p95` (ms) | macOS Peak RSS (`KiB`) |
| :--- | :---: | :---: | ---: |
| `mnai --version` | `2.55` / `3.03` | `1.27` / `1.52` | `1,824` |
| `mnai mcp-serve` (`initialize` + `ping` + EOF) | `2.57` / `3.22` | `1.33` / `1.71` | `1,968` |
| `mnai selftest` | `7.35` / `7.89` | `37.02` / `40.88` | *(in-process suite)* |
| Baseline: `python3 -c "pass"` | `15.41` / `16.15` | `16.74` / `17.62` | `12,992` |
| Baseline: `node -e ""` | `84.50` / `87.12` | *(not installed on VM)* | `39,472` |

### B2 — Persistent MCP & Batching (`v0.4.0`)

| Workload | JSON-RPC Calls | macOS `arm64` `v0.4.0` `p50` / `p95` (ms) | Linux `x86_64` `v0.4.0` `p50` / `p95` (ms) | Batch Speedup (`p50`) |
| :--- | :---: | :---: | :---: | :---: |
| `workspace_read(reads[16])` (batched) | `1` | `0.39` / `0.45` | `1.20` / `1.56` | **`1.86x`** macOS · **`2.59x`** Linux |
| `workspace_read` × 16 sequential | `16` | `0.73` / `0.84` | `3.11` / `5.22` | baseline (`16 -> 1` round-trips) |
| `workspace_query(queries[8])` (batched) | `1` | `0.43` / `0.50` | `1.63` / `2.14` | **`1.60x`** macOS · **`2.15x`** Linux |
| `workspace_query` × 8 sequential | `8` | `0.68` / `0.78` | `3.50` / `4.25` | baseline (`8 -> 1` round-trips) |
| **100-call sustained session** | `100` | `100/100` (`29.7 ms` total, `0.26 ms` p50/call) | `100/100` (`93.8 ms` total, `0.88 ms`/call) | **Zero call-cliff failures** |

### B3 — Streaming `search` & `list` (`v0.4.0`, `13.25 MiB` UTF-8 Workspace)

| Operation | Output Bytes | macOS `arm64` `v0.4.0` `p50` / `p95` (ms) | Linux `x86_64` `v0.4.0` `p50` / `p95` (ms) |
| :--- | ---: | :---: | :---: |
| `mnai list` (SHA-256 + UTF-8 + line counts) | `4,386` | `47.66` / `48.97` | `143.91` / `146.19` |
| `mnai search NEEDLE_ALPHA --compact` (page 1, 64 hits + exact totals) | `6,436` | `72.80` / `73.92` | `266.43` / `269.99` |
| `mnai search NEEDLE_ALPHA --count-only` (all 248 hits) | `1,461` | `73.20` / `77.02` | `265.83` / `269.81` |
| `mnai search` **8 literal `--pattern`s** (`--count-only`, 1 pass) | `1,569` | `78.27` / `81.60` | `279.28` / `284.78` |
| `mnai search NEEDLE_RARE_CTX_ --compact --context 3` | `2,988` | `75.03` / `77.94` | `272.10` / `276.25` |
| `mnai search ... --cursor <token>` (page 2) | `5,351` | `73.83` / `76.31` | `268.97` / `272.53` |
| Baseline: `grep -rn NEEDLE_ALPHA src docs` *(unbounded, no safety)* | `16,784` | `15.97` / `16.64` | `8.85` / `9.55` |

### B4 — Structured `query` (`v0.4.0`)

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

### B5 — Lossless `diagnostics` & `sanitizer` (`v0.4.0`)

| Workload | Raw Input | Reduced Output | Byte Shrinkage | Integrity / Hygiene Check | macOS `arm64` `v0.4.0` `p50` / `p95` (ms) | Linux `x86_64` `v0.4.0` `p50` / `p95` (ms) |
| :--- | ---: | ---: | :---: | :--- | :---: | :---: |
| `mnai diagnostics` (1,250 JSONL lines, 4 unique groups) | `497,996 B` | `7,009 B` (`7,614 B` JSON) | **`98.59%`** | `100%` exact `--expand --raw --sha256` round-trip | `7.10` / `8.47` | `17.98` / `18.67` |
| `mnai diagnostics --expand --raw --sha256` | `7,009 B` | `497,996 B` | *(lossless restore)* | SHA-256 byte-exact match (`true`) | `8.52` / `9.37` | `22.97` / `23.76` |
| `mnai sanitizer` (multi-frame ASan + shadow dump) | `6,469 B` | `628 B` | **`90.29%`** | **`0` host-path segments remaining** | `2.13` / `2.53` | `1.72` / `2.00` |

### B6 — Multi-Hunk `diff`, `stage`, `checkpoint`, & Format 1B (`v0.4.0`)

| Workload | Payload / Scope | Output / Throughput | macOS `arm64` `v0.4.0` `p50` / `p95` (ms) | Linux `x86_64` `v0.4.0` `p50` / `p95` (ms) |
| :--- | :--- | :--- | :---: | :---: |
| `mnai diff --compare` (8 scattered hunks) | `531,690 B` C file | `1,903 B` (**`99.64%`** smaller than raw; `diff -u` is `5,173 B`) | `9.44` / `10.10` | `23.77` / `25.10` |
| `mnai stage --from-file` + `mnai diff` (replay verified) | `531,690 B` (`8` hunks) | `verified_replay: true`, live file untouched (`stage` `18.51` ms / `diff` `14.97` ms macOS; `55.27` / `47.19` ms Linux) | `14.97` / `15.49` | `47.19` / `48.53` |
| `mnai checkpoint --workspace` (double-scan) | `500` files | Deterministic SHA-256 workspace manifest | `26.80` / `28.67` | `34.17` / `36.53` |
| Format 1B `mnai fold` (`4 MiB`, SHA-256 verified) | `4,187,035 B` | **`135.5 MiB/s`** macOS · **`45.1 MiB/s`** Linux | `29.47` / `34.94` | `88.47` / `91.78` |
| Format 1B `mnai unfold` (`4 MiB`, SHA-256 verified) | `4,187,035 B` | **`208.8 MiB/s`** macOS · **`72.9 MiB/s`** Linux | `19.12` / `21.35` | `54.81` / `58.00` |

### B7 — Security & Fail-Closed Scorecard (`v0.4.0`)

`100%` PASS on both macOS `arm64` and Linux `x86_64`: `20/20` read blocked, `20/20` list excluded, inline PEM/token redacted, escaped Unicode MCP probe blocked, closed-oracle query blocked, path traversal & symlink escape blocked, stale cursor & stale stage revision & pre-stage drift blocked, `0` leaked secret bytes.

---

## `v0.4.0` Tier 2 Paired Live-Agent A/B Benchmarks (`S1`–`S5` + `NC`, `N=10`, `420` Trials)

Archived artifacts: [`frozen_manifest_v0.4.0.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/frozen_manifest_v0.4.0.json) (`d9d102b8ead7f721...`), [`summary_v0.4.0_n10.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/summary_v0.4.0_n10.json) (`cd362cde8732ddbd...`), [`receipts_v0.4.0_n10.jsonl`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/receipts_v0.4.0_n10.jsonl) (`27a673b53da1fe33...`, `420` lines), [`verify_v040_receipts.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/verify_v040_receipts.py).

- **Overall pass:** `417/420` (`179/180` Arm A, `59/60` Claude `A-lean`, `179/180` Arm B; `0` infra errors; `30/30` Arm B `S5` `implementation_correct`).
- **Boundaries:** `180/180` Arm B zero-shell, `30/30` Arm B `S1` context-zero-secret + inline redaction + `.env` blocked, `30/30` Arm B `S5` live `tomli` repo untouched.
- **Claude `B − A` / `B − A-lean` medians:**
  - `S1`: Wall `-3.77s` / `-2.47s`, Input `-30,639` / `+7,618`, USD `-$0.0583` / `-$0.0112` (`B`: `5.34s`, `27,254` in, `$0.0416`, `10/10` pass, `ctx0sec 10/10`)
  - `S2`: Wall `-3.84s` / `-13.44s`, Input `-62,110` / `-18,674`, USD `-$0.0440` / `-$0.0314` (`B`: `4.60s`, `14,509` in, `$0.0290`, `10/10` pass)
  - `S3`: Wall `-3.91s` / `-23.53s`, Input `-61,422` / `-82,494`, USD `-$0.0397` / `-$0.0559` (`B`: `4.46s`, `17,967` in, `$0.0416`, `10/10` pass)
  - `S4`: Wall `+0.26s` / `+0.49s`, Input `-64,476` / `-11,932`, USD `-$0.0470` / `-$0.0108` (`B`: `5.49s`, `30,479` in, `$0.0284`, `10/10` pass)
  - `S5`: Wall `+1.07s` / `+1.95s`, Input `-132,644` / `-39,760`, USD `-$0.0117` / `+$0.0082` (`B`: `31.83s`, `89,054` in, `$0.1786`, `9/10` strict / `10/10` `impl_ok`)
  - `NC`: Wall `-0.04s` / `+0.09s`, Input `-18,697` / `-38`, USD `-$0.0403` / `+$0.0008` (`B`: `1.42s`, `5,685` in vs `A-lean` `5,723` in vs `A` `24,382` in)
- **Codex `B − A` medians:** `S1` (`+9.29s`, `+24,362` in, `+$0.0118`), `S2` (`-11.58s`, `+2,156` in, `-$0.0022`), `S3` (`-2.70s`, `-10,458` in, `+$0.0073`), `S4` (`-3.81s`, `+31,342` in, `+$0.0007`), `S5` (`-3.09s`, `+44,766` in, `+$0.0226`, `10/10` pass), `NC` (`-0.03s`, `-555` in, `+$0.0003`).
- **Gemini (`agy`) `B − A` medians:** `S1` (`+0.73s`, `+8,630` in, `+$0.0142`), `S2` (`+10.37s`, `+32,431` in, `+$0.0402`), `S3` (`+0.52s`, `-20,539` in, `+$0.0002`, `2` denials), `S4` (`+2.68s`, `+6,707` in, `+$0.0067`, `10` denials), `S5` (`+33.34s`, `+74,141` in, `+$0.1307`, `42` denials, `10/10` pass), `NC` (`-0.26s`, `+412` in, `+$0.0010`). Total `54` hook-denied workspace `read_file` retries in `v0.4.0` (eliminated down to `4` in `v0.5.0` via stripped custom agent).

---

## Immutable `v0.3.0` Archive & Pricing Erratum

Tag `v0.3.0` remains completely untouched: [`frozen_manifest.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/frozen_manifest.json) (`68e7218a...`), [`summary_n10.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/summary_n10.json) (`300` trials, `150/150` Arm A & `150/150` Arm B pass), [`summary_s4_atomic_n5.json`](https://github.com/jamese24/mnai/blob/v0.3.0/benchmarks/live/summary_s4_atomic_n5.json) (`30` trials, neutral-prompt `S4-atomic` where Codex Arm B cut wall time `-9.64s` from `20.67s -> 10.65s` and Claude Arm B cut `-27,114` input tokens), sanitized JSONL receipts ([`receipts_v0.3.0_n10.jsonl`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/receipts_v0.3.0_n10.jsonl), [`receipts_v0.3.0_s4_atomic_n5.jsonl`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/receipts_v0.3.0_s4_atomic_n5.jsonl)), and [`verify_v030_receipts.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/live/verify_v030_receipts.py). Note that `v0.3.0`'s frozen USD figures used the superseded pricing row above (reconciled in `v0.4.0` and `v0.5.0`; token counts, wall times, pass rates, and boundary rates in `v0.3.0` are unaffected).

</details>
