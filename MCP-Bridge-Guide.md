# MCP Bridge Guide (`mnai mcp-serve`)

`mnai mcp-serve` is a zero-dependency headless stdio MCP server exposing `mnai`'s workspace inspection, structured query, multi-hunk diff, diagnostics/sanitizer trace reduction, staging, checkpoint, and secret-guard operations over newline-delimited JSON-RPC 2.0 (`protocolVersion: "2025-11-25"`).

> **Safety reminder:** `mcp-serve` enforces workspace-relative path checks and secret redaction, not OS process isolation. Use disposable workspaces with test data, prefer `--read-only` by default, and obtain external user consent before enabling writes with `--allow-stage`.

---

## Invocation & Modes

```text
mnai mcp-serve [--workspace DIR] [--read-only | --allow-stage] [--max-calls N] [--raw-parity]
```

| Flag | Effect |
| :--- | :--- |
| `--workspace DIR` | Changes working directory to `DIR` before serving (must be valid UTF-8, `< 1024` bytes, no control characters, and neither `DIR` nor the resolved CWD may match a secret path such as `.ssh`/`.aws`/`.gnupg`; prints `ERR_WORKSPACE` and exits `2` otherwise). Also clears `./mnai` root-symlink self-exclusion. |
| `--read-only` | Zero-write mode. Exposes only the **8 read-only tools** (`workspace_read`, `workspace_search`, `workspace_list`, `workspace_query`, `workspace_diff`, `workspace_guard_scan`, `workspace_diagnostics`, `workspace_sanitizer`) and denies `workspace_stage_edit` and `workspace_checkpoint`. Mutually exclusive with `--allow-stage`. |
| *(default: neither flag)* | Advertises all **10 tools**. Allows `workspace_stage_edit` with `"dry_run": true` (preview only), **denies** `"dry_run": false` with `-32001 DENY`, and **allows** `workspace_checkpoint` (which creates `.mnai-stage/` and writes `.mnai-stage/checkpoint.json`). |
| `--allow-stage` | Advertises all **10 tools** and authorizes `workspace_stage_edit` with `"dry_run": false` for the lifetime of that process (still writes only under `.mnai-stage/`, never live files). Mutually exclusive with `--read-only`. |
| `--max-calls N` | Optional per-process call budget (`N >= 1`; `--max-calls 0` exits `2` with `ERR_ARGS`). By default, sessions run persistently without an abrupt call cliff. When set, calls beyond `N` fail with `-32001 DENY`. |
| `--raw-parity` | Returns the raw CLI JSON object directly as `result` instead of wrapping it in the default MCP `CallToolResult` envelope (`content` + `structuredContent` + `isError`). |

Invalid flag combinations (such as passing both `--read-only` and `--allow-stage` or duplicate flags) exit `2`.

---

## Supported JSON-RPC Methods

Communication uses **one JSON-RPC 2.0 object per newline-terminated line** on `stdin`/`stdout` (a final unterminated frame at EOF is also accepted).

### 1. `initialize`

