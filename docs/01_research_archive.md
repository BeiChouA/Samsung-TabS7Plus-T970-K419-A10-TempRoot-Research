# Research Archive / 研究档案

> Device: Samsung Galaxy Tab S7+ (SM-T970), kernel 4.19.81, Android 10, bootloader locked.

## §0 当前状态速查（每轮重写，≤600 字）

**最后更新：2026-12-08 19:2x（实机核实）**

- **目标**：**让任意内核代码在 EL1 跑起来**（这是上 KSU 的唯一前提）；最终目的是 KSU → susfs。**不接受「搞不了 KSU 就算了」的替代终点。**
- **设备**：SM-T970 / `gts7xlwifizc` / serial `<YOUR_DEVICE_SERIAL>` / **Android 10** / build `T970ZCU1ATJ4` / 内核 `4.19.81-19844723` / SPL `2020-10-01`。
- **安全态**：BL 锁 `green` / `warranty_bit=0` / 未写任何分区；当前**干净无 root**（`uid=2000`、无 su、SELinux **Enforcing**）。
- **已达成（A 类）**：**临时 root（uid=0 dumpstate 域）11-29 打通并三轮复现**；内核任意读 / 可写页任意写 / KASLR slide / 任意 1 参内核函数调用 / task_work 链式 / **UFS DMA 落点可控 4KB 写（12-07 打通，内容可控）** / SELinux 等效 permissive / hyp 内部结构全图。
- **当前卡点（唯一）**：**`L4` 层——写 `.text` 或造可执行映射，全部封死**（五条独立路线各有闭合证据）。问题已压缩成一句话：**拿到 EL1 代码执行，然后手动加载 KSU 的 `.ko`**（`load_module` 已被编译期 DCE 删除，没有加载器可"开"）。
- **把握**：7 条候选里只有 2 条未离线判死（RKP 位图 ~15% / 未建模 hyp cmd 10–20%），**总体短期 ≈15%**。
- **下一步**：按 §7 选候选；**任何实弹前先过 §5 的防翻车规则**；无用户明确授权不再实弹。
- **设备状态**：`/data` 91% 满（剩 21G）；`/data/local/tmp` 491 项 / 314M 残留（待清）。

---


## §1 目标与红线

### 1.1 目标链条（因果不可拆）

```
susfs（隐藏 root） → 必须 KSU → 必须内核态能力（LKM / kprobe / hook）
                   → 必须「任意内核代码执行（EL1 执行我们写的代码）」
```

**T970 的具体障碍**：`CONFIG_UH_LKM_BLOCK=y` ⇒ `lkm_block()` 恒返回 2（编译期常量）⇒ `elf_header_check` 恒 `-ENOEXEC` ⇒ **`load_module` 之后几千行被 DCE 删除**；`CONFIG_KPROBES` 未编；`module_alloc` 区带表级 PXN(bit59) 不可执行。
⇒ **绕不过「让 EL1 执行我们的代码」这一步**。

### 1.2 用户裁决（原文照录）

