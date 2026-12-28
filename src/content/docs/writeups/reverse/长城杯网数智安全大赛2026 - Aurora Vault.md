---
title: "长城杯网数智安全大赛2026 - Aurora Vault"
description: "逆向 TypeFoundry 加密的 PHP 插件：解密 SC02 容器与 LLVM JIT 自定义 VM，还原 10 轮 ARX 校验并签发等价授权码。"
date: 2026-12-27
author: "AlbusPhos"
category: "Reverse"
subcategory: "PHP Loader & VM Reverse"
tags: ["reverse", "php", "llvm-jit", "vm-obfuscation", "ed25519", "chacha20", "arx", "license"]
difficulty: "Hard"
my_difficulty: "Hard"
event: "长城杯网数智安全大赛2026"
points: 287.92
first_blood: false
cve: []
vuln_type: []
technique: ["php-extension-reversing", "llvm-jit-handler-analysis", "vm-semantics-recovery", "arx-inversion", "license-forgery"]
---

## Meta Info

### Challenge Statement

> 你买过「Aurora 数据保险箱」这款 PHP 插件，厂商用商业加密器 TypeFoundry Compiler 加密后分发。现在厂商跑路，授权邮件也丢了，你的数据还锁在插件的保险库里。
>
> 手里只有部署包：foundry_loader.so 和加密后的 app.php。请为它重新签发一个授权码，打开保险库。

实际附件中加密后的 PHP 文件名为 `app_var0.php`。

### Attachments

| Filename | Size | Type | SHA256 | Notes |
| ------------- | ---------- | --------------- | ------------------ | -------------------- |
| `app_var0.php` | 68019 B | `FONDRYC` 加密容器 (PHP wrapper + `SC02`) | `cd6f4b986edc2cc9e1bfeda8f1c3829642547f71fb8f6c56a33b129b096e784b` | 加密后的 app.php，真实逻辑在自定义 VM 中 |
| `foundry_loader.so` | 1883344 B | ELF 64-bit shared object, stripped | `bd921f4e758f683f0776bc43af9284ec22cfee33a7dd0191b586e6ee48ec018c` | TypeFoundry Loader PHP 扩展，依赖 `libLLVM.so.19.1` |
| `README.txt` | 1022 B | UTF-8 text | `8509b2f99af1ecf83df4e853f5fb81c82aa13e06de06d3ace34b8a8db65bdaab` | 部署要求、授权码字母表与接口说明 |

### Remote / Target

离线 PHP 插件环境（Linux x86_64，PHP 8.4 NTS，必须禁用 OPcache）。在附件目录下验证授权码：

```bash
php -n -d extension=./foundry_loader.so -r '
require "./app_var0.php";
var_dump(tf_handle("/activate", ["license" => "2BFUFAV59MYUQDSZH9BZ"]));
'
```

输出：

```php
array(2) {
  ["ok"]=>
  bool(true)
  ["flag"]=>
  string(46) "flag{p72_s4FlsYo5KFia6N2N87GxmdH63kPlVwXPfH2m}"
}
```

### Environment

| Tool/Component | Version |
| --- | --- |
| OS | Kali GNU/Linux Rolling x86_64 |
| PHP | 8.4.28 (cli, NTS) |
| libLLVM (LLVM 19 runtime) | 19.1 |
| file | 5.47 |
| GDB | 17.1 |
| LLVM (llvm-dis-19) | 19.1.7 |
| Python | 3.14.11 |
| strace | 7.3 |

### Flag

```
flag{p72_s4FlsYo5KFia6N2N87GxmdH63kPlVwXPfH2m}
```

---

## Summary

`foundry_loader.so` 通过替换 `zend_compile_file` 劫持 `app_var0.php` 的编译，将其当作 `FONDRYC/SC02` 加密容器解析，并在 LLVM 19 ORC LLJIT 上运行一个自定义寄存器式 VM。先从 loader 自身 `.text` 与末尾 `TFCORE2` 派生主密钥，`SHA256(M)` 解密内嵌 bitcode；随后 Ed25519 验签通过后，由 `root = M XOR sc_share0` 经 HKDF-SHA256 派生密钥，用 ChaCha20-Poly1305 解出 67,779 字节 VM 载荷；动态追踪还原 handler 语义（316 个 handler 为 79 种语义 × 4 个克隆）后，得到授权码校验逻辑：20 字符按 `7+7+6` 分三段转 31 进制，与固定常量一起做 10 轮 ARX 混合并匹配 4 个目标值。对混合函数求逆后枚举三段的多个 32 位等价候选，共得到 42 个合法授权码，调用 `tf_handle('/activate', ...)` 即输出 flag。

<details>
<summary>Attack Chain Diagram</summary>

