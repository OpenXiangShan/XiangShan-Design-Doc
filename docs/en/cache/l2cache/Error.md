# Error Handling

## Glossary of Terms

| Abbreviation | Full name                                | Descrption                                               |
| ------------ | ---------------------------------------- | -------------------------------------------------------- |
| ICache/I$    | Instruction Cache                        | L1 instruction cache                                     |
| DCache/D$    | Data Cache                               | L1 Data Cache                                            |
| L1 Cache/L1$ | Level One Cache                          | L1 Cache                                                 |
| L2 Cache/L2$ | Level Two Cache                          | L2 cache                                                 |
| L3 Cache/L3$ | Level Three Cache                        | L3 Cache                                                 |
| BEU          | Bus Error Unit                           | Bus error unit                                           |
| MMIOBridge   | Memory-Mapped I/O Bridge                 | Memory-mapped I/O bridge.                                |
| ECC          | Error Correction Code                    | Error Check Code                                         |
| SECDED.      | Single Error Correct Double Error Detect | Single-bit error correction, double-bit error detection. |
| TL           | Tile Link.                               | Tile Link Bus Protocol                                   |
| CHI.         | Coherent Hub Interface                   | CHI bus protocol                                         |

## Design specifications

- Supports ECC Check
- Support CHI DataCheck
- Support CHI Poison

## Cached access request error handling

Basic error handling logic: the Cache Level that detects the error reports it;
the error status corresponding to the address is saved/propagated.

    1. L2 Cache 将本地 Directory/DataStorage 检错结果上报至 BEU；来自下级 CHI 的 DataCheck 错误并入 denied/corrupt 传播，当前本地上报条件未直接包含该外来检查结果
    2. 对于来自 L1/L3 Cache 的请求，L2 Cache 会根据检测到的错误类型在通信中通知 L1/L3 Cache
    3. 对于来自 L1/L3 Cache 的错误数据，L2 Cache 会将错误类型记录在 meta 中


### ECC

#### ECC Check Code