| 日期 | 裁决 | 影响 |
|---|---|---|
| 2026-11-09 | 「临时 root 用 KSU 是为了让设备更好用，不是丢数据/变砖/变难用」；「任何有可能变砖/丢数据/解 BL/**重启后无法正常工作**的，一律禁止」 | 红线总纲 |
| 2026-11-17 | 「T970 唯一目标 = 内核态写能力」；「严禁用 DirtyFrag 用户态 uid=0 替代交付」 | 定性质 |
| 2026-12-05 | **「目标 = 让任何内核代码跑起来」** | 现行目标 |
| 2026-12-06 | 「我们是用上 ksu 的 susfs，所以必须搞任意内核代码执行」；「关于搞不了 ksu 的就不要说了」 | 禁止替代终点 |
| 2026-12-08 | 「临时 root（uid=0 dumpstate 域）**算成果**，写进成功复现」；「目标口径以必须让任何内核代码跑起来为准」 | 本档口径 |

### 1.3 红线（一票否决）

1. **禁解 BL**：`flash.locked=1`、`warranty_bit=0`、`verifiedbootstate=green` 不得变动。
2. **禁写分区**：不得 dd/flash 任何分区；`/efs` `/persist` `/modem` `/keydata` 连读都要谨慎。
3. **禁持久化改动**：全部内存态；重启即失效是**特性**不是缺陷。
4. **允许重启**：每次重启后必须重新点火 + 重取 slide + `init_cred.usage==4` 复核。
5. **「重启后不能正常工作」= 禁止**：任何可能导致 bootloop / 数据不可用的动作一律不做。

### 1.4 非目标（别再花时间）

- 只用 DirtyFrag 拿 uid=0（已能，但不满足 susfs）。
- 只做 UMH root（SELinux `neverallow kernel … execute_no_trans` 封死）。
- 只改 cred（KDP 护住全部 cred 字段，硬复位）。

---


## §2 成功方案完整复现

> 证据等级：**A** = 本机实测；**B** = 源码/反汇编级确定；**C** = 推断/待验证。

### 2.1 临时 root（uid=0 / `u:r:dumpstate:s0`）★ 已达成，三轮复现

**原理**：DirtyFrag（CVE-2026-43284）page-cache 写 `libdumpstateutil.so` → 触发 `bugreport` → 拉起 `uid=0 / u:r:dumpstate:s0` 执行器。
**性质**：**用户态 root**，可读 app 数据、可跑 root 命令；**不能写内核内存、不是 kernel 域、不能 insmod**；内存态、重启即失。
**验收**：`id` → `uid=0(root) gid=0(root) context=u:r:dumpstate:s0`。
**边界**：这是「执行器/通道」，不是交付终点；但它**是真实成果**，且是后续所有 root 侧操作的载体。
**复现说明**：实现脚本未随本档案提供（见 README「复现前必读」）。此处文字仅记录方法与判据，不构成可照抄的指令。

### 2.2 内核读写通道

> 实现脚本未随本档案提供；下表记录的是通道的**能力与判据**，非调用说明。

| 项 | 值 |
|---|---|
| 能力 | 经 sysctl 跳板做内核读、对 `ro=0` 页做写；单次上限 **4096 B** |
| 自检 | 通道建立后读已知常量校验，期望值 `(True, 0xffffff7f68000000)` |
| 通道类型 | **必须与当前 boot 匹配**；不匹配会**静默返回伪造值**（比报错更危险） |
| 前置 | 先重建执行器 + 取 slide；`init_cred.usage==4` 复核 |

### 2.3 任意 1 参内核函数调用（JOPP）

**原理**：`task_work_run` → `[func-4] == 0x00BE7BAD` 魔数校验 → 调 `func(x0=我们控的指针)`。
**关键**：`task_work_add()` = 写 `task_works` **且**置 `TIF_NOTIFY_RESUME(0x4)`；少一半回调永远不跑。
**已验证**：`__dummy_free` / `commit_creds` / `set_current_groups`（后者内部 `prepare_creds()`→`commit_creds()` 全程无复位）。
**x0 第二通路**：伪造 tasklet + 手工挂 `tasklet_vec` + 置 `__softirq_pending` ⇒ `x0 = t->data` 完全可控。
**限制**：只能传 1 个参数；2/3 参函数（如 `__dma_update_pte` 实际 4 参、`pmd_set_huge` 3 参）不可达。

### 2.4 UFS DMA 落点可控 4KB 写（12-07 打通）

| 项 | 值 |
|---|---|
| 机制 | UTRL 自注入：自写 UTRD/UPIU/PRDT + 敲门铃，**绕开 gup/O_DIRECT** |
| 门铃 | 值必须 `(1<<tag) \| ((1<<tag)<<32)`（32 位复制到高 32 位）才能与描述符同处一条命令生效 |
| 落点 | PRDT 的 `upper_addr` 必须写（否则 32 位截断到物理空洞） |
| 内容 | 必须**关掉 `UTRD DW0 bit23`（crypto-enable）**，否则写入被 ICE/FBE 加密，读回不是我们的字节 |
| 时钟 | 空闲时 `clk_gating.state == 0 (CLKS_OFF)`，敲门铃必 bus abort；正解 = `delay_ms` 30→60000 + 借 `active_reqs` 引用 |
| 判据 | `OCS` 在 `dword_2` **低 4 位**（不是 bit[23:16]）；`residual=0` + 目标页内容改变 |
| 已验证 | 4KB 真的写进指定 PA；读回 md5 与源一致（`0xAA×4096` 写后 `dd` 看到 `0xAA`） |
| 未突破 | **`.text` 仍被 XPU per-VMID 写位图拦**（noop 原字节写回也 `fatal_exception`） |

### 2.5 SELinux 等效 permissive

改 `policydb.permissive_map`（**不碰 `selinux_enforcing`** —— 后者走 `uh_call(RKP_KDP_X60)` 被 EL2 拒绝并硬复位）。
`getenforce` 仍显示 Enforcing，但目标域实际放行。

---

### 2.6 关键数值速查（研究数据，B/A 级）

> **性质说明**：下表数值是我们实测/反汇编得到的**研究数据**，用于支撑正文结论的独立复核。它们**不是**可直接使用的利用配方；相关脚本与 helper 未随本档案提供，复现所述能力需自备同型号设备/固件并自行实现（见 README「复现前必读」）。

**内存布局**

| 项 | 值 | 级 |
|---|---|---|
| `PAGE_OFFSET` | `0xFFFFFFC000000000` | B |
| `memstart` | `0x80000000` | A |
| `VMEMMAP_START` | `0xffffffbf00000000` | A |
| `VA_BITS` | 39（3 级页表） | B |
| `_text` / `_etext` link | `0xffffff8008080000` / `0xffffff8009c00000` | A |
| `sys_call_table` | `0xffffff8009c00758`（rodata，只读） | B |
| `init_cred` | `0xffffff800a73f0d0`（**`usage==4` 是 slide 硬校验**） | A |
| `swapper_pg_dir` | `0xffffff800a744000` | A |
| 内核 pmd 表页 | `pgd[0]&~0xfff`（实测 `0xb1bfe000`），stage-2 RO | A |
| `rkp_s_bitmap_ro` | `0xffffff800a73f0a8`（start `0x80000000` / end `0x280000000` / maxn 8） | A |

**结构偏移**

| 结构 | 偏移 |
|---|---|
| `task_struct` | `stack@0x60` · `mm@0x580` · `comm@0x7f0` · `task_works@0x878` · `children@0x650` · `pid@0x630` |
| `mm_struct` | `mmap@0x00` · `pgd@0x58` |
| `vm_area_struct` | `start@0` · `end@8` · `next@0x10` · `mm@0x40` · `page_prot@0x48` · `flags@0x50` · `anon_vma@0x88` |
| `vm_fault` | `vma@0` · `flags@8` · `addr@0x18` · `orig_pte@0x40` · `page@0x58` · `pte@0x60` · `ptl@0x68` |
| `tasklet_struct` | `next@0` · `state@8`（**bit0 必须=1**） · `count@0x10` · `func@0x18` · `data@0x20` |
| `callback_head` | `next@0` · `func@8` |
| `ufs_hba` | `ucd_req@8` · `utrd@0x10` · `lrb@0xb0` · `lrb_in_use@0xb8` · `ntrs@0xd4` · `capabilities@0xd0` |
| `task+0x7e0` / `+0x7e8` | `real_cred` / `cred`（判据：指向 `usage>0 且 uid=2000` 的对象） |

**关键符号（link 值，用时加 slide）**

| 符号 | 值 | 用途 |
|---|---|---|
| `uh_call` | `0xffffff80080a3544` | 6 参汇编 `smc #0`，**无 JOPP 魔数，不能 springboard 直调** |
| `__dma_clear_pte` | `0xffffff80080a50b4` | 1 参 + 魔数 + cmd5（value 固定 0） |
| `__dma_update_pte` | `0xffffff80080a5184` | **实际 4 参** + 魔数 + cmd5 |
| `__tasklet_schedule` | `0xffffff80080bee94` | 1 参 + 魔数 |
| `__pte_alloc_kernel` | `0xffffff80082780dc` | 1 参 + 魔数 ⇒ 让 EL2 往指定 pmd 项写表描述符 |
| `pmd_set_huge` / `pud_set_huge` | `0xffffff80080a8e7c` / `0xffffff80080a8fb4` | 3 参 + 魔数 |
| `apply_relocate_add` | `0xffffff800809ace4` | 手动加载 `.ko` 的现成积木 |
| JOPP 魔数 | `0x00BE7BAD` @ `[func−4]` | 不匹配 ⇒ `deadc0de` 崩 |

### 2.7 方法索引（脚本未随本档案提供）

> 下表列出我们做过哪些探测/验证，仅作**方法记录**。对应脚本与 helper **均不在本档案内**，命令行与判据不在此给出——这不是可照抄的操作指南。

| 方法（内部代号，脚本未提供） | 它验证了什么 |
|---|---|
| 内核读写通道（`kbig`） | 4KB/次的内核读、对可写页的写；通道类型须与 boot 匹配，否则静默返回伪造值 |
| 点火例程（`autoroot`） | 重启后重建执行器 + slide + 双通道 + permissive + 验收 |
| slide 采集 | `/proc/iomem` 的 `Kernel code` 行；须用 `init_cred.usage==4` 硬校验（tracefs 不可靠） |
| 零 DMA 探针 | SCSI TEST UNIT READY、`prdt_len=0`，确认门铃/控制器存活 |
| UTRL 真打 | 4KB DMA 写指定物理地址，`residual=0` + 目标页内容改变为判据 |
| 1 参函数调用 | `task_work` → JOPP 调任意 1 参内核函数（含魔数核对） |
| 伪 tasklet 投递 | 手工挂 `tasklet_vec` 构造 `x0` 第二通路 |
| hyp 镜像反汇编 | `hyp.mbn` 全量反汇编 + 指令索引 |
| 进程/页表遍历 | `task_struct`/`mm` 遍历、用户 VA 逐级走页表 |
| RO 位图查询 | `ro_bitmap` 加载与逐页只读位查询 |


## §3 能力边界

### 3.1 分层（L0–L5）

| 层 | 能力 | 状态 | 说明 |
|---|---|---|---|
| **L0** | 用户态 `uid=0`（dumpstate 域） | ✅ **已达成** | 11-29 三轮复现；可读数据、跑命令 |
| **L1** | 内核任意读 | ✅ A 类 | kbig 4KB/次 |
| **L2** | 可写页任意写 | ✅ A 类 | `ro=0` 的页 |
| **L3** | UFS DMA 写普通可分配页 | ✅ A 类 | 落点 + 内容双可控（12-07） |
| **L4** | **写 `.text` / 造可执行映射** | ❌ **全断** | 五条独立路线闭合证据 |
| **L5** | KSU / susfs | ❌ 不可达 | 依赖 L4 |

### 3.2 ✅ 能做什么
- 临时 root（uid=0 dumpstate 域）读写 app 数据、跑 root 命令、备份/恢复。
- 内核任意读、可写页任意写、KASLR slide、任意 1 参内核函数调用（含 `commit_creds(合法 cred)`）。
- UFS DMA 落点可控 4KB 写（普通 DRAM 页）；`/proc/uh_log` 读 hyp 内部；`console-ramoops-0` 明文读崩溃现场。
- SELinux 等效 permissive（目标域）。

### 3.3 ❌ 做不到什么
- **写 `.text` / rodata**：CPU store（stage-2 RO）、UFS DMA（通路级拒绝）、SDHCI（fatal_exception）、EL2 `write_pgt3`（x1 不可控）全封。
- **造新的可执行映射**：hyp 每次页表落盘强制置 PXN(bit59)，无白名单；全镜像 RWX 2MB block = **0 个**。
- **加载任何 `.ko`**：`UH_LKM_BLOCK` 把 `load_module` DCE 删除 + `MODULE_SIG_FORCE=y` ⇒ `init_module` 永远 `-ENOEXEC`。
- **改 cred / SELinux enforcing**：KDP 护住全部 cred 字段（硬复位）；`enforcing` 走 `uh_call` 被拒。
- **kprobe / ftrace / BPF-JIT / kexec**：config 全未编。
- **给单个 App 授权 root**：无 su 二进制、无授权守护；自建 su 会被 DEFEX SIGKILL。

---