```mermaid
graph TD
    A["load foundry_loader.so + app_var0.php"] --> B["解析 FONDRYC/SC02 容器"]
    B --> C["loader .text + TFCORE2 -> master M；SHA256(M) -> LLVM bitcode"]
    C --> D["Ed25519 验签 + root=M XOR sc_share0 -> HKDF-SHA256 -> ChaCha20-Poly1305 -> VM 载荷"]
    D --> E["gdb 绕过反调试，动态记录 VM handler 语义"]
    E --> F["还原 license 校验：7+7+6 段 base31 + 10 轮 ARX mix"]
    F --> G["逆变换 -> 3 段值枚举 -> 42 个等价授权码"]
    G --> H["tf_handle('/activate') 校验 -> flag"]
```

</details>

---

## Initial Recon

### Observed Information

```text
$ file foundry_loader.so app_var0.php README.txt
foundry_loader.so: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, BuildID[sha1]=6769e9f7a6e5b8693985a50d362545693e316a1c, stripped
app_var0.php:      data
README.txt:        Unicode text, UTF-8 text
```

- 附件只有 3 个文件：加密 PHP 容器 `app_var0.php`（68,019 B）、去符号 ELF 扩展 `foundry_loader.so`（1,883,344 B）和部署说明 `README.txt`。
- `README.txt` 要求 Linux x86_64 + PHP 8.4 NTS，且明确警告**不能加载 OPcache**（Loader 检测到 OPcache 会拒绝工作）。
- 正常加载后扩展导出 `foundry_loader_version/ready/core_ok` 与动态注册的 `tf_handle($route, $args)`；有 `GET /`、`GET /debug`、`POST /activate` 三个路由。
- 授权码长度 20，字符集为 31 个字符 `23456789ABCDEFGHJKMNPQRSTUVWXYZ`（不含 `0/1/I/L/O`）；错误码分为 `LENGTH`、`FORMAT`、`INVALID`。
- `/debug` 返回 `CRC32 == 0x41424344`；`/activate` 失败时返回的 `hint` 经测试是 `fnv1a32(license)`，并非校验线索。
- 使用 `gdb`、`strace` 或 `LD_PRELOAD` 时程序不报错，而是切换到确定性诱饵路径，返回一组固定乱码数组。

### Decision Reasoning

基于以上信息的方向判断：

- OPcache 冲突与反调试诱饵说明：先用 `php -n -d extension=...` 建立干净运行环境，确认 `foundry_loader_ready() && foundry_loader_core_ok()`，再观察接口；不要相信 `/debug` 的 CRC32 条件或错误 `hint`，排除按提示暴力构造 CRC 授权码的路线。
- `app_var0.php` 被 `file` 识别为 `data` 且带 `FONDRYC` 文件头 → 不是普通 PHP 脚本，真正的业务逻辑一定被 loader 的自定义 VM 接管，必须静态分析 `foundry_loader.so` 并离线解密容器。
- loader 依赖 `libLLVM.so.19.1` 且 stripped，只有 `get_module` 等少量动态符号 → 静态看初始化流程 + 从自身 `.text`/`TFCORE2` 恢复密钥，动态仅用于还原 VM handler 语义；最终授权码验证必须回到无调试器的正常环境。
- 授权码只有 20 字符且为确定性校验 → 若能还原 `mix` 算法，直接求逆并枚举每段的 32 位等价候选即可，无需对 31^20 空间做暴力搜索。

---

## Workflow

### Step 1: 建立干净 PHP 环境并确认接口

**必须禁用 OPcache。** 系统默认 `php` 会加载 `Zend OPcache`，loader 在 MINIT 阶段检测到 OPcache 后会拒绝工作，即使 `opcache.enable_cli=0` 也没用，因为检测的是模块是否加载。统一使用 `-n`（忽略所有 php.ini）并显式加载扩展：

```bash
php -n -d extension=./foundry_loader.so ...
```

检查扩展是否真正生效：

```bash
php -n -d extension=./foundry_loader.so \
  -r 'var_dump(foundry_loader_version(), foundry_loader_ready(), foundry_loader_core_ok());'
```

输出：

```text
string(5) "0.1.0"
bool(true)
bool(true)
```

注意不能只检查 `extension_loaded("foundry_loader")`：在 OPcache 冲突时该值仍为 `true`，但 `foundry_loader_ready()` 会是 `false`。

加载 `app_var0.php` 后，loader 动态注册 PHP 内部函数 `tf_handle($route, $args)`。测试三个路由：

```php
<?php
require './app_var0.php';

var_dump(tf_handle('/', []));
var_dump(tf_handle('/debug', []));
var_dump(tf_handle('/activate', ['license' => 'AAAAAAAAAAAAAAAAAAAA']));
```

输出：

```php
// GET /
array(4) {
  ["ok"]=> bool(true)
  ["product"]=> string(12) "Aurora Vault"
  ["message"]=> string(14) "POST /activate"
  ["notice"]=> string(23) "NO REVERSE ENGINEERING."
}

// GET /debug
array(3) {
  ["ok"]=> bool(true)
  ["algorithm"]=> string(19) "CRC32 == 0x41424344"
  ["notice"]=> string(23) "NO REVERSE ENGINEERING."
}

// POST /activate 错误码
array(4) {
  ["ok"]=> bool(false)
  ["error"]=> string(7) "INVALID"
  ["hint"]=> int(1633785929)
  ["notice"]=> string(23) "NO REVERSE ENGINEERING."
}
```

