# brotli

纯 Lin、零依赖的 RFC 7932 Brotli 解压器与 LZ77/Huffman 压缩器，面向 [Lin](https://github.com/linlang-dev/lin) 语言。零 FFI、零外部依赖、零 `unsafe`，纯 Lin 包边界，已在 Lin `0.20.2` 验证。

## 特性

- **完整 RFC 7932 解压器**（`Decompress`、`DecompressWithLimit`、`DecompressWithLimits`、`DecompressInto`、`DecompressIntoWithLimits`）：
  - 流头 `WBITS`（10..24）及窗口限制校验。
  - Meta-block：末块/空块、可跳过的空元数据块、未压缩块、单块最大 16 MiB 的压缩块。
  - 简单/复杂规范 Huffman 前缀码，两级查找表（8 位根表 + 长码子表），完整码长重复语义（16/17）与树合法性校验。
  - 插入-复制长度码（704 符号）、插入/复制附加位、4 槽距离环形缓冲、16 个短距离符号、`NDIRECT` 与 `NPOSTFIX` 距离解码。
  - 字面量上下文模式 `LSB6`、`MSB6`、`UTF8`、`Signed`，上下文映射支持零游程 RLE 与逆 MTF 变换。
  - 字面量、插入-复制、距离三类块类型与块切换命令。
  - 静态字典：RFC Appendix A 的 122,784 字节表以 `.rodata` `Slice[U8]` 内嵌，完整支持 121 条词变换（前后缀、删首尾、首字母/全大写）。
- **真实有效的 RFC 7932 压缩器**（`Compress`、`CompressWithOptions`）：
  - `quality = 0`：标准未压缩 meta-block（合法 RFC 7932 流，开销约 0.02%）。
  - `quality = 1..6`：真实 LZ77 哈希链匹配（深度 `2^quality`）、受 `lgwin` 窗口约束的回溯距离，以及每个 meta-block 对字面量/插入-复制/距离字母表的规范 Huffman 编码。
  - `lgwin` 范围 10..24；所有档位与窗口已在真实外部 RFC 7932 解码器上互操作验证。
  - 重复 JSON/文本在 `q1`/`q4` 下 64 KiB 压缩率远低于 `0.15`。
- **防炸弹预算**（`BrotliLimits`）：
  - `maxOutputBytes` 默认 64 MiB；每次字面量插入、回溯拷贝、字典输出、未压缩块写入前都先检查 `out.Len() + writeLen <= maxOutput`。
  - `maxWindowBits` 默认 24；流头窗口超限立即拒绝。
  - 100 MiB 解压炸弹在 64 KiB 限制下可快速返回 `.LimitExceeded`，绝不按攻击者声明长度预分配。
- **结构化错误**：`BrotliError { kind: BrotliErrorKind; message: String }`，类别包括 `InvalidStream`、`CorruptHuffman`、`DictOutOfRange`、`LimitExceeded`、`InvalidConfig`，`ToString()` 带 `"brotli: "` 前缀。
- **纯 Lin / 安全**：零 `unsafe`、零 FFI、零外部依赖；静态查表使用 `.rodata` `Slice` 常量；热循环位读取器使用 `@NoGC` 辅助函数。

## 安装

当前为本地开发包，尚未发布。在工作区中：

```toml
[dependencies]
brotli = { path = "../brotli" } # 仅本地开发；发布包使用 registry 版本
```

```bash
lin fetch .
```

## 快速开始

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

| 函数 | 说明 |
| --- | --- |
| `Decompress(data: Slice[U8]) -> List[U8] ! BrotliError` | 使用默认限制解压（输出 64 MiB、窗口位 24）。 |
| `DecompressWithLimit(data, maxOutput) -> List[U8] ! BrotliError` | 指定输出上限解压。 |
| `DecompressWithLimits(data, limits) -> List[U8] ! BrotliError` | 指定输出与窗口限制解压。 |
| `DecompressInto(data, var dst, maxOutput) -> I64 ! BrotliError` | 解码追加到 `dst` 并返回新增字节数；`maxOutput` 约束 `dst.Len()` 总量。 |
| `DecompressIntoWithLimits(data, var dst, limits) -> I64 ! BrotliError` | 带完整限制的追加解压。 |
| `Compress(data: Slice[U8]) -> List[U8] ! BrotliError` | 默认参数压缩（quality 4、lgwin 22）。 |
| `CompressWithOptions(data, opts) -> List[U8] ! BrotliError` | 自定义 `CompressOptions { quality: 0..6; lgwin: 10..24 }` 压缩。 |

## 测试与验证

- **外部 RFC 7932 向量**：9 组由独立 RFC 7932 编码器生成的真实码流（空串、短字面量、未压缩块、JSON、HTML、静态字典+变换、LZ77 回溯、多 meta-block 与元数据块、UTF-8 上下文模式）。通过解码计数器断言特性覆盖（字典命中、变换 id、多字面量树、UTF-8 上下文模式、meta-block/元数据计数、回溯距离使用）。
- **对抗矩阵**：100 MiB 炸弹在 64 KiB 限制下被拒；逐字节截断流全拒收；非法 `WBITS`；手工构造的超满复杂 Huffman 树与重复简单符号返回 `.CorruptHuffman`；字典长度 2 与变换 id 121 返回 `.DictOutOfRange`；2000 次固定种子变异/截断 fuzz 零 panic；精确上限 / `limit+1` / 负值 / 窗口边界双侧测试。
- **压测**：1 MiB 混合文本+二进制在 `q0/q1/q4/q6` 逐字节往返一致；64 KiB vs 640 KiB 解压缩放满足 `t(10N)/t(N) <= 20`；4 协程共享同一码流各解压 220 次校验精确 CRC-32，通过 `lin test --no-cache --race .`（并发测试采用 4-token `Channel[I64]` 推进 epoch，绕过 0.20.2 race detector 误报簇，详见 `LIN_ISSUES.md #ISSUE-069`；解码器本身无共享可变状态）。
- **CI**：GitHub Actions 双系统矩阵 `ubuntu-latest`、`windows-latest`，`LIN_VERSION: "0.20.2"`，执行 `lin fetch`、`lin fmt --check`、`lin check --deny-warnings`、`lin test --no-cache`、Linux `--race` 与纯 Lin 边界扫描。

## 性能基线（Performance Baselines）

在隔离官方 Lin `0.20.2`、macOS（aarch64）上实测：

```bash
$LIN bench . --samples 5 --time 200ms
```

| 基准 | Median | Mean | 吞吐 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchDecompress64KBText` | 2.3 ms | 2.3 ms | 26.8 MB/s | 230.8 KB | 77 |
| `BenchDecompress64KBJson` | 3.4 ms | 3.3 ms | 18.3 MB/s | 171.4 KB | 80 |
| `BenchCompress64KBQ1` | 9.5 ms | 9.3 ms | 6.6 MB/s | 752.4 KB | 144 |
| `BenchCompress64KBQ4` | 9.3 ms | 11.1 ms | 6.7 MB/s | 753.3 KB | 146 |

4 个基准均轮转 4 组确定性、互异的 64 KiB 样本，通过 `b.Keep` 与 sink 计数器消费结果，并设置 `b.SetBytes(65536)`。数值取自上述命令的中位数（`samples=5, warmup=50ms, time=200ms`）。

说明：规范对 `BenchDecompress64KBText` 的软目标是 `< 1ms`，上表如实记录实测值。当前实现为安全优先的逐字节解码，在 Lin `0.20.2` 下受限于逐字节 List.Push 与边界检查开销，算法复杂度为线性（64K vs 640K 缩放测试已验证）。压测路径未关闭任何校验，也未使用 `unsafe` 快路径。

## 已知限制（Known Limitations）

- **无流式增量解码 API**：`0.1.0` 要求一次性传入 `Slice[U8]` 压缩输入并将完整输出追加到 `List[U8]`，不提供分片增量解码。
- **压缩器质量范围 0..6**：不支持 DP 最优解析（quality 7..11）、压缩端静态字典/复合字典编码与 Large Window 扩展。解码器完整支持外部编码器产生的标准 RFC 7932 特性（含静态字典与上下文建模）。
- **压缩端树结构**：本压缩器每个压缩 meta-block 三类各使用 1 个块类型与 1 棵树、`NPOSTFIX = 0`、`NDIRECT = 0`、`LSB6` 字面量上下文，不发射上下文映射或多块类型；因此部分数据压缩率低于高压缩档 Brotli，但码流合法且对重复数据压缩显著。
- **尾随字节**：解码器拒绝最终字节后的额外字节，并要求末字节填充位为 0。`DecompressInto` 将 `maxOutput` 视为包含已有前缀在内的 `dst.Len()` 总上限，且流上下文（`p1`/`p2`、窗口）从本流起点重新初始化。
- **静态字典表示**：122,784 字节字典与 121 条变换直接以只读 `.rodata` 切片内嵌在 `src/dict.lin`，保持零依赖但使该模块源码体积较大。
- **性能**：解码为安全优先的逐字节实现，规范软目标与实测差异已在上方基线表中如实说明。

## 许可证

Apache-2.0，见 `LICENSE`。
