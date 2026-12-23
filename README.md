# brotli

Pure-Lin, zero-dependency RFC 7932 Brotli decompressor and LZ77/Huffman compressor for the [Lin](https://github.com/linlang-dev/lin) programming language. Zero FFI, zero external crates, zero `unsafe`, and a pure-Lin package boundary. Tested with Lin `0.20.2`.

## Features

- **Complete RFC 7932 decoder** (`Decompress`, `DecompressWithLimit`, `DecompressWithLimits`, `DecompressInto`, `DecompressIntoWithLimits`):
  - Stream header `WBITS` (10..24) and window enforcement.
  - Meta-blocks: last/empty, empty metadata blocks with bounds-checked skip, uncompressed blocks, and compressed blocks up to 16 MiB each.
  - Simple and complex canonical Huffman prefix codes with two-level lookup tables (root 8-bit table + long-code subtables), two-level tree validation, and full code-length repeat semantics (codes 16/17).
  - Insert-and-copy length codes (704 symbols), copy/insert extra bits, all 4 distance ring-buffer slots, 16 short distance symbols, `NDIRECT` and `NPOSTFIX` distance decoding.
  - Literal context modes `LSB6`, `MSB6`, `UTF8`, `Signed` and context maps with zero-run RLE and inverse move-to-front transform.
  - Block types and block-switch commands for literal, insert-and-copy, and distance categories.
  - Static dictionary: 122,784-byte RFC Appendix A table in `.rodata` `Slice[U8]`, all 121 word transforms (prefix/suffix, omit first/last, uppercase first/all).
- **Real RFC 7932 compressor** (`Compress`, `CompressWithOptions`):
  - `quality = 0`: standards-compliant uncompressed meta-blocks (valid RFC 7932 stream, ~0.02% overhead).
  - `quality = 1..6`: real LZ77 hash-chain match finder (depth `2^quality`) with backward distances inside the selected `lgwin` window, plus per-meta-block canonical Huffman codes over literal, insert-and-copy, and distance alphabets.
  - `lgwin` range 10..24; streams verified interoperable with a real external RFC 7932 decoder across all qualities and windows.
  - Repeating JSON/text achieves well below `0.15` compression ratio at `q1`/`q4` (64 KiB test vector).
- **Anti-bomb limits** (`BrotliLimits`):
  - `maxOutputBytes` defaults to 64 MiB; every literal insertion, backward copy, dictionary word, and uncompressed block is budget-checked with `out.Len() + writeLen <= maxOutput` **before** writing.
  - `maxWindowBits` defaults to 24; streams whose header exceeds the configured window are rejected immediately.
  - A 100 MiB decompression bomb is rejected at a 64 KiB limit rapidly (bounded loop, no pre-allocation from attacker-controlled lengths).
- **Structured errors**: `BrotliError { kind: BrotliErrorKind; message: String }` with kinds `InvalidStream`, `CorruptHuffman`, `DictOutOfRange`, `LimitExceeded`, `InvalidConfig` and `ToString()` prefixed with `"brotli: "`.
- **Pure Lin / safe**: no `unsafe`, no FFI, no external dependencies; static tables use `.rodata` `Slice` constants; streaming hot loops use `@NoGC` bit reader helpers.

## Installation

This package is local-only/work-in-progress until published. From a workspace containing `brotli/`:

```toml
[dependencies]
brotli = { path = "../brotli" } # local development only; published packages use a registry version
```

```bash
lin fetch .
```

## Quickstart

```lin
import brotli

pub fun Main() -> I64 {
	let input = "The quick brown fox jumps over the lazy dog. Repeated text repeated text.".Bytes()
	let packed = match brotli.Compress(input) {
		.Ok(v) => v
		.Err(e) => {
			Println("compress: " + e.ToString())
			return 1
		}
	}
	match brotli.Decompress(packed.AsSlice()) {
		.Ok(out) => Println("roundtrip bytes: " + out.Len().ToString())
		.Err(e) => Println("decompress: " + e.ToString())
	}
	match brotli.DecompressWithLimit(packed.AsSlice(), 65536) {
		.Ok(out) => Println("bounded bytes: " + out.Len().ToString())
		.Err(e) => Println("bounded error: " + e.ToString())
	}
	0
}
```

## API

| Function | Description |
| --- | --- |
| `Decompress(data: Slice[U8]) -> List[U8] ! BrotliError` | Decode with default limits (64 MiB output, window bits 24). |
| `DecompressWithLimit(data, maxOutput) -> List[U8] ! BrotliError` | Decode with an explicit output cap. |
| `DecompressWithLimits(data, limits) -> List[U8] ! BrotliError` | Decode with explicit output and window limits. |
| `DecompressInto(data, var dst, maxOutput) -> I64 ! BrotliError` | Append decoded bytes to `dst`; returns bytes added. `maxOutput` bounds total `dst.Len()`. |
| `DecompressIntoWithLimits(data, var dst, limits) -> I64 ! BrotliError` | Append with explicit limits. |
| `Compress(data: Slice[U8]) -> List[U8] ! BrotliError` | Encode with default options (quality 4, lgwin 22). |
| `CompressWithOptions(data, opts) -> List[U8] ! BrotliError` | Encode with `CompressOptions { quality: 0..6; lgwin: 10..24 }`. |

## Testing & Validation

- **External RFC 7932 vectors**: nine genuine byte streams produced by an independent RFC 7932 encoder (empty, short literal, uncompressed block, JSON, HTML, static dictionary + transforms, LZ77 backward copies, UTF-8 context mode, and multi-meta-block stream with metadata blocks). Feature coverage is asserted via decode counters (dictionary hits, transform id, multiple literal trees, UTF-8 context mode, metadata/meta-block counts, backward distance usage).
- **Adversarial matrix**: 100 MiB bomb rejected at 64 KiB limit; truncated stream every byte rejected; invalid `WBITS`; crafted oversubscribed complex Huffman tree and duplicate simple symbols rejected as `.CorruptHuffman`; crafted dictionary length 2 and transform id 121 rejected as `.DictOutOfRange`; 2,000 fixed-seed deterministic mutation/truncation fuzz iterations complete with zero panics; exact limit / `limit + 1` / negative / invalid window bounds tested.
- **Stress**: 1 MiB mixed text + binary round-trips byte-exact at `q0/q1/q4/q6`; 64 KiB vs 640 KiB decompression scaling satisfies `t(10N)/t(N) <= 20`; four coroutines concurrently decompress one shared stream 220 times with exact CRC-32 and pass `lin test --no-cache --race .` (the worker test uses a 4-token `Channel[I64]` epoch-sync workaround for the 0.20.2 race-detector false-positive cluster recorded in `LIN_ISSUES.md #ISSUE-069`; the decoder itself has no shared mutable state).
- **CI**: GitHub Actions matrix on `ubuntu-latest` and `windows-latest` with `LIN_VERSION: "0.20.2"`: `lin fetch`, `lin fmt --check`, `lin check --deny-warnings`, `lin test --no-cache`, Linux `--race`, and pure-Lin boundary scan.

## Performance Baselines

Measured locally with isolated official Lin `0.20.2` on macOS (aarch64):

```bash
$LIN bench . --samples 5 --time 200ms
```

| Benchmark | Median | Mean | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchDecompress64KBText` | 2.3 ms | 2.3 ms | 26.8 MB/s | 230.8 KB | 77 |
| `BenchDecompress64KBJson` | 3.4 ms | 3.3 ms | 18.3 MB/s | 171.4 KB | 80 |
| `BenchCompress64KBQ1` | 9.5 ms | 9.3 ms | 6.6 MB/s | 752.4 KB | 144 |
| `BenchCompress64KBQ4` | 9.3 ms | 11.1 ms | 6.7 MB/s | 753.3 KB | 146 |

All four benchmarks rotate four deterministic, distinct 64 KiB samples, consume results via `b.Keep` and a sink counter, and use `b.SetBytes(65536)`. Values are medians from the command above (`samples=5, warmup=50ms, time=200ms`).

Note: the spec's soft target for `BenchDecompress64KBText` is `< 1ms`. The measured value is intentionally recorded above; this clean safe byte-wise decoder is bounded by per-byte list push/bounds-check costs in Lin `0.20.2` rather than any algorithmic issue (scaling is linear, verified by the 64K vs 640K scaling test). No validation is disabled for benchmarking and no `unsafe` fast path is used.

## Known Limitations

- **No streaming/incremental decoder API**: the whole compressed input is provided as a `Slice[U8]` and the whole decoded output is appended to a `List[U8]`. Incremental chunked input/output is not exposed in `0.1.0`.
- **Compressor quality range 0..6**: no optimal parsing / DP (quality 7..11), no compound/dictionary-based encoding in the compressor, and no large-window Brotli extension. The decoder fully supports every standard RFC 7932 feature in streams produced by external encoders, including static dictionary and context modeling.
- **Encoder tree structure**: each compressed meta-block emitted by this encoder uses one block type per category, one Huffman tree per category, `NPOSTFIX = 0`, `NDIRECT = 0`, and `LSB6` literal context mode; it does not emit context maps or multiple block types, so its ratios are below high-quality Brotli encoders on some inputs even though streams are valid and compress repetitive data strongly.
- **Trailing bytes**: the decoder rejects bytes after the final stream byte and requires zero fill bits in the last byte. `DecompressInto` treats `maxOutput` as a cap on the total destination list length including pre-existing prefix bytes, and decoded stream context (`p1`/`p2`, window) starts fresh at the stream boundary.
- **Static dictionary representation**: the 122,784-byte dictionary and 121 transforms are embedded directly in `src/dict.lin` as immutable `.rodata` slices; this keeps the package zero-dependency at the cost of a larger source file for that module.
- **Performance**: decompression is byte-wise and prioritizing safety/limits; soft µs targets from higher-level specs are recorded honestly in the baseline table above.

## License

Apache-2.0. See `LICENSE`.