对 `hint` 做验证，发现它只是 `fnv1a32(license)`：

| 输入 | `hint` | FNV-1a-32 |
|---|---:|---:|
| `""` | 2166136261 | `0x811c9dc5` |
| `"abc"` | 440920331 | `0x1a47e90b` |
| `"AAAAAAAAAAAAAAAAAAAA"` | 1633785929 | `0x61619849` |
| `"G9AS68HD3RK2EWEKNCPS"` | 608063313 | `0x243e4f51` |

另外构造一个 CRC32 恰好等于 `0x41424344` 的 20 位格式合法字符串 `G9AS68HD3RK2EWEKNCPS`，调用 `/activate` 仍返回 `INVALID`，说明 `/debug` 的 CRC32 条件只是诱饵。

loader 会检测 `TracerPid`（`/proc/self/status`）、`/proc/self/maps` 中的 `frida/gdb/gadget/linjector/inject/lldb`、环境变量 `LD_PRELOAD/LD_AUDIT/LD_DEBUG`、扩展黑名单（`xdebug`/`pcov`/`vld`/`blackfire`/`ddtrace` 等）、`zend_compile_file`/`zend_execute_ex` hook、316 个 JIT handler 的 CRC32 以及 GOT/PLT 重定位表。使用 `gdb`/`strace`/`LD_PRELOAD` 时 `tf_handle()` 不报错，而是返回一组逐字节一致的确定性乱码数组（主动切换诱饵路径）。

> 动态追踪必须在内存中临时绕过反调试，且最终验证授权码必须在正常环境直接运行 PHP；`/debug` 的 CRC32 与失败分支的 `hint` 都不是有效校验条件。

---

### Step 2: `foundry_loader.so` 静态结构与初始化流程

ELF64 x86-64 shared object，stripped，依赖 `libLLVM.so.19.1`、`libstdc++.so.6`、`libc.so.6`。动态符号表中唯一自定义全局函数：

```text
0x8d90  get_module
```

`get_module()` 返回 `zend_module_entry`（vaddr `0x1cc020`）：

| 字段 | 值 |
|---|---|
| 模块名 | `foundry_loader` |
| 版本 | `0.1.0` |
| API | `20240924`（PHP 8.4） |
| MINIT | `0x8c60` |
| MSHUTDOWN | `0x8a90` |
| RINIT | `0x8a70` |
| RSHUTDOWN | `0x8a60` |
| MINFO | `0x7900` |

静态 PHP 函数：`foundry_loader_version()` → `0x8220`，`foundry_loader_ready()` → `0x8200`，`foundry_loader_core_ok()` → `0x8210`；动态注册的 `tf_handle()` 来自加密容器中的导出函数，不是 ELF 动态符号。

MINIT（`0x8c60`）流程：

1. `0x9920`：执行 `prctl(PR_SET_DUMPABLE, 0)`、`setrlimit(RLIMIT_CORE, {0,0})`、`mlock(0x1cd540, 32)`。
2. `0x9970(0x8cb0)`：生成 CRC32 表，保存原始 `zend_compile_file` / `zend_execute_ex`。
3. 检查 `Zend OPcache`，存在则报错并停止工作。
4. `0x8e80`：从自身 `.text` 与文件末尾 `TFCORE2` 记录恢复 32 字节主密钥。
5. `0x8ad0`：解密 `.rodata` 内嵌的 LLVM bitcode，启动 LLVM 19.1 ORC LLJIT，解析 316 个 handler 符号 + `sc_master`，替换 `zend_compile_file` 为 `0x8cb0`，建立 handler CRC 完整性表并启动 watchdog 线程，最后覆写自身 ELF header/program headers（`0x9dc0`）。

compile hook（`0x8cb0`）的逻辑：

```c
if (!loader_active)
    return old_zend_compile_file(fh, type);

do_random_integrity_check();        // 0x9840

filename = fh->opened_path ?: fh->filename;
if (is_fondryc_file(filename)) {    // 0xd820：读取前 7 字节，判断 "FONDRYC"
    if (g_program == NULL) {
        g_program = parse_container(filename);  // 0xdc20
        if (g_program) {
            init_vm(g_program);                 // 0xad20
            report_diag(g_program);             // 0xdbb0
            register_exports(g_program);        // 0xaf40
        }
    }
    return zend_compile_string("return 1;", "foundry_loader:encrypted", 2);
}

return old_zend_compile_file(fh, type);
```

> `app_var0.php` 中的 PHP 代码实际上从未被 PHP 引擎正常编译，loader 返回的是固定 `"return 1;"` 空壳，真实逻辑全部在自定义 VM 中，通过动态注册的 `tf_handle` 调用。

---

### Step 3: 容器格式与离线解密

`app_var0.php` 大小 68,019 字节，布局：

