# tsdb-ring

纯 Lin、零依赖、固定容量的单序列边缘/物联网时序环形压缩缓冲库。

- **Gorilla XOR `F64` 压缩**：IEEE-754 双精度浮点数无损位级往返（完整保留 `+0.0`、`-0.0`、次正规数、`±Inf`、极值以及不同的 `NaN` 载荷）。
- **Delta-of-Delta 时间戳变长编码**：Gorilla 前缀编码（`1 / 9 / 12 / 16 / 68` 位），采用模 `2^64` 回绕算术，任意单调 `I64` 时间戳跨度均可无损恢复。
- **确定性固定内存**：全部底层存储均在 `TsdbRing.New` 中一次性预分配；调用方复用输出列表时，`Push`、`QueryRange`、`Stats` 在热路径上 **0 堆分配**。
- **分块环形覆写**：当前块写满后轮转至下一块槽位，并干净覆写最老块（字节边界重写，旧块比特绝不串入新块）。
- **`@NoGC` 编解码核心**：`src/bits.lin` 标注 `@file:NoGC`，基于栈上 `EncodedBits` 位缓冲实现，零 FFI。

适配 [Lin](https://github.com/linlang-dev/lin) `>= 0.21.0`。

## 快速上手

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

## 公开 API

- `TsdbErrorKind`：`OutOfOrder`、`InvalidConfig`、`Full`、`Corrupt`
- `TsdbError`：`{ kind: TsdbErrorKind; message: String }`，实现 `ToString`
- `TsdbStats`：`{ points: I64; rawBytes: I64; compressedBytes: I64; ratio: F64; overwrittenBlocks: I64 }`
- `TsdbRing.New(blockCount: I64, blockCapBytes: I64) -> TsdbRing ! TsdbError`
- `TsdbRing.Push(var self, tsMs: I64, value: F64) -> Unit ! TsdbError`
- `TsdbRing.QueryRange(self, fromMs: I64, toMs: I64, var outTs: List[I64], var outVals: List[F64]) -> I64`
  - 将满足 `fromMs <= ts <= toMs` 的数据点追加写入 `outTs`/`outVals`；复用输出列表前请先调用 `.Clear()`。
- `TsdbRing.Stats(self) -> TsdbStats`（O(1)，`@NoGC`）
- `TsdbRing.Verify(self) -> Unit ! TsdbError`（解码并校验所有活跃块的比特流与聚合统计一致性）

## 压缩与错误语义

- 时间戳须单调不减（`tsMs >= lastTs`）；更早的时间戳直接返回 `.OutOfOrder`，不会修改缓冲状态或触发块轮转。
- `blockCount <= 0`、`blockCapBytes <= 0`、`I64` 溢出或总容量超过 256 MiB 安全上限时返回 `.InvalidConfig`。
- `blockCapBytes` 在 `1..15` 时 `New` 可成功创建，后续 `Push` 返回 `.Full`（每块首点需无压缩存放 16 字节：64 位时间戳 + 64 位浮点值）。
- `100,000` 条平滑物联网遥测样本（原始 `1,600,000` 字节）实测压缩后为 `71,599` 字节（`ratio = 0.0447`，约 22.3× 压缩），且全量位级无损往返一致。

## 性能基线（Performance Baselines）

在 `lin 0.20.2`（`aarch64-macos`、`samples=5`、`warmup=50ms`、`time=200ms`）下执行 `lin bench . --samples 5 --time 200ms` 实测：

| 基准测试 | Median | +/- | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchPushSmooth10k` | 3.1 ms | 17.2% | 3.3 ms | 49.8 MB/s | 0 B | 0 |
| `BenchPushRandom10k` | 8.0 ms | 14.3% | 7.8 ms | 19.0 MB/s | 0 B | 0 |
| `BenchQueryRange10k` | 5.5 ms | 10.7% | 5.8 ms | 27.5 MB/s | 0 B | 0 |
| `BenchStats` | 81.8 ns | 19.4% | 88.3 ns | - | 0 B | 0 |

## 已知限制（Known Limitations）

- 仅支持单序列定长内存环形缓冲；不支持乱序补点与 SQL 查询引擎。
- 在 `--bare` 模式下，`src/ring.lin` 通过 `@file:When(BuildTarget.HAS_GC)` 隔离；`@file:NoGC` 编解码核心（`src/bits.lin`）与错误类型（`src/errors.lin`）直接通过 `lin check --bare --deny-warnings .`。
- `Lin 0.20.2` 尚未提供安全的 `F64.ToBits()` 原语，`src/bits.lin` 中的 `F64ToBits`/`BitsToF64` 使用 `core.mem.BitCast` 进行纯值位重解释（零裸指针、零 FFI）。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
