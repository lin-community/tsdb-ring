# tsdb-ring

Pure-Lin, zero-dependency, fixed-capacity ring compression buffer for single-series edge and IoT time-series telemetry.

- **Gorilla XOR `F64` compression**: Lossless bit-level round-trip for IEEE-754 floats (including `+0.0`, `-0.0`, subnormals, `±Inf`, finite extremes, and distinct `NaN` payloads).
- **Delta-of-Delta timestamp encoding**: Gorilla variable-length prefix coding (`1 / 9 / 12 / 16 / 68` bits) with wrapping mod-`2^64` arithmetic so any monotonic `I64` pair is lossless.
- **Deterministic fixed memory**: All backing storage is pre-allocated in `TsdbRing.New`. `Push`, `QueryRange`, and `Stats` allocate **0 bytes** in the hot path when callers reuse output lists.
- **Block ring overwrite**: When the active block fills, the ring rotates to the next block slot and overwrites the oldest block cleanly with zero stale-bit bleed.
- **`@NoGC` codec core**: `src/bits.lin` carries `@file:NoGC` with stack-allocated `EncodedBits` (no heap buffers, no FFI).

Built for [Lin](https://github.com/linlang-dev/lin) `>= 0.20.0`.

## Quick Start

```lin
import tsdb_ring

fun Example() -> Unit ! tsdb_ring.TsdbError {
	var ring = tsdb_ring.TsdbRing.New(16, 4096)!
	ring.Push(1700000000000, 22.5)!
	ring.Push(1700000001000, 22.5)!
	ring.Push(1700000002000, 22.75)!

	var outTs = List[I64].New()
	var outVals = List[F64].New()
	let count = ring.QueryRange(1700000000000, 1700000002000, var outTs, var outVals)

	let stats = ring.Stats()
	// count == 3, stats.points == 3, stats.ratio < 1.0
	ring.Verify()!
	.Ok(.())
}
```

## Public API

- `TsdbErrorKind`: `OutOfOrder`, `InvalidConfig`, `Full`, `Corrupt`
- `TsdbError`: `{ kind: TsdbErrorKind; message: String }` with `ToString`
- `TsdbStats`: `{ points: I64; rawBytes: I64; compressedBytes: I64; ratio: F64; overwrittenBlocks: I64 }`
- `TsdbRing.New(blockCount: I64, blockCapBytes: I64) -> TsdbRing ! TsdbError`
- `TsdbRing.Push(var self, tsMs: I64, value: F64) -> Unit ! TsdbError`
- `TsdbRing.QueryRange(self, fromMs: I64, toMs: I64, var outTs: List[I64], var outVals: List[F64]) -> I64`
  - Appends matching points (`fromMs <= ts <= toMs`) into `outTs`/`outVals`. Call `.Clear()` before reusing output lists across queries.
- `TsdbRing.Stats(self) -> TsdbStats` (O(1), `@NoGC`)
- `TsdbRing.Verify(self) -> Unit ! TsdbError` (decodes and verifies all active blocks and aggregate stats)

## Compression & Error Semantics

- Timestamps must be monotonically non-decreasing (`tsMs >= lastTs`); earlier timestamps return `.OutOfOrder` without mutating the ring.
- `blockCount <= 0`, `blockCapBytes <= 0`, `I64` overflow, or total size above the 256 MiB safety cap return `.InvalidConfig`.
- `blockCapBytes` in `1..15` is accepted by `New`, and `Push` returns `.Full` because the uncompressed first point of a block requires 16 bytes (64-bit timestamp + 64-bit value).
- `100,000` smooth IoT telemetry points (`1,600,000` raw bytes) compress to `71,599` bytes (`ratio = 0.0447`, ~22.3x compression) with exact bit-for-bit round-trip.

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on `lin 0.20.2` (`aarch64-macos`, `samples=5`, `warmup=50ms`, `time=200ms`):

| Benchmark | Median | +/- | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchPushSmooth10k` | 3.1 ms | 17.2% | 3.3 ms | 49.8 MB/s | 0 B | 0 |
| `BenchPushRandom10k` | 8.0 ms | 14.3% | 7.8 ms | 19.0 MB/s | 0 B | 0 |
| `BenchQueryRange10k` | 5.5 ms | 10.7% | 5.8 ms | 27.5 MB/s | 0 B | 0 |
| `BenchStats` | 81.8 ns | 19.4% | 88.3 ns | - | 0 B | 0 |

## Known Limitations

- Single-series, fixed-capacity in-memory buffer only; out-of-order ingestion and SQL queries are not supported.
- Full `lin check --bare --deny-warnings` CI gating is deferred on `Lin 0.20.2` due to upstream `#ISSUE-048` (hosted `--bare` still injects `@file:Bare` with `HAS_GC=true`); the codec module is verified with `@file:NoGC` and 0-alloc `@Bench` measurements instead.
- `F64ToBits` / `BitsToF64` use `core.mem.BitCast` inside `src/bits.lin` because `Lin 0.20.2` does not expose a safe `F64.ToBits()` primitive; this is pure value bit-reinterpretation with zero pointers and zero FFI.

## License

Apache-2.0. See [LICENSE](LICENSE).