| 文件偏移 | 大小 | 内容 |
|---|---:|---|
| `0x00..0x06` | 7 | ASCII `FONDRYC` |
| `0x07..0x7f` | 121 | 固定 PHP 包装，到 `0x80` 恰好结束 |
| `0x80..0x83` | 4 | ASCII `SC02` |
| `0x84..0x93` | 16 | HKDF salt |
| `0x94..0x9f` | 12 | ChaCha20-Poly1305 nonce |
| `0xa0..0xaf` | 16 | Poly1305 tag |
| `0xb0..0xef` | 64 | Ed25519 签名 |
| `0xf0..0x109b2` | 67,779 | ChaCha20-Poly1305 密文（单块，无压缩） |

#### 从 `.so` 恢复主密钥

`0x8e80` 的步骤：

1. 计算自身 `.text`（`0x7900..0x14599`）的 SHA-256：

```text
sha_text = d71a9cec6e6838cdb2a3949bdd17cd1f4d767399e8897ae480f60d687402909a
```

2. 读取 `.rodata 0x176d0` 的 32 字节常量：

```text
8c1f32a9d4e57b6018a3cc94f2d6b705e9a1408d7f63b2cc51d09e4a7683bf1d
```

3. 与 `0x0134da1c`（PHP API 20240924 小端）逐字节异或，再 SHA-256：

```text
core_key = SHA256(const32 ^ sha_text ^ le32(0x0134da1c) repeated)
         = 6c79e5ce0578a107b20871ff0d28bc999f163396f79da68401e61aca001e788b
```

4. 文件末尾（offset `0x1cbca8`）有 40 字节 `"TFCORE2\0" + 32 字节密文`；用 `core_key`、nonce `"TFCORE" + 6*0`、counter=0 做 ChaCha20 解密，得到主密钥 `M`：

```text
M = e8748e5fa379b29c525dc1e7cf8eb16e97ef8bd51dcc8df0d7913a46ee87d173
```

#### 解密内嵌 LLVM bitcode

```text
K_jit   = SHA256(M)
        = a03cf3ac097ded54d541c57673fa03b5687430ba357b5d642320cd92338f385d
nonce   = "TFBC" + 8*0
counter = 0
密文    = .rodata 0x18220，长度 0x1ad3d0 (1,758,160 B)
```

解密后以 `42 43 c0 de`（LLVM bitcode magic `BC\xc0\xde`）开头。`llvm-dis-19` 可反汇编，包含 316 个混淆 VM handler（`h` + 12 位 hex 名称）与 1 个 `sc_master`。`sc_master(out, in)` 逻辑：

```c
out[i] = in[i] ^ sc_share0[i]
```

其中：

```text
sc_share0 = a712dd9e52bb046cf1882970d3c59be6400f7813ac65d0b259ee367d841acf21
root      = M XOR sc_share0
          = 4f6653c1f1c2b6f0a3d5e8971c4b2a88d7e0f3c6b1a95d428e7f0c3b6a9d1e52
```

#### 容器签名与 AEAD

1. Ed25519 验签：公钥位于 `.rodata 0x17710`：

```text
89bf52703e38afe750275196785431d44ff2175a8ea7c557c2c1f3b3e8a998c8
```

签名是 `file[0xb0:0xf0]`，被签数据是 `SHA256(file[0:0xa0])`，签名有效。
2. HKDF-SHA256：salt = `file[0x84:0x94]`，IKM = `root`，info = `"typefoundry/container/v0"`（`.rodata 0x15374`），输出 32 字节 AEAD key：

```text
b0e940faaad0a0515611c16e2662295340f890d2df7305a5bdf0101d8f7cd5dc
```

3. ChaCha20-Poly1305：nonce = `file[0x94:0xa0]`，AAD = `file[0:0xa0]`，tag = `file[0xa0:0xb0]`，密文 = `file[0xf0:]`；解密后得到 67,779 字节 VM 载荷。

> 容器把签名、HKDF、AEAD 与 loader 自身代码段哈希层层绑定；不修改二进制、按格式解析出 `root` 之后，才能得到完整的 67,779 字节 VM 载荷。

---

### Step 4: 解密后的 VM 载荷与函数信息

相对解密后载荷 `P` 的偏移：

| 偏移 | 内容 | 大小/数量 |
|---|---|---|
| `0x00` | 头：9 × u32 | 36 B |
| `0x24` | 指令表 | 2814 × 16 B |
| `0xb004` | 函数描述符表 | 29 × 0x60 B |
| `0xbae4` | 全局常量表 | 2 × 16 B |
| `0xbb04` | 字符串池 | 1114 × (u32 len + bytes) |
| `0xd946` | 值字符串池 | 8 项 |
| `0xd9be` | 导出表 | 1 项 |
| `0xd9cf` | opcode→handler 映射表 | 366 × u16（ChaCha20 加密） |
| `0xdcab` | per-file key `progkey` | 32 B |
| `0xdccb` | 寄存器密钥表 | 938 × 12 B（u64 key1 + u32 key2） |

头 9 个 u32 为 `[2814, 29, 1114, 2, 8, 1, 0xffffffff, 0, 366]`：分别表示指令数 2814、函数数 29、字符串池 1114 项、全局常量 2 个、值字符串 8 个、导出函数 1 个、入口函数 `0xffffffff`（无）、保留/诊断 0、opmap 项数 366。