L2 Cache 默认的 ECC 校验码为 SECDED。同时，L2 Cache 支持 parity、SEC 等校验码，可在 Configs
中修改，编译时进行配置。相关[校验算法参考](https://github.com/OpenXiangShan/Utility/blob/master/src/main/scala/utility/ECC.scala)

SECDED 要求对于一个 $n$ 位的数据，先取 Hamming 校验位数 $h$，使其满足 $2^h \geq n + h + 1$；完整 SECDED
还需要 1 bit 总奇偶位，因此校验位数为 $h + 1$。

#### ECC processing flow

The L2 Cache supports ECC functionality. When MainPipe refills data to Directory
and DataStorage in s3, it calculates the check codes for tag and data. The
former is stored together with the tag in the tagArray (SRAM) of the Directory,
and the latter is stored together with the data in the array (SRAM) of the
DataStorage.

1. For tags, ECC encoding/decoding is performed directly on the tag as a unit.
2. 对于 data，基于物理设计以及便于检错的需求，将 data 划分成 dataBankBits（128 bits）的单元进行 ECC 编码/解码。在
   SECDED 算法下，每个 128 bit 单元使用 9 bit 校验，编码后为 137 bit；对于 1 个 512 bit 的 cache
   line，总计使用 4 × 9 = 36 bit 校验位

当访存请求读取 SRAM 时，会同步读取出对应的校验码。MainPipe 会在 s2 和 s5 分别获得 tag 和 data 的校验结果。当 MainPipe
检测到本地 ECC 错误后，会在 s5 收集错误信息，CoupledL2 仲裁各个 Slice 的错误信号，并上报至 BEU。数据读路径返回原始数据并使用
`decode.error` 检错，没有将 `decode.corrected` 接回输出。

### Bus port

#### TL bus

When the L2 Cache receives data from L1/L3 Cache and detects an error
(denied/corrupt = 1), the MainPipe sets the tagErr/dataErr in the corresponding
meta to 1 when writing to the Directory in s3.

When the L2 Cache transmits data to L1/L3, if the L2 Cache detects an ECC error
or the corresponding meta has tagErr/dataErr = 1, the denied/corrupt signals in
the corresponding channel (e.g., D channel GrantBuffer) are set to 1; otherwise,
they are set to 0.

- Specifically, when data is returned on the TL D channel, if denied = 1, the
  corresponding corrupt must also be set to 1; in the current design, L2 Cache
  should not assume that L1 Cache holds a corresponding data copy (L1 Cache will
  directly discard the corresponding copy upon subsequent Release).

- Specifically, since the TL C channel only has a corrupt field and no denied
  field, the opcode field is used to assist in distinguishing denied/corrupt.
  For example, in
  [SinkC](https://github.com/OpenXiangShan/CoupledL2/blob/master/src/main/scala/coupledL2/SinkC.scala).
```
task.corrupt := c.corrupt && (c.opcode === ProbeAckData || c.opcode === ReleaseData)
task.denied := c.corrupt && (c.opcode === ProbeAck || c.opcode === Release)
```

#### CHI Bus

L2 Cache supports configurable Poison/DataCheck:
- Poison Field:
    - In DAT, 1 Poison bit is set for every 8 bytes.
    - The L2 Cache adopts an over-poison strategy for Poison.
    - Poison errors are not reported by the L2 Cache.

- DataCheck field:
    - In DAT, 1 DataCheck bit is set for every 8 bits.
    - In L2 Cache, DataCheck defaults to odd parity
    - In the L2 Cache, DataCheck only verifies the data and does not check the
      entire packet.
    - DataCheck 校验错误并入 corrupt 继续传播

When the L2 Cache receives data from the L3 Cache and detects an error:

1. If respErr = NDERR, the corresponding data will not be written to L2 Cache,
   but the remaining pipeline processing will be completed (for example, for
   Acquire requests from L1 Cache, L2 Cache will return data and set denied and
   corrupt to 1).
2. When respErr = NDERR/DERR, or any bit in the poison field is 1, or the
   dataCheck parity check detects an error, then MainPipe, when writing to
   Directory in s3, will set dataErr in the corresponding meta to 1.
3. DataCheck 校验出错后并入 corrupt 传播

当 L2 Cache 向 L3 Cache 传输数据时，Tag 错误和 Data 错误分别影响请求可用性与数据可信度。通用的 CHI 错误语义可映射为
NDERR 或 DERR，但不同通道和事务允许发送的响应并不相同。对有数据的 Write/Snoop 事务，当前 `TXDAT` 只发送 DERR 或 OK：

1. 当 `task.corrupt = 1` 时，respErr 为 DERR，poison 域置为全 1
2. 当 `task.corrupt = 0` 时，respErr 为 OK，poison 域置为全 0
3. dataCheck 域填充对 data 进行奇校验的校验码

因此，不能把通用的 Tag/Data 错误组合直接视为当前 `TXDAT` 实际可发送的全部响应；无数据 `TXRSP` 及其他事务需要通过各自的发送路径判断。

Coherence State Handling (RN receives a request containing NDERR):

1. For allocation transactions, L2 will process the pipeline normally, but will
   not write the data related to the NDERR request back to Directory or
   DataStorage; the cache state remains unchanged (the specific related
   transaction types are ReadClean, ReadNotSharedDirty, ReadShared, ReadUnique,
   CleanUnique, MakeUnique).
2. For release transactions, the L2 processes them normally (specific related
   transaction types include WriteBack, WriteEvictFull, Evict,
   WriteEvictOrEvict).
3. For Snoop, L2 probes L1 (ToN), replies with SnpResp_I and NDERR, and does not
   forward (does not reply with CompData) in any case; it temporarily does not
   set the corresponding L2 cache line to Invalid.
4. 对于其他事务，L2 保证相应数据缓存状态不升级

## Uncached memory access request error handling.

CoupledL2 中 MMIOBridge 会将 TL 与 CHI 之间的错误处理相关域进行转换，但自身不直接上报错误。后级 Uncache Store
会将返回的 denied/corrupt 形成 U_ECC 事件。

CHI to TL (RXDAT/RXRSP).

1. If respErr = NDERR, set denied to 1.
2. If respErr = NDERR/DERR or any bit in the poison field is 1 or dataCheck odd
   parity detects an error, then set corrupt to 1
3. Otherwise, both denied and corrupt are set to 0.

- Specifically, for RXRSP (e.g., Comp), since TL-SPEC requires certain response
  types (e.g., AccessAck) to have corrupt = 0, when respErr = NDERR/DERR, denied
  is set to 1.
- 出现错误后，应根据请求类型选择同步异常：NC/MMIO Load 的 denied 产生 Load Access Fault，仅 corrupt 产生
  Hardware Error；MMIO Store 写完成响应的 DERR/NDERR 均转成 denied，产生 Store Access
  Fault；取指路径的错误产生 Instruction Access Fault。Uncache Store 的错误还会形成 U_ECC 事件。

TL to CHI (TXDAT).

1. When corrupt = 1, set respErr to DERR and poison to all 1s
2. When corrupt = 0, set respErr to OK and poison to all 0s
3. dataCheck 域填充对 data 进行奇校验的校验码
