# Getting Started

This page covers how to build `mnai` from source, verify the prebuilt `v0.5.0` release binaries for macOS, Linux, and Windows, run the test suite, and walk through core commands in a fresh disposable workspace.

> **Important:** Use a disposable workspace with a single writer. `mnai` enforces workspace-relative path checks and secret redaction, but it is **not** an OS process sandbox. See [Security Boundaries and Design](https://github.com/jamese24/mnai/wiki/Security-Boundaries-and-Design).

---

## Prerequisites

- **To build and run `mnai`:** A POSIX or Windows C17 toolchain (`cc` + `make` on POSIX; MSVC, MinGW-w64 GCC, or LLVM-MinGW Clang on Windows). `mnai.c` links only against the platform C/OS libraries — zero external runtime dependencies.
- **Optional (test suite & reference decoder):** Python 3 (standard library only) to run `./tests/run_tests.sh` (POSIX) and `reference_decoder.py`.

---

## Option 1: Build and Verify from Source

Clone the repository at `v0.5.0`, compile with strict C17 warnings-as-errors, run the built-in self-test, and run the standalone test suite:

```sh
git clone https://github.com/jamese24/mnai.git
cd mnai
git checkout v0.5.0
make
./mnai selftest
./tests/run_tests.sh
```

Expected output from `./mnai selftest` on POSIX systems:

```text
SELFTEST_OK sha256_abc=ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad gate_states=64/64 ops=6/6
```

On Windows builds, compile directly with MSVC (`cl /nologo /std:c17 /W4 /WX /O2 /MT mnai.c /Fe:mnai.exe`), MinGW-w64 GCC (`gcc -std=c17 -Wall -Wextra -Werror -pedantic -O2 mnai.c -o mnai.exe`), or LLVM-MinGW Clang (`clang -std=c17 -Wall -Wextra -Werror -pedantic -O2 mnai.c -o mnai.exe`). Windows `selftest` verifies SHA-256, all 64 gate states, and path/secret/JSON/query/diagnostics/sanitizer/container primitives while printing `ops=skipped` (the embedded temporary-directory ops probe is POSIX-only).

### Rebuilding the macOS Target & Sanitizer Testing

The `Makefile` keeps the exact output basename `-o mnai` so macOS linker metadata remains reproducible across clean builds on a matching Apple Silicon toolchain and SDK:

```sh
MACOSX_DEPLOYMENT_TARGET=12.0 make clean mnai
```

You can also run the POSIX test suite against a prebuilt binary, under Clang/GCC's C23 draft mode (`-std=c2x`), or under AddressSanitizer + UndefinedBehaviorSanitizer:

```sh
# Test a prebuilt binary (still runs `make` first in a temp build dir)
MNAI_BIN=/absolute/path/to/mnai-v0.5.0-darwin-arm64 ./tests/run_tests.sh

# Build and test with Clang/GCC C23 draft mode
MNAI_TEST_CFLAGS="-std=c2x -Wall -Wextra -Werror -pedantic -O2" ./tests/run_tests.sh

# Build and test with ASan + UBSan
MNAI_TEST_CFLAGS="-std=c17 -Wall -Wextra -Werror -pedantic -O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer" ./tests/run_tests.sh
```

---

## Option 2: Verify and Run a Prebuilt Binary

The `v0.5.0` immutable release publishes verified prebuilt binaries for all 4 target platforms alongside `SHA256SUMS.txt` and GitHub cryptographic release attestations on the [Releases](https://github.com/jamese24/mnai/releases) page:

| Platform | Asset Name | Verified Toolchains & Runtime Link Dependencies |
| :--- | :--- | :--- |
| macOS Apple Silicon (`12.0+`) | `mnai-v0.5.0-darwin-arm64` | Apple Clang (`-std=c17`, `-std=c2x`, ASan+UBSan); links only `/usr/lib/libSystem.B.dylib` |
| Linux `x86_64` | `mnai-v0.5.0-linux-x86_64` | GCC & Clang (`-std=c17`, `-std=c2x`, ASan+UBSan+LSan); links only `libc.so.6` |
| Linux `arm64` (`aarch64`) | `mnai-v0.5.0-linux-arm64` | GCC & Clang (`-std=c17`, `-std=c2x`, ASan+UBSan); links only `libc.so.6` |
| Windows `x86_64` | `mnai-v0.5.0-windows-x86_64.exe` | MSVC (`/std:c17 /W4 /WX /MT`), MinGW-w64 GCC, & LLVM-MinGW Clang; links only `KERNEL32.dll` |

Always verify the SHA-256 checksum (and optionally the GitHub release attestation via `gh release verify v0.5.0 --repo jamese24/mnai` / `gh release verify-asset`) **before** making a binary executable or running it.

### macOS (`darwin-arm64`)

> **macOS Gatekeeper note:** The development preview binary is ad-hoc signed only (not Apple-notarized). If downloaded through a browser, macOS attaches a quarantine attribute until you clear it — or you can build locally from source with `make`.

```sh
shasum -a 256 -c --ignore-missing SHA256SUMS.txt && \
  chmod +x mnai-v0.5.0-darwin-arm64 && \
  (xattr -p com.apple.quarantine mnai-v0.5.0-darwin-arm64 >/dev/null 2>&1 && xattr -d com.apple.quarantine mnai-v0.5.0-darwin-arm64 || true) && \
  ./mnai-v0.5.0-darwin-arm64 --version && \
  ./mnai-v0.5.0-darwin-arm64 selftest
```

### Linux (`linux-x86_64` / `linux-arm64`)

```sh
BIN=mnai-v0.5.0-linux-x86_64   # or mnai-v0.5.0-linux-arm64
sha256sum -c --ignore-missing SHA256SUMS.txt && \
  chmod +x "$BIN" && \
  "./$BIN" --version && \
  "./$BIN" selftest
```

### Windows (`windows-x86_64.exe`, PowerShell)

```powershell
$expected = (Select-String -Path SHA256SUMS.txt -Pattern 'mnai-v0\.5\.0-windows-x86_64\.exe').Line.Split(' ')[0]
$actual = (Get-FileHash -Algorithm SHA256 .\mnai-v0.5.0-windows-x86_64.exe).Hash.ToLower()
if ($actual -ne $expected) { throw "SHA-256 mismatch!" }
.\mnai-v0.5.0-windows-x86_64.exe --version
.\mnai-v0.5.0-windows-x86_64.exe selftest
```

---

## 5-Minute Walkthrough

Start from the cloned `mnai` repository directory after running `make`, capture absolute paths to the binary and reference decoder, and create a fresh temporary workspace with `mktemp -d`:

```sh
# From the cloned mnai repo directory after running `make`:
MNAI_REPO="$PWD"
MNAI="$MNAI_REPO/mnai"
# If using a downloaded prebuilt binary instead, set MNAI to its absolute path:
# MNAI=/absolute/path/to/mnai-v0.5.0-darwin-arm64

DEMO_DIR="$(mktemp -d)" && cd "$DEMO_DIR"
printf 'alpha\nbeta needle\ngamma\ndelta\n' > notes.txt
printf 'service,status,ms\napi,ok,12\nworker,err,85\napi,ok,15\n' > metrics.csv
printf 'API_SECRET=do_not_read_me\n' > .env
```

*(Step 6 below uses `reference_decoder.py` from the source repository; if you downloaded only a standalone binary, you can skip that single command or fetch `reference_decoder.py` from the repo.)*

### 1. List and Search Files

`list` reports sorted workspace files with sizes, line counts, UTF-8 validity, and SHA-256 digests (or `--summary-only` extension/directory totals) — automatically excluding `.git`, `.mnai-stage`, and all 19 canonical secret-filename patterns (`.env*`, `*.pem`, `*.key`, `.ssh`, `.aws`, etc.):

```sh
"$MNAI" list
"$MNAI" list --summary-only
```

Search with literal or bounded Thompson NFA regex matching (`-E`/`--regex`, `-i`/`--ignore-case`, `-w`/`--whole-word`, `--glob`, `--group-matches`, `--compact`, `--pattern`, `--context N`, `--count-only`, `--include-total-count`):

```sh
"$MNAI" search needle --compact --context 1 --include-total-count
"$MNAI" search -E "alpha|delta" notes.txt --count-only
```

Every `list` and `search` response reports `scanned_files`, `skipped_files`, `depth_omissions`, `limit_omissions`, `unavailable_entries`, `complete`, and `has_more` — and `search` also reports exact `total_matches`, `matched_files`, and `scan_complete` on page 1 so callers always know whether the workspace scan was complete without paging through every hit snippet.

### 2. Read Bounded Line Ranges and Query Structured Data

Read a 1-based inclusive line range as JSON (with content secret redaction, `secret_kinds`/`redacted_lines` metadata, and full-file SHA-256):

```sh
"$MNAI" read notes.txt --start-line 2 --end-line 3
"$MNAI" code-slice notes.txt 2 3
```

Query CSV/TSV/DSV, JSON, or JSONL deterministically with typed filters, aggregates, sorting, histograms, and SHA-256 provenance:

```sh
"$MNAI" query metrics.csv --filter service:eq:api --select service,ms --order-by "-ms"
"$MNAI" query metrics.csv --group-by status --agg "count(*)" --agg "avg(ms) as avg_ms"
```

### 3. Stage an Edit and Inspect Multi-Hunk / Compact Diffs

Preview a proposal first with `--dry-run` (writes nothing to disk), then stage it under `.mnai-stage/` (optionally passing `--expected-base-sha256 HEX|absent` to fail closed on pre-stage drift, `--include-diff` and `--checkpoint` to return a replay-verified diff, post-stage `live_untouched` check, and `.mnai-stage/checkpoint.json` atomically in one call, or `--from-file FILE` for proposals up to 1 MiB):

```sh
NEW_CONTENT='alpha
beta updated
gamma
delta
'
"$MNAI" stage --dry-run notes.txt "$NEW_CONTENT"
"$MNAI" stage --include-diff --checkpoint notes.txt "$NEW_CONTENT"
```

Inspect the live file (`notes.txt` is still unchanged), view the unified review diff or compact edit review, and inspect/apply/discard staged proposals from the CLI (`stage-status`, `apply`, and `discard` are strictly CLI-only and never exposed over MCP):

```sh
cat notes.txt
"$MNAI" diff notes.txt
"$MNAI" diff notes.txt --compact --max-bytes 4096
"$MNAI" stage-status
"$MNAI" apply --dry-run --all
```

If anything edits `notes.txt` externally after staging, `"$MNAI" diff notes.txt` fails closed with `ERR_STALE_REVISION` (or `ERR_BASE_UNAVAILABLE` if deleted/unreadable) so stale patches are never reviewed against drifted content.

### 4. Reduce Compiler Diagnostics & Sanitizer Traces

Deduplicate JSONL compiler diagnostics losslessly (and verify round-trip reconstruction by SHA-256), or reduce an ASan/UBSan crash trace with host paths stripped:

```sh
printf '{"level":"error","m":"e1"}\n{"level":"error","m":"e1"}\n{"level":"warning","m":"w1"}\n' > diag.jsonl
"$MNAI" diagnostics diag.jsonl
printf 'src/app.c:12:5: runtime error: signed integer overflow\nSUMMARY: UndefinedBehaviorSanitizer: undefined-behavior src/app.c:12:5\n' \
  | "$MNAI" sanitizer --stdin
```

### 5. Guard Scan and Workspace Checkpoint

Scan one or up to 16 files for denied paths or secret prefixes (`--json` streams large files, supports batching multiple paths, and reports `sha256` and `secret_kinds`):

```sh
"$MNAI" guard --json notes.txt metrics.csv
"$MNAI" guard --json .env || echo "exit=$?"
```

Capture a double-scanned deterministic workspace + staging digest into `.mnai-stage/checkpoint.json`:

```sh
"$MNAI" checkpoint --workspace
```

### 6. Pack and Verify a Format 1B Container

Pack `notes.txt` into a checksummed Format 1B container (`notes.bin`), verify it with the independent Python reference decoder, and unpack it to a fresh destination:

```sh
"$MNAI" fold notes.txt notes.bin
python3 "$MNAI_REPO/reference_decoder.py" --verify notes.bin
"$MNAI" unfold notes.bin restored.txt
"$MNAI" diff-slice notes.txt restored.txt
```

---

## Next Steps

- See [CLI Reference](https://github.com/jamese24/mnai/wiki/CLI-Reference) for command flags, JSON fields, limits, and exit codes.
- See [MCP Bridge Guide](https://github.com/jamese24/mnai/wiki/MCP-Bridge-Guide) to connect `mnai mcp-serve` to an MCP client.