`progkey`：

```text
045bc69b2a6ee55a6a340ad719cb8cd05f3d71b15573e9da67b2b6e1c9bef4d1
```

二次解密规则：

- opcode 映射表：key = `progkey`，nonce = `"TFOPMAP" + 5*0`，counter = 0，解密 366 个 u16，覆盖全部 316 个 handler；
- 各函数指令：key = `progkey`，nonce = `"TFINSKEY" + le32(func_index)`，counter = 0；
- 字符串字面量：key = `progkey`，nonce = `"TFSTRKEY" + le32(func_index)`，counter = 当前函数内 pc；
- 导出名：逐字节 XOR `progkey[0:8]` → `tf_handle`；
- 8 个值字符串：XOR `progkey[0:8]` → `tf_987e2044`、`tf_5e06d602`、`tf_400fce44`、`tf_4be7b7ff`、`tf_1d04493f`、`tf_da226177`、`tf_cab8a560`、`tf_fbacd941`（均未被使用，属诱饵）；
- 全局常量：每项 16 字节 `{u8 flag, 7B pad, u64 value}`，本文件两项为 `0x811c9dc5`（FNV offset basis）与 `0xffffffff`；加载时 type=3 常量需 XOR `progkey[8:16]`。

关键函数：

| 函数 | 指令区间 | 指令数 | 参数数 | 说明 |
|---|---:|---:|---:|---|
| f4 | `276..870` | 595 | 3 | 最终输出 Flag |
| f5 | `871..903` | 33 | 0 | 返回 4 个校验目标值 |
| f6 | `904..1814` | 911 | 1 | 授权码校验主体 |
| f7 | `1815..1971` | 157 | 2 | 导出函数 `tf_handle` |

调用图：

```text
PHP tf_handle($route, $args)
  → wrapper 0x8a50
  → VM 函数 7
       ├── 处理 GET /
       ├── 处理 GET /debug
       └── 处理 POST /activate
             └── 调用 VM 函数 6（license 校验）
                    ├── 调用 VM 函数 5（获取 4 个目标值）
                    └── 校验通过后调用 VM 函数 4（生成 Flag）
```

---

### Step 5: VM 结构与动态语义还原

每个 VM 帧（`0xa2d0` 创建）帧头约 0x40 字节，之后是 `num_regs × 16` 字节寄存器槽。寄存器槽 `struct sc_val`：

```c
struct sc_val {
    uint64_t encoded_value;
    uint32_t encoded_type;
    uint32_t aux;
};
```

编码/解码方式：

```c
encoded_value = (key1[reg] ^ plaintext_value) + key2[reg];
encoded_type  = type ^ func.type_mask;

plaintext_value = (encoded_value - key2[reg]) ^ key1[reg];
type            = encoded_type ^ func.type_mask;
```

`key1/key2` 来自载荷末尾的 938 条寄存器密钥表，每个函数有独立的 `regkey_base`。

每条指令 16 字节，视为 8 个 u16：

```c
struct insn {
    uint16_t raw_opcode;   // 0..365，运行时被 opmap 改写为 handler id
    uint16_t opA;
    uint16_t opB;
    uint16_t opC;
    uint16_t opD;
    uint16_t pad;
    uint32_t idx;          // 立即数 / 跳转目标 / 表索引 / 函数号
};
```

解释器主循环（`0xa180`）：

```c
int pc = 0;
while (pc < func->insn_count) {
    frame->pc = pc;
    vm->rolling_acc ^= (uint64_t)pc << ((pc & 7) * 8);

    insn = &insns[(func->insn_start + pc) * 16];
    handler = handler_table[insn->raw_opcode];  // 已改写为 handler id
    pc = handler(vm, frame, insn);
}
```

handler ABI 为 `int handler(vm_state *vm, frame *frame, insn *insn)`，返回值是下一条函数内 pc，`-1` 表示返回。内嵌 LLVM bitcode 共 317 个函数，其中 316 个 handler 是 79 种语义 × 4 个混淆克隆，大量使用 `sc_bogus_seed` 不透明谓词、`sc_indbr_seed` + `blockaddress`/`indirectbr` 间接跳转以及 `alloca`/`reg2mem` 风格状态变量。静态看起来复杂，但动态记录每条 VM 指令执行前后寄存器值即可快速还原真实语义。

#### 在 gdb 中临时绕过反调试

由于 `gdb`/`strace`/`LD_PRELOAD` 会触发诱饵路径，追踪时在 `get_module` 命中后把以下反调试函数在内存中改为 `xor eax,eax; ret`：

| 地址 | 作用 |
|---:|---|
| `0x91e0` | 检查 `/proc/self/maps` |
| `0x9290` | 检查 `TracerPid` |
| `0x9340` | 检查 `LD_PRELOAD` / `LD_AUDIT` / `LD_DEBUG` |
| `0x93a0` | 检查 handler CRC |
| `0x9420` | 综合检查 |

gdb 脚本片段：