Returns fixed `2025-11-25` protocol metadata along with concise agent `instructions`:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-11-25",
    "supportedVersions": ["2025-11-25"],
    "serverInfo": {"name": "mnai", "version": "0.5.0"},
    "capabilities": {"tools": {}},
    "instructions": "Batch calls: workspace_read(reads[]), workspace_search(searches[],regex,glob,group_by), workspace_query(queries[],aggregates,order_by), workspace_stage_edit(files[],include_diff,checkpoint). Use workspace_diagnostics for gcc/clang/build text or JSONL logs. Relative paths only."
  }
}
```

### 2. `notifications/*`

ID-less JSON-RPC notifications whose method starts with `notifications/` (such as `notifications/initialized`) are accepted silently with no response.

### 3. `ping`

Returns `"result": {}`.

### 4. `tools/list`

Returns tool definitions with compact JSON Schema `inputSchema` (`additionalProperties: false`, total `tools/list <= 6,500 B` and combined `<= 7,000 B`) and minimal MCP tool annotations:
- Read-only tools (8): `{"readOnlyHint":true,"openWorldHint":false}`
- Staging/checkpoint tools (2): `{"destructiveHint":false,"openWorldHint":false}`
- Operator commands (`stage-status`, `apply`, `discard`, `hook`) are **strictly CLI-only** and never exposed over MCP.

### 5. `tools/call`

Accepts `params: {"name": "<tool>", "arguments": {...}}` plus optional `_meta` object (ignored cleanly for MCP `2025-11-25` metadata compatibility).

Default response envelope (`CallToolResult`, where `content[0].text` is the exact JSON serialization of `structuredContent`):

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"status\":\"ALLOW\",\"path\":\"notes.txt\",\"content\":\"alpha\\n\",\"lines\":1,\"total_lines\":3,\"start_line\":1,\"end_line\":1,\"bytes\":6,\"total_bytes\":24,\"redacted\":false,\"sha256\":\"...\"}"
      }
    ],
    "structuredContent": {
      "status": "ALLOW",
      "path": "notes.txt",
      "content": "alpha\n",
      "lines": 1,
      "total_lines": 3,
      "start_line": 1,
      "end_line": 1,
      "bytes": 6,
      "total_bytes": 24,
      "redacted": false,
      "sha256": "..."
    },
    "isError": false
  }
}
```

---

## Advertised Tool Reference

| Tool Name | Available In | Required Arguments | Optional Arguments | Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `workspace_read` | All modes | `path` **or** `reads[]` (1–16 items) | `start_line` (`>=1`), `end_line` (`>=1`) | Read strict UTF-8 file (up to 64 KiB full, or 16 MiB ranged slice) or batch up to 16 slices under a shared 64 KiB cap; mixed batches return per-item zero-oracle `DENY` on canonical secrets while all-secret batches return hard `-32001 DENY`; redacted files emit `"sha256":"[REDACTED]"` |
| `workspace_search` | All modes | `pattern`, `patterns[]` (1–16), **or** `searches[]` (1–8) | `path`, `glob`, `exclude_glob`, `regex` (bool, Thompson NFA `<= 256` states, post-redaction), `ignore_case`, `whole_word`, `group_by` (`"file"`/`"match"`), `cursor`, `compact` (default `true`), `count_only`, `include_total_count`, `context_lines` (`0..20`) | Stream-search UTF-8 files (up to 16 MiB) with brace globs (`**/*.{c,h}`), exact `total_matches`/`total_occurrences`/`scan_complete` on page 1, auto `file_counts` when paginated, and zero-match `regex_suspected` hint |
| `workspace_list` | All modes | *(none; `arguments` optional)* | `path`, `glob`, `extensions[]`, `summary_only` (bool), `cursor` | Sorted file inventory (128 entries/page) with bytes, lines, UTF-8 flag, SHA-256 — or single-call `summary_only` extension/directory totals |
| `workspace_query` | All modes | `path` **or** `queries[]` (1–16) | `format`, `delimiter`, `has_header`, `headers[]`, `array_path`, `filters[]` (`eq`/`ne`/`eq_ci`/`contains`/`icontains`/`exact_contains`/`starts_with`/`in`/`gt`/`gte`/`lt`/`lte`/`num_eq`/`num_ne`/`is_null`/`not_null`/`len_*`/`array_contains`), `group_by`, `aggregates[]` (SQL strings/objects), `order_by`, `select[]`, `limit` (`0..200`), `offset`, `count_only`, `schema_only` (`column_types` + redacted `sample_row`) | Deterministically query CSV/TSV/DSV, JSON, or JSONL up to 4 MiB under a 64 KiB cap with exact 64-bit integers, closed-oracle redaction (including within-row PEM), and per-item zero-oracle `DENY` on mixed secret batches |
| `workspace_diff` | All modes | `path` **or** `paths[]` (1–16) | `target_path`, `base`, `target`, `max_bytes`, `compact` (bool) | Secret-redacted multi-hunk unified review diff, batched staged diffs (`paths[]`), or SHA-256-verified compact edit review against `.mnai-stage/` proposal, `target_path`, or inline `base`/`target` |
| `workspace_guard_scan` | All modes | `path` **or** `paths[]` (1–16) | *(none)* | Stream-scan one or up to 16 paths for denied paths or secret prefixes (`secret_kinds` + SHA-256). Returns normal tool result with `"status":"BLOCKED"` on secret file content or denied path; if a requested path itself contains a secret prefix, the bridge gate blocks the frame with `-32001 DENY` |
| `workspace_diagnostics` | All modes | `path` **or** `source` | `format` (`"auto"`/`"jsonl"`/`"compiler_text"`), `severity`, `code`, `glob`, `limit`, `action` (`"summarize"` or `"expand"`), `expected_sha256` | Auto-detects lossless JSONL (`diagnostic-lines-v1`, byte-exact `--expand`) vs. plain-text compiler logs (`compiler-text-v1`: GCC/Clang/MSVC/rustc/Go/tsc/ruff) with ANSI stripping before redaction, `by_code`, `by_file`, and `distinct_files_by_extension` |
| `workspace_sanitizer` | All modes | `path` **or** `source` | *(none)* | Reduce ASan/UBSan/TSan/LSan crash traces to error kind, fault op, and compact stack frames with absolute host paths stripped |
| `workspace_stage_edit` | Default (`dry_run: true` only) & `--allow-stage` | `dry_run` (bool) and either (`path` + `content`/`edits[]`) **or** `files[]` (1–16 items) | `expected_base_sha256` (`<64-hex>` or `"absent"`), `include_diff` (bool), `checkpoint` (bool) | Preview (`dry_run: true`) or atomically stage single-file or multi-file (`files[]`) UTF-8 edits under `.mnai-stage/` (live files untouched) with two-phase rollback, deterministic `stage_receipt`, replay-verified diffs, and single atomic checkpoint |
| `workspace_checkpoint` | Default & `--allow-stage` | *(none; `arguments` optional)* | *(none)* | Double-scan full workspace + staged proposals and write `.mnai-stage/checkpoint.json` (any workspace symlink fails with `-32002 INCOMPLETE_OR_UNSTABLE_CHECKPOINT`) |

**Silent synonym aliases & repairable errors (`v0.5.0`):** Common parameter synonyms (`sort_by`/`sort` -> `order_by`, `include_glob`/`file_glob` -> `glob`, `case_insensitive` -> `ignore_case`, `max_results`/`head_limit`/`max_count` -> `limit`, `group_matches` -> `group_by`, `=`/`==`/`!=`/`>`/`>=`/`<`/`<=` -> `eq`/`ne`/`gt`/`gte`/`lt`/`lte`, `query`/`pat` -> `pattern`, `session_checkpoint` -> `workspace_checkpoint`) are normalized automatically; unrecognized argument keys return `-32602` with `data.unknown_arg` and `data.valid` so clients can self-correct in one turn. See `examples/profiles/` in the repository for turnkey Claude Code, Antigravity (`agy`), and Codex CLI profiles (note that for `agy`, `.agents/hooks.json` executes with OS CWD set to `.agents/`, so `"command": "mnai ..."` requires `mnai` on `PATH` or an absolute binary path).

> **Note on `workspace_stage_edit` payload size over stdio:** Because every **inbound** MCP request line is bounded by `64 KiB` (`65,536` bytes total including JSON wrapper and escaping), use compact `edits[]` patches (`{start_line, end_line, replacement}` or single-match `{old_text, new_text}`) when patching larger existing files (up to `1 MiB` live base) without re-sending the whole file body. For full-file replacement proposals larger than the `64 KiB` request frame (up to `1 MiB`), use the CLI `mnai stage PATH --from-file FILE`.

---

## Strict Grammar, Frame Limit & Optional Call Cap

Every `tools/call` passes through a full recursive JSON parser (`O(N)` duplicate-key rejection) and the 6-predicate gate (`mnai_eval_tool_gate`):

1. **Inbound frame size & encoding:** Each stdin line must be valid UTF-8, contain no NUL bytes, and be `<= 65,536` bytes (`MNAI_MAX_FRAME_LEN`, excluding `\n`, including `\r` if present). Oversized, NUL-bearing, or invalid-UTF-8 frames return `-32001 DENY`.
2. **Strict request grammar:** Requests must include `"jsonrpc": "2.0"`, a bounded string or signed 64-bit integer `"id"` (unless an ID-less `notifications/*` frame), valid `"method"`, and no duplicate or unknown keys in request/argument objects (JSON string escapes reject `\u0000`).
3. **Secret-clean inbound frames (raw + unescaped):** Both the raw request line and every parsed JSON string value (catching Unicode escapes such as `\u0067hp_...`) are checked; recognized secret prefixes fail closed with `-32001 DENY`.
4. **Persistent sessions (optional `--max-calls N`):** Without `--max-calls`, `mcp-serve` does not impose an abrupt 19-call cliff on long-lived sessions. When `--max-calls N` is passed, schema-valid `tools/call` requests beyond `N` return `-32001 DENY` (while `initialize`, `ping`, `tools/list`, and `notifications/*` remain unaffected).

### Error Codes

| Code | Message(s) | Cause |
| :---: | :--- | :--- |
| `-32600` | `DENY`, `INVALID_REQUEST` | Malformed JSON, `id`, or `method`, or invalid top-level fields on `initialize`/`ping`/`tools/list` |
| `-32601` | `METHOD_NOT_FOUND` | Unsupported JSON-RPC method (for requests with a non-null `id`) |
| `-32602` | `INVALID_ARGUMENTS` | Missing, duplicated, wrong-type, or unknown keys in `tools/call` |
| `-32001` | `DENY`, `READ_LIMIT`, `ERR_REVIEW_SIZE_LIMIT`, `ERR_BASE_UNAVAILABLE`, `ERR_STALE_REVISION`, `ERR_INVALID_PROPOSAL`, `INTERNAL_ERROR` | Gate denial (path, symlink, raw or escaped secret in inbound frame, read-only/stage permission, `--max-calls` cap, inbound frame > 65,536 bytes) or policy/revision/read-limit failure |
| `-32002` | `IO_OR_NOT_FOUND`, `INCOMPLETE_OR_UNSTABLE_CHECKPOINT` | File not found, invalid UTF-8 / NUL byte during read, I/O error, or incomplete/unstable workspace checkpoint (e.g., workspace symlinks, depth/file limit, concurrent modification) |

---

## Reproducible Smoke Test

Set `MNAI_BIN` to your built or downloaded `mnai` binary and run in a fresh temporary workspace:

```sh
MNAI_BIN=/absolute/path/to/mnai
MCP_DEMO="$(mktemp -d)"
printf 'alpha\nbeta needle\ngamma\n' > "$MCP_DEMO/notes.txt"
printf 'k,v\na,1\nb,2\n' > "$MCP_DEMO/data.csv"

printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25"}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
  '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"workspace_list","arguments":{}}}' \
  '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"workspace_search","arguments":{"pattern":"needle"}}}' \
  '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"workspace_read","arguments":{"path":"notes.txt","start_line":2,"end_line":2}}}' \
  '{"jsonrpc":"2.0","id":6,"method":"tools/call","params":{"name":"workspace_query","arguments":{"path":"data.csv","filters":[{"field":"k","op":"eq","value":"b"}]}}}' \
| "$MNAI_BIN" mcp-serve --workspace "$MCP_DEMO" --read-only
```

---

## Example Host Configuration

Most stdio-capable MCP clients accept a command + arguments array. Prefer `--read-only` unless your host explicitly manages per-edit human approval for staged proposals:

```json
{
  "mcpServers": {
    "mnai": {
      "command": "/absolute/path/to/mnai",
      "args": ["mcp-serve", "--workspace", "/absolute/path/to/workspace", "--read-only"]
    }
  }
}
```

To permit staged proposals in `.mnai-stage/` (still leaving live files untouched for human review), swap `--read-only` for `--allow-stage`.

---

## Getting Best Performance (Batching & Strict Zero-Shell Mode)

- **Strip redundant built-in shell/file tools when your host supports it:** Hiding built-in tools from the model prompt avoids both re-sending unused built-in tool schemas on every turn and wasting retry turns on runtime hook denials while enforcing a strict zero-shell boundary—see [Benchmarks](https://github.com/jamese24/mnai/wiki/Benchmarks) for the measured `NC` control delta and cross-harness tool-stripping analysis.
- **Explicitly allow `mcp__<server-name>` in headless Claude Code sessions:** Observed on a fresh Claude Code (`2.1.351`) installation, `--permission-mode bypassPermissions` in `-p` mode denied `mcp__` tool calls instead of approving them. Scope permissions explicitly to the configured server name (`mcp__mnai` for the `"mnai"` config above, or `mcp__<your-server-name>` if you choose another key) with `--allowedTools`:

```sh
claude --tools "" \
  --mcp-config /path/to/mcp.json \
  --strict-mcp-config \
  --allowedTools mcp__mnai \
  -p "Audit this workspace using the available mnai tools."
```

- **Batch multi-file calls & use atomic staging:** Since `v0.3.0`, `initialize.instructions` automatically guides agents to batch `workspace_read(reads=[...])`, `workspace_query(queries=[...])`, `workspace_search(patterns=[...], include_total_count=true)`, and `workspace_guard_scan(paths=[...])`, use `workspace_diagnostics` / `workspace_sanitizer` for build and crash logs, and combine staging + diff + checkpoint into a single `workspace_stage_edit(edits=[...], dry_run=false, include_diff=true, checkpoint=true)` call.

---

## Notes on Protocol Semantics

- **Tool error signaling:** Operation failures return JSON-RPC `error` objects (`-32001`/`-32002`) rather than `CallToolResult` with `"isError": true`.
- **Single-version protocol response:** `initialize` always responds with `"protocolVersion": "2025-11-25"` and `"supportedVersions": ["2025-11-25"]`.
