# 3FS 数据一致性校验机制

3FS 使用 **CRC32C**（Castagnoli 变体）作为主要校验算法，实现了端到端的数据完整性保护。

## 校验算法

- **ChecksumType 枚举**：`NONE`、`CRC32C`（默认）、`CRC32`
- C++ 侧使用 `folly::crc32c()` / `folly::crc32c_combine()`
- Rust 侧使用 `crc32c` crate
- 校验值存储时按位取反（`~checksum.value`），展示格式为 `{}#{:08X}`

## 写路径（双重校验）

1. **客户端**发送前对写数据计算 CRC32C，附带在 `UpdateIO.checksum` 中发给存储服务
   - 代码：`src/client/storage/StorageClientImpl.cc:1878`
   - `WriteOptions.enableChecksum` 默认 `true`（始终开启）

2. **存储服务**收到后重新计算 CRC32C 并与客户端提供的比对
   - 代码：`src/storage/store/ChunkReplica.cc:193`
   - 不匹配 → `kChecksumMismatch` 错误（永久错误，客户端不重试）

3. **链式复制**中比对本地与后继节点结果 checksum
   - 代码：`src/storage/service/StorageOperator.cc:470`
   - 若发现 RDMA buffer 本地损坏 → 进程自杀（`SIGUSR2`）
   - 代码：`src/storage/service/ReliableForwarding.cc:264`

4. 写入后更新 chunk 元数据 checksum，采用四种策略：
   - **Reuse**：全 chunk 覆写，直接使用写 IO checksum
   - **Combine**：append 写，通过 `crc32c_combine` 合新旧 checksum（避免重读）
   - **Recalculate**：部分覆写，需读取前后部分重新计算
   - **None**：checksum 类型为 NONE 或空 chunk

## 读路径（服务端计算 + 客户端验证）

1. **存储服务**：
   - 全 chunk 读 → 直接返回元数据中的 checksum
   - 部分 read → 重新计算该范围的 CRC32C
   - sync 场景设置 `recalculateChecksum`，强制重算并与元数据比对，检测磁盘数据损坏
   - 代码：`src/storage/aio/BatchReadJob.cc:24`

2. **客户端**对收到的数据重新计算 CRC32C，与服务端返回的比对
   - 代码：`src/client/storage/StorageClientImpl.cc:1720`
   - 跨多 chunk 的拆分读通过 `checksum.combine()` 合并子 IO checksum
   - 代码：`src/client/storage/StorageClientImpl.cc:1630`

## 重要细节

| 项目 | 行为 |
|------|------|
| 读 checksum 默认状态 | **关闭**（`ReadOptions.enableChecksum` 默认 `false`），debug 构建中强制开启 |
| 写 checksum 默认状态 | **开启**（`WriteOptions.enableChecksum` 默认 `true`） |
| kChecksumMismatch 重试 | 不重试，归类为永久错误 |
| RPC 消息校验 | 所有 RPC 消息有 CRC32C header（低 8 位叠加 magic number `0x86`），不匹配断开连接 |
| resync 比对 | 本地与远端元数据 checksum 比较；chain version 不同 + checksum 不匹配 → 数据损坏 |
| Rust chunk engine | 若客户端 checksum 非 CRC32C，设置 `without_checksum` 由 engine 本地计算；否则严格验证 |

## Rust Chunk Engine 校验

- 代码：`src/storage/chunk_engine/src/core/engine.rs:304`
- `safe_write()`（append 写优化）：通过 `crc32c_combine` / `crc32c_append` 避免重读整 chunk
- `copy_on_write()`（部分覆写/sync）：必要时重算整 chunk checksum
- 代码：`src/storage/chunk_engine/src/alloc/chunk.rs`

## C++ ↔ Rust checksum 桥接

checksum 值在 C++/Rust 边界按位取反传递：
- C++ → Rust：`req.checksum = ~updateIO.checksum.value`（`src/storage/store/ChunkEngine.cc:42`）
- Rust → C++：`result.checksum = ChecksumInfo{ChecksumType::CRC32C, ~req.out_checksum}`（`src/storage/store/ChunkEngine.cc:66`）

## 三层完整性保护

1. **网络层**：RPC MessageHeader CRC32C（`src/common/net/MessageHeader.h`）
2. **应用层**：Chunk 数据 CRC32C（`src/fbs/storage/Common.h`）
3. **复制层**：链式复制跨目标 checksum 比对（`src/storage/service/StorageOperator.cc`）

## 管理工具

- `admin_cli checksum` 命令：从所有副本读文件并比对 checksum，可选计算 MD5
- 代码：`src/client/cli/admin/Checksum.cc`
- `admin_cli bench` 命令：写后读验证 checksum 一致性
- 代码：`src/client/cli/admin/Bench.cc`