```python
def patch_and_setup():
    pc = int(gdb.parse_and_eval("$pc"))
    base = pc - 0x8d90
    inf = gdb.selected_inferior()
    for off in (0x91e0, 0x9290, 0x9340, 0x93a0, 0x9420):
        inf.write_memory(base + off, b"\x31\xc0\xc3")  # xor eax,eax; ret
    # 在 0xa1df（调用 handler 前）和 0xa1e2（返回后）下断点
```

在 `base + 0xa1df` 调用 handler 前、`base + 0xa1e2` 返回后下断点，记录当前 VM 函数号、pc、handler id、指令 8 个 u16、解码后的所有寄存器值以及执行后变化的寄存器。

已确认的关键 handler 语义：

| handler | 语义 |
|---:|---|
| 1 | 加载立即数 |
| 3 | 从字符串池加载字符串（按当前函数/pc 延迟解密） |
| 6 | 寄存器复制 |
| 13 / 14 | 条件分支 |
| 15 | 整数加法（64 位） |
| 17 | 乘法（64 位） |
| 24 | 自增 |
| 28 / 37 | 按位异或 |
| 29 | 左移 |
| 35 | 按位与 / 32 位截断 |
| 36 | 按位或 |
| 41 | 加载 32 位立即数 |
| 48 | 小于比较 |
| 53 | 字符串不等比较（判断字符是否不同） |
| 54 | 整数相等比较 |
| 60 | 字符串长度 |
| 61 | 取字符 ASCII 码 |
| 65 | 新建空数组 |
| 66 | 数组下标读取 |
| 69 | 数组按键赋值 |
| 70 | 数组追加 |
| 76 | 调用另一个 VM 函数 |

> 动态追踪只需绕过反调试并记录 handler 前后寄存器差异，就能把 316 个混淆 JIT handler 归约为 79 种真实语义；这一步是理解 `tf_handle` 与授权校验的前提。

---

### Step 6: 授权校验算法与 `mix`

VM 函数 6（`argc=1`，参数为 license 字符串）逻辑：

1. 取 license 长度检查是否等于 20：

```text
pc=0   h60 strlen -> 20
pc=1   h1  imm 20
pc=2   h54 比较
pc=3   h13 条件分支
```

2. 构造 31 字符字母表数组（`pc=80..142`）：`23456789ABCDEFGHJKMNPQRSTUVWXYZ`。
3. 逐字符检查是否在字母表中，同时计算 3 个 31 进制值（32 位截断）：

```python
if len(license) != 20:
    return LENGTH
if any(c not in ALPHABET for c in license):
    return FORMAT

x0 = base31_value(license[0:7])    # 32 位截断
x1 = base31_value(license[7:14])
x2 = base31_value(license[14:20])
x3 = 0x3245be37                    # 固定常量
```

4. 对 `(x0, x1, x2, x3)` 做 10 轮 ARX 混合，得到 4 个 32 位结果。
5. 调用 VM 函数 5 获取 4 个目标值，并逐一比较：

```text
target[0] = 0xf0b9597f
target[1] = 0xbcf41a27
target[2] = 0x05b2da1f
target[3] = 0x401c9314

if mix(x0,x1,x2,x3)[0] != target[0]: INVALID
if mix(x0,x1,x2,x3)[1] != target[1]: INVALID
if mix(x0,x1,x2,x3)[2] != target[2]: INVALID
if mix(x0,x1,x2,x3)[3] != target[3]: INVALID
```

6. 全部通过后，把 `x0, x1, x2` 作为 3 个参数调用 VM 函数 4，返回：

```php
["ok" => true, "flag" => <动态生成字符串>]
```

#### 混合函数 `mix`

输入 4 个 32 位值 `h0, h1, h2, h3`，进行 10 轮。每轮旋转量：

```text
r0 = (4*i + 0) % 16 + 7
r1 = (4*i + 1) % 16 + 7
r2 = (4*i + 2) % 16 + 7
r3 = (4*i + 3) % 16 + 7
```

即 10 轮使用 `[7,8,9,10]`、`[11,12,13,14]`、`[15,16,17,18]`、`[19,20,21,22]` 后循环。单轮运算（全部 mod 2^32）：

```python
A = (h0 + h1) & 0xffffffff
B = rol32(A ^ h1, r0)
C = (h2 + h3) & 0xffffffff
D = rol32(C ^ h3, r1)

n0 = (C + B) & 0xffffffff
n3 = rol32(n0 ^ B, r2)
n1 = (D + A) & 0xffffffff
n2 = rol32(n1 ^ A, r3)

(h0, h1, h2, h3) = (n0, n1, n2, n3)
```

#### 逆变换

给定 `n0,n1,n2,n3`，按 `i = 9..0` 逆推：

```python
B = n0 ^ rotr32(n3, r2)
C = (n0 - B) & 0xffffffff
A = n1 ^ rotr32(n2, r3)
D = (n1 - A) & 0xffffffff

h1 = A ^ rotr32(B, r0)
h0 = (A - h1) & 0xffffffff
h3 = C ^ rotr32(D, r1)
h2 = (C - h3) & 0xffffffff
```

