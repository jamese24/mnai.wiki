# Format 1B Compact Store & Reference Decoder

**Format 1B** is a minimal, deterministic, checksummed binary container for strict UTF-8 text payloads. Its specification ([FORMAT_SPEC.md](https://github.com/jamese24/mnai/blob/main/FORMAT_SPEC.md)) is dedicated to the public domain under **CC0-1.0**.

---

## Binary Layout

Every Format 1B file consists of a fixed **40-byte header** immediately followed by `N` bytes of strict UTF-8 payload:

```text
Offset      Size     Field            Description
----------  -------  ---------------  ------------------------------------------------
0..3        4 B      Magic            4D 4E 01 00  ("MN\x01\x00", MN = machine-native)
4..7        4 B      Payload Length   Big-endian unsigned 32-bit integer N
8..39       32 B     Payload Digest   Raw 32-byte SHA-256 digest of payload[0..N-1]
40..40+N-1  N B      Payload          Strict UTF-8 bytes (0-byte payload allowed)
```

### Normative Validation Rules

A compliant decoder **must reject** any input where:

1. Total length is `< 40` bytes or `Magic != 4D 4E 01 00`.
2. Total file length does not equal `40 + N` exactly (both truncated inputs and trailing bytes after `40 + N` must fail).
3. `Payload` is not valid UTF-8 (overlong encodings, UTF-16 surrogates `U+D800..U+DFFF`, and scalars above `U+10FFFF` are rejected).
4. `SHA-256(Payload)` does not equal bytes `8..39`.

### Implementation Notes (`mnai.c` vs. `reference_decoder.py`)

- **Payload size cap:** `mnai.c` caps `N` at **`MNAI_PAYLOAD_MAX = 0x3FFFFFFF`** (`1,073,741,823` bytes, ~1 GiB). `reference_decoder.py` reads the full file into memory and accepts the format's unsigned 32-bit `N` up to available memory.
- **Secret filtering on pack and unpack:** `mnai fold` and text-mode `mnai checkpoint` reject payloads containing recognized secret prefixes (exit `1`), and `mnai unfold` (`resume`/`decode`) also refuses to emit unpacked payloads containing recognized secret prefixes (exit `2`, zero output — see [Security Boundaries and Design](https://github.com/jamese24/mnai/wiki/Security-Boundaries-and-Design)).
- **0-byte payloads:** `N = 0` (SHA-256 `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`) is valid and supported by both `mnai` and `reference_decoder.py`.
- **Memory & file permissions:** `mnai unfold` validates the container in memory before emitting stdout or writing `OUTFILE`. Output files created by `fold` and `unfold` on POSIX use mode `0600` (`mkstemp` + `link`).

---

## Packing & Unpacking with `mnai`

### Pack a File (`fold`)

```sh
"$MNAI" fold notes.txt notes.bin
# Prints 64-char SHA-256 hex digest of notes.txt on stdout
```

If `OUTFILE` is omitted, `fold` writes to `store.bin` in the current working directory. `OUTFILE` must not already exist.

### Pack a Text String (`checkpoint TEXT [OUTFILE]`)

```sh
"$MNAI" checkpoint "release note snapshot" note.bin
```

> **Tip:** Make sure `TEXT` does not begin with `-` (flag-prefixed arguments invoke workspace checkpoint mode).

### Verify & Unpack (`unfold` / `resume` / `decode`)

Write unpacked UTF-8 payload to a fresh destination file (no-clobber — fails if `restored.txt` already exists; destination write failure exits `255` on POSIX):

```sh
"$MNAI" unfold notes.bin restored.txt
```

Or stream verified UTF-8 bytes directly to stdout:

```sh
"$MNAI" unfold notes.bin
```

`resume` and `decode` are exact command aliases for `unfold`.

---

## Independent Verification (`reference_decoder.py`)

The source repository includes a standalone Python 3 decoder (`reference_decoder.py`, standard library only, Apache-2.0) so you can cross-check any container produced by `mnai` without trusting the C binary:

```sh
# Verify magic, exact length, strict UTF-8, and SHA-256; prints hex digest on stdout (exit 0)
python3 "$MNAI_REPO/reference_decoder.py" --verify notes.bin

# Verify and emit exact payload bytes to stdout (exit 0)
python3 "$MNAI_REPO/reference_decoder.py" --render notes.bin
```

Exit codes of `reference_decoder.py`:
- `0`: Container is valid (and digest or payload was emitted).
- `1`: Container failed validation (bad magic, truncated/trailing bytes, invalid UTF-8, or SHA-256 mismatch) — or missing/unreadable input file (which raises an uncaught `OSError` traceback with exit `1`).
- `2`: Wrong command-line arguments.

### Verified Negative Cases

Both `mnai unfold` and `reference_decoder.py --verify` are tested in `tests/test_mnai.py` to reject all four corruption classes identically:
1. Truncated payload (last byte dropped)
2. Trailing extra byte appended after payload
3. Corrupted digest byte in the 32-byte SHA-256 header (`raw[8] ^ 0xFF`)
4. Valid header + valid SHA-256 wrapping non-UTF-8 bytes (`0xFF 0xFE 0xFD`)
