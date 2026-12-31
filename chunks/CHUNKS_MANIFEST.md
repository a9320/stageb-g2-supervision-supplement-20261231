# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，13650 字节，SHA-256 `876e785f9a4b68b1ceaa5d88c9602450ef8478a5e75c7a3c22eccf5e03977e90`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 18200 个字符的 base64 串；`base64.b64decode(...)` 后应为 13650 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `4ab8f0838bc1a8e914ac800a022587260d7263a5891502d3cc9063e8b74d915c` | 6000 | `f06f0fec4f3fadacca6a66d54dd9ccbb806e2d08ef3fd4f4c693a68eeee08878` |
| `part02.txt` | 8000 | `0de16d4fc6efdfb60bad9eb25a5a868462ce5b308057001b3268ac904d9b3022` | 6000 | `0c85212fa30655aa60bd6e326b2d2b550e184aa71429be81bc3ef397a171e91a` |
| `part03.txt` | 2200 | `f182e8aa73065f7988796c6b3b46f1dcb5c3223aa5e6531a5d4c9ea0b61ee89f` | 1650 | `7c763851d0b77515164af28bd39dcdf31fd6f838228eeb2cf3ed03f315234520` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "4ab8f0838bc1a8e914ac800a022587260d7263a5891502d3cc9063e8b74d915c", "decoded_bytes": 6000, "decoded_sha256": "f06f0fec4f3fadacca6a66d54dd9ccbb806e2d08ef3fd4f4c693a68eeee08878"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "0de16d4fc6efdfb60bad9eb25a5a868462ce5b308057001b3268ac904d9b3022", "decoded_bytes": 6000, "decoded_sha256": "0c85212fa30655aa60bd6e326b2d2b550e184aa71429be81bc3ef397a171e91a"}, {"part": "part03.txt", "chars": 2200, "text_sha256": "f182e8aa73065f7988796c6b3b46f1dcb5c3223aa5e6531a5d4c9ea0b61ee89f", "decoded_bytes": 1650, "decoded_sha256": "7c763851d0b77515164af28bd39dcdf31fd6f838228eeb2cf3ed03f315234520"}]
```