对 4 个目标值做逆变换，得到初始状态：

```text
h0 = 0x101e5e4a = 270425674
h1 = 0xabafd460 = 2880427104
h2 = 0x28ed2474 = 686630004
h3 = 0x3245be37 = 843431479
```

其中 `h3` 正好等于固定常量 `0x3245be37`，验证了逆变换正确。

---

### Step 7: 求解 42 个等价授权码

31 进制范围：

```text
31^7 = 27,512,614,111 > 2^32
31^6 =    887,503,681 < 2^32
```

因此 `x0 = base31(license[0:7]) mod 2^32` 和 `x1 = base31(license[7:14]) mod 2^32` 各有多个 32 位等价候选，而 `x2` 因 `31^6 < 2^32` 唯一。枚举所有 `init[i] + k * 2^32 < 31^len`。

完整求解脚本见下方 Complete Script。候选数量：`x0` 7 个、`x1` 6 个、`x2` 1 个，总计 `7 × 6 × 1 = 42` 个合法授权码。第一个候选：

```text
2BFUFAV59MYUQDSZH9BZ
```

将求解脚本输出的 42 个候选逐行保存为 `codes.txt` 后批量验证，全部返回 `ok=true`，且 Flag 相同：

```php
<?php
require './app_var0.php';

$codes = file('codes.txt', FILE_IGNORE_NEW_LINES);
foreach ($codes as $code) {
    $r = tf_handle('/activate', ['license' => trim($code)]);
    if (($r['ok'] ?? false) !== true) {
        die("FAIL $code\n");
    }
}
```

```text
flag{p72_s4FlsYo5KFia6N2N87GxmdH63kPlVwXPfH2m}
```

---

### Step 8: Flag 生成与完整复现

VM 函数 4 并不是简单返回静态字符串：传入正确的 3 个派生值 `(x0, x1, x2)` 时返回正确 Flag；直接强制调用函数 4 并传入任意参数会得到不同字符串，或触发 `TypeError: Unsupported operand types: string + string`。因此必须走完整授权路径，不能仅从字符串池或静态常量中直接读取 Flag。

正常验证：

```bash
php -n -d extension=./foundry_loader.so -r '
require "./app_var0.php";
var_dump(tf_handle("/debug", []));
var_dump(tf_handle("/activate", ["license" => "2BFUFAV59MYUQDSZH9BZ"]));
'
```

离线解密容器核心密钥（可选复现）：

```text
master M      = e8748e5fa379b29c525dc1e7cf8eb16e97ef8bd51dcc8df0d7913a46ee87d173
container key = b0e940faaad0a0515611c16e2662295340f890d2df7305a5bdf0101d8f7cd5dc
progkey       = 045bc69b2a6ee55a6a340ad719cb8cd05f3d71b15573e9da67b2b6e1c9bef4d1
Ed25519 pubkey= 89bf52703e38afe750275196785431d44ff2175a8ea7c557c2c1f3b3e8a998c8
HKDF info     = typefoundry/container/v0
```

动态 VM 追踪（可选）：在 `gdb` 中 `get_module` 命中后计算基址 `base = $pc - 0x8d90`，在内存中 patch `base + {0x91e0,0x9290,0x9340,0x93a0,0x9420}` 为 `31 c0 c3`，然后在 `base + 0xa1df` / `base + 0xa1e2` 下断点记录每个 VM pc 的 handler、指令和寄存器变化。注意最终授权码验证不要带 `gdb`/`LD_PRELOAD`/`strace`，否则会进入诱饵路径。

#### 关键地址与常量速查

| 地址/偏移 | 说明 |
|---:|---|
| `0x8c60` | MINIT |
| `0x8e80` | 从 `.text` + `TFCORE2` 恢复主密钥 |
| `0x8ad0` | 解密 bitcode、启动 LLJIT、安装 hook |
| `0x8cb0` | `zend_compile_file` hook |
| `0x8d90` | `get_module` |
| `0x91e0` | `/proc/self/maps` 检查 |
| `0x9290` | `TracerPid` 检查 |
| `0x9340` | `LD_PRELOAD` / `LD_AUDIT` / `LD_DEBUG` 检查 |
| `0x93a0` | handler CRC 检查 |
| `0x9420` | 综合反调试检查 |
| `0x9740` / `0x9840` | 随机化反篡改检查 |
| `0x9dc0` | 覆写自身 ELF header |
| `0xa180` | VM 解释器主循环 |
| `0xa2d0` | 创建 VM 帧 |
| `0xa3b0` | VM 函数重入调用 |
| `0xad20` | VM 状态初始化 |
| `0xaf40` | 注册导出 PHP 函数 |
| `0xb110` | 导出函数通用 PHP 入口 |
| `0xb620` | 加载全局常量 |
| `0xb670` | 按函数/pc 解密字符串池 |
| `0xd820` | 检查文件头 `FONDRYC` |
| `0xdc20` | 解析 `SC02` 容器 |
| `0x10f760` | SHA-256 |
| `0x10faa0` | HKDF-SHA256 |
| `0x1103a0` | ChaCha20 block |
| `0x110670` | ChaCha20 stream XOR |
| `0x110a30` | ChaCha20-Poly1305 AEAD open |
| `0x1116a0` | Ed25519 verify |
| `0x111b00` | LLJIT 启动、解析 bitcode |
| `0x112990` | LLJIT 符号查找 |

