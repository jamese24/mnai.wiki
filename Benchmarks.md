# Benchmarks (`mnai v0.2.0`)

This page reports reproducible **Tier 1 deterministic benchmarks** (`B1`–`B7`) executed directly against the exact published `mnai v0.2.0` release binaries, with **zero network calls** and **zero external runtime dependencies**.

> **Reproduce locally in < 40 seconds:** Run [`benchmarks/run_bench.py`](https://github.com/jamese24/mnai/blob/main/benchmarks/run_bench.py) (Python 3 standard library only) against any built or downloaded `mnai` binary. Raw JSON receipts are checked in under [`benchmarks/results/darwin-arm64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/darwin-arm64.json) and [`benchmarks/results/linux-x86_64.json`](https://github.com/jamese24/mnai/blob/main/benchmarks/results/linux-x86_64.json).

---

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

## Planned Follow-Up: Tier 2 Paired Live-Agent A/B Benchmarks

Tier 2 paired live-agent benchmarks (`Standard Shell` vs. `Standalone mnai v0.2.0 MCP` across coding CLI agents on bounded codebase lookup, structured data audit, compiler/crash/diff triage, staged edits, and a zero-workspace confounder control) are tracked separately and will be appended here once the frozen publication pass completes.