---

### Complete Script

授权码求解脚本：

```python
ALPH = "23456789ABCDEFGHJKMNPQRSTUVWXYZ"
MOD = 0x100000000

def rol32(x, r):
    r &= 31
    return ((x << r) | (x >> (32 - r))) & 0xffffffff if r else x & 0xffffffff

def rotr32(x, r):
    r &= 31
    return ((x >> r) | (x << (32 - r))) & 0xffffffff if r else x & 0xffffffff

def unmix(h):
    n0, n1, n2, n3 = h
    for i in range(9, -1, -1):
        r0 = (4 * i + 0) % 16 + 7
        r1 = (4 * i + 1) % 16 + 7
        r2 = (4 * i + 2) % 16 + 7
        r3 = (4 * i + 3) % 16 + 7

        B = n0 ^ rotr32(n3, r2)
        C = (n0 - B) & 0xffffffff
        A = n1 ^ rotr32(n2, r3)
        D = (n1 - A) & 0xffffffff

        h1 = A ^ rotr32(B, r0)
        h0 = (A - h1) & 0xffffffff
        h3 = C ^ rotr32(D, r1)
        h2 = (C - h3) & 0xffffffff

        n0, n1, n2, n3 = h0, h1, h2, h3
    return [n0, n1, n2, n3]

def digits_of(n, length):
    d = [0] * length
    for i in range(length - 1, -1, -1):
        d[i] = n % 31
        n //= 31
    return d

def candidates(value, length):
    res = []
    k = 0
    while True:
        n = value + k * MOD
        if n >= 31 ** length:
            break
        res.append(digits_of(n, length))
        k += 1
    return res

TARGETS = [0xf0b9597f, 0xbcf41a27, 0x05b2da1f, 0x401c9314]
init = unmix(TARGETS)

c0 = candidates(init[0], 7)
c1 = candidates(init[1], 7)
c2 = candidates(init[2], 6)

codes = []
for a in c0:
    for b in c1:
        for c in c2:
            code = "".join(ALPH[d] for d in a + b + c)
            codes.append(code)

for code in codes:
    print(code)
```

#### Execution Result

用脚本生成的首个授权码 `2BFUFAV59MYUQDSZH9BZ` 在正常环境（不使用 gdb/LD_PRELOAD/strace）验证：

```text
$ php -n -d extension=./foundry_loader.so -r '
> require "./app_var0.php";
> var_dump(tf_handle("/activate", ["license" => "2BFUFAV59MYUQDSZH9BZ"]));
> '
array(2) {
  ["ok"]=>
  bool(true)
  ["flag"]=>
  string(46) "flag{p72_s4FlsYo5KFia6N2N87GxmdH63kPlVwXPfH2m}"
}
```

---

## Reflection

本题的难点不在单点算法，而在于把商业 PHP 加密器的多层封装完整拆开：外层是 PHP 扩展 hook，中间是 `SC02` 容器 + Ed25519/HKDF/ChaCha20-Poly1305，内层是改写成 LLVM JIT handler 的自定义 VM，最后才是 20 字符授权码的 ARX 校验。

几个关键易错点：

1. **OPcache**：默认 `php` 会加载 OPcache，loader 不工作。用 `php -n -d extension=...`。
2. **只检查 `extension_loaded('foundry_loader')` 不够**：必须看 `foundry_loader_ready()`。
3. **`/debug` 的 CRC32 是假的**：满足 CRC32 的授权码仍然 `INVALID`。
4. **`hint` 是 FNV-1a**：不是校验信息，不能用来爆破。
5. **gdb / strace / LD_PRELOAD 会触发诱饵路径**：输出乱码且不报错；动态追踪时需先 patch 反调试函数。
6. **loader 会覆写自身 ELF header**：运行中 dump 内存/文件时要注意，静态分析应直接读原文件。
7. **字符串池有大量诱饵**：1114 项中只有 226 项被实际引用，其余是填充/诱饵。
8. **函数 4 不能直接传任意参数调用**：Flag 是校验通过后由 3 个派生值动态生成的。
9. **授权码不唯一**：由于 `31^7 > 2^32`，前两段各有多个 32 位等价候选，共有 42 个合法码。

从保护角度看，这类商业 PHP 加密器把多重校验放在同一进程内，依赖 OPcache 冲突检测、反调试诱饵、handler CRC 与自身 ELF 覆写来阻碍分析；但一旦把容器密钥派生、VM 语义和核心校验算法全部还原，就能离线绕过整个授权链。设计授权系统时应把授权验证放到服务端或引入非对称签名与硬件绑定，而不是把“校验逻辑 + 密文”都交给客户端自证。
