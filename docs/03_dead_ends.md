# Dead Ends — ADR Ledger / 判死清单

> The core contribution of this archive: why each route fails, with reproducible reasoning.

## §4 历史路线裁决账本

> 格式：`ADR-NNN | 日期 | 路线 | 状态 | 为何否 / 什么能救活`。
> 状态：✅ 成功 / ❌ 判死（无复活条件）/ 🔒 被封死（换条件可复活）/ ⚠️ 曾判死已订正 / 🟡 未闭合。

### 4.1 写 `.text`（核心墙）

| 编号 | 路线 | 状态 | 为何否 / 救活条件 |
|---|---|---|---|
| ADR-001 | **UFS DMA 写 `.text`** | ❌ | **真打与 noop（原字节原样写回）都 `kernel_panic,fatal_exception`** ⇒ 通路级拒绝，与内容无关、与 master 无关（12-06 R34b 双证） |
| ADR-002 | CPU store 经用户 PTE 别名 | ❌ | stage-2 RO 是 EL2 硬墙；store 后数秒硬复位 |
| ADR-003 | CPU store 经内核线性映射 | ❌ | stage-1 `AP[2]=1` ⇒ 直接 fault |
| ADR-004 | SDHCI（SD 卡）DMA | ❌ | `kernel_panic, fatal_exception` |
| ADR-005 | kprobe / ftrace / BPF-JIT / kexec / hibernate / EFI | ❌ | config 六项全未编；arm64 `set_memory_*` 对非 vmalloc 地址 `-EINVAL` |
| ADR-006 | 门 A：EL2 `write_pgt3`（`str x1,[x0]`） | ❌ | `x1` = `task->pi_lock` 锁字（只能取 {0,1}）；`x0` 必须是真页表项；138 个 `bl uh_call` 站点无 1 参函数从 `[x0+N]` 取第二参数 |
| ADR-007 | 门 B：换 DMA master（dwc3/MDP/GPI/音频） | 🔒 | `.text` 是通路级拒绝，换 master 不可能有区别；"与 master 无关"是 **C 级推断**（只测 UFS/SDHCI），XPU `writeVmMask` 未挖出 |
| ADR-008 | 门 B：qce（加密引擎） | ❌ | 源码三重硬墙：vbuf 全程 `copy_from_user` 到 bounce buffer、pmem 两处硬拒、全驱动 0 处 `get_user_pages` ⇒ 落点不可控 |
| ADR-009 | GPU / KGSL | ❌ | 走 GPU 自己 IOMMU；CVE-2025-21479 依赖 6.x 五级 IB，T970 = Adreno 650(A6xx) 四级 |
| ADR-010 | ADSP / fastrpc | ❌ | PXN=1 + 无内核映射 |
| ADR-011 | eBPF / JIT | ❌ | `bpf_jit_compile` 是**弱符号占位**、`/proc/sys/net/core/bpf_jit_enable` 不存在 ⇒ 只有解释器，无 JIT。**附带资产**：`unprivileged_bpf_disabled=0` + bpf syscall 可用，若换带 JIT 的内核，BPF JIT spray 是现成路 |

### 4.2 造可执行映射

| 编号 | 路线 | 状态 | 为何否 / 救活条件 |
|---|---|---|---|
| ADR-012 | 运行期新建表（vmalloc/module/用户子树） | ❌ | 表描述符 **bit59（表级 PXN）=1** ⇒ 子树 NX；内核源码无 table-PXN 定义 ⇒ 是 EL2 加的 |
| ADR-013 | 全镜像找现成 RWX 2MB block | ❌ | 512 项全覆盖：`PXN=0 ∧ AP2=0` 的 block **= 0 个** |
| ADR-014 | 清叶子 PTE 的 PXN(bit53) | ❌ | 表级 bit59 先拦死 |
| ADR-015 | fixmap `bm_pte` | ❌ | 在 `.rkp_bss ⊂ RKP_RO_SECTION`，只读 |
| ADR-016 | 自建页表（fake L1/L2/L3） | 🔒 | 死在第 ⑤ 步：必须写 `init_mm` 页表页 ⇒ `ro=1` ⇒ 硬复位；除非有 EL2 代写（门 A） |

### 4.3 写页表页 / 让 hyp 改权限

| 编号 | 路线 | 状态 | 为何否 / 救活条件 |
|---|---|---|---|
| ADR-017 | 直接写 `ro=1` 页表页（含 noop 写原值） | ❌ | **写即硬复位**；noop 也一样 |
| ADR-018 | hyp `mode-0` 把 `.text` 放 RW | ❌ | 源码级：mode-0 要求目标 `pa` 是 type2（**页表页**），叶页**直接 return** |
| ADR-019 | `__dma_clear_pte(ptep)` 喂 `.bss`/vmalloc 槽 | 🔒 | hyp 拒绝"非页表项地址" ⇒ 无 oops 硬复位；ptep 换成**真页表项**可过 |
| ADR-020 | `pgd[0]` 走 mode-0 释放 pmd 表页 | 🔒 | 机制成立，但 hyp 把"新值"（=0）写进 ptep ⇒ `pgd[0]` 清零 ⇒ 内核镜像映射消失；需 `__dma_update_pte` 写回原值（要第二参数 = 门 A） |
| ADR-021 | DMA 写 `mm->pgd` 页（O_DIRECT/gup） | ❌ | 进程进**内核 R 态不可杀自旋**，`pread` 永不返回（两次复现） |
| ADR-022 | UTRL 自注入写 `mm->pgd` 页 | 🟡 | **从未实弹**；pgd 页在 `uh_heap_region` 内 ⇒ XPU 可能拦；但 UTRL 绕开 gup，值得做（见 §7 S2） |

### 4.4 模块加载 / 提权

| 编号 | 路线 | 状态 | 为何否 / 救活条件 |
|---|---|---|---|
| ADR-023 | `insmod` 自编 `.ko` | ❌ | `MODULE_SIG_FORCE=y` + `UH_LKM_BLOCK=y`；自编 ko 密码学上不可能加载（实测返回 Exec format error，非 EPERM） |
| ADR-024 | 改 `lkm_block()`（8 字节）开加载器 | ❌ | **前提作废**：`load_module`/`do_init_module`/`simplify_symbols` 在 ELF symtab **全 0 命中** ⇒ 整段被 DCE 删除，没有加载器可"开" |
| ADR-025 | no-patch-text KSU | ❌ | 本机无 KPROBES/fallback + dumpstate 域 `-EPERM` + DEFEX + UH_LKM_BLOCK 四层；F9360 起点是 `kernel:s0`，不可类比 |
| ADR-026 | 第 4 条路（不写 `.text`、不经 `load_module`） | ❌ | 只有 1 参调现成函数，无任何"字节→EL1 可取指代码"入口 |
| ADR-027 | 直接改 `cred->uid` / `cap_effective` | ❌ | KDP 护住 cred **全部字段**（不只前 16B），硬复位 |
| ADR-028 | `task->cred = &init_cred` | ❌ | `RKP CRED PROTECTION VIOLATION` 硬复位 |
| ADR-029 | `commit_creds(伪造 cred)` | ❌ | 回调确实执行了，但 uid 不变 + 硬复位 ⇒ EL2 `prepare_ro_creds` 拒绝 |
| ADR-030 | 直接写 SELinux `enforcing` | ❌ | Oops `9600004f`（WnR=1）⇒ stage-2 只读；`enforcing_set()` 走 `uh_call` 被 EL2 拒绝并复位 |
| ADR-031 | UMH（usermode helper） | ❌ | SELinux `neverallow kernel … execute_no_trans`；`corehelper_exec` 路径在固件里不存在 |

### 4.5 页错误 / COW / 其它

| 编号 | 路线 | 状态 | 为何否 / 救活条件 |
|---|---|---|---|
| ADR-032 | `do_wp_page` / `wp_page_copy` 传伪 `vmf` | ❌ | `pte_map_lock()` 用 `mm->pgd + pmd + addr` **重算 `vmf->pte`**，把注入的 vmalloc 地址覆盖成线性映射地址 |
| ADR-033 | `finish_fault` / `alloc_set_pte` 传伪 vmf | ❌ | `alloc_set_pte` 里 `if (!pte_none(*vmf->pte)) return VM_FAULT_NOPAGE` ⇒ 预置 PTE 就早退 |
| ADR-034 | 手工挂 `tasklet_vec`（per-cpu 写） | ❌ | per-cpu 区写不进去；有效变体 = `task_work → __tasklet_schedule` |
| ADR-035 | 打 hypervisor 自身 | ❌ | hyp 镜像（`removed_region@80B00000`，121MB）**不在 EL1 可见 DRAM**，读不到写不到；registry 页 ro=1 且写入要整页填 0xFF；严格模式实测为开 |
| ADR-036 | 刷 boot / 解锁 / Magisk 修补 | ❌ | 违反红线（解 BL / 写分区 / Knox 熔断） |

### 4.6 早期 CVE 判定（4.19.81 / SPL 2020-10）

| CVE | 判定 | 依据 |
|---|---|---|
| CVE-2022-20421（BadSpin） | 🟡 主攻过，S5 卡住 | S0–S4 实机通；`vuln_mode_detect` 因 `binder_proc`(664B→kmalloc-1024) 与 tty buffer(2080B→kmalloc-4096) **桶不匹配**结构性不可行；绕过方案 = 硬编码 `inner_lock=0x278` 直走 `do_exploit()` |
| CVE-2026-43284（DirtyFrag） | ✅ 已打通（用户态） | 临时 root 的唯一已验证资产；`CONFIG_USER_NS` 未编 ⇒ 不能用于内核提权 |
| CVE-2026-43499（GhostLock） | ❌ | 4.19 写原语 10 发判死（configfs `+0x20` 错位、fops 落点不可控） |
| CVE-2020-0423 | ❌ 已修 | 零售 `binder_release_work` 锁内读 `[x27,#0x10]`，锁外全用 `w24` |
| CVE-2021-1048 | ❌ 纯 DoS | UAF 对象是 filp 专用 384B cache，无提权原语 |
| CVE-2023-20928 | ❌ 前提不成立 | `vm_munmap` 用 `down_write_killable` 全程持写锁 |
| CVE-2026-64560 | ❌ 张冠李戴 | 「4.19.90/140/194 受影响」实为 20421 的影响列表；64560 是 v5.7 引入 |
| CVE-2019-2215 | ❌ 已修 | 含 `bl __wake_up` + `bl synchronize_rcu` |
| CVE-2022-20368 | ❌ 不可达 | shell `CapEff=0` 无 CAP_NET_RAW |
| CVE-2021-0920 | ❌ 冻结 | `unix_gc()` 同步 + 无 workqueue/timer/call_rcu + userfaultfd ENOSYS |
| CVE-2026-31431（Copy-Fail） | ❌ 根因级 | `CONFIG_CRYPTO_USER_API_AEAD` 与父项均未编；`alg_socket` 策略只给 getattr |
| CVE-2024-31317（Zygote） | ❌ 结构性 | T970 有 `usap32×2 + usap64×2`，USAP 阻断；即便绕开也只到 uid=1000 |

---


## §7 未解待办

### 7.1 三个未闭合问题

| 编号 | 问题 | 状态 |
|---|---|---|
| U1 | `prepare_kernel_cred` 到底卡在哪（alloc 失败 / 入口检查 / JOPP 约束） | 需换判据（读 `cred_jar` 的 `cpu_slab->freelist` 前后变化） |
| U2 | `.text` 写拦截机制是 RKP 还是 XPU | **已闭合为 XPU per-VMID 写位图**；`writeVmMask` 具体值仍未挖出 |
| U3 | EL1 代码执行整体可行性 | **三条全断**（`.text` 写 / 可执行映射 / 用户页借 EL1） |

### 7.2 七条候选与诚实概率（C 类，未核实）

| # | 候选 | 概率 | 前置 |
|---|---|---|---|
| 1 | 改 RKP `ro_bitmap` | ~15% | 需要写 ro=1 页（又回到硬复位） |
| 2 | **XPU VMID 9/10/11** | **唯一真未知** | 需挖 `writeVmMask`；静态审计 `tz.mbn` |
| 3 | GPU | 基本不行 | Adreno 650 四级页表 + 自己 IOMMU |
| 4 | 3 参调用 | 工具升级非突破口 | 需先有 2/3 参可达原语 |
| 5 | `free_ro_pages` | 低 | 机制未验证 |
| 6 | 未建模 hyp cmd（10–20%） | 10–20% | **需静态审计 hyp 镜像**（读不到，只能盲发 SMC） |
| 7 | crypto / notifier | 需可执行页 | 循环依赖 |

**总体短期把握 ≈15%**；只有 #2 / #6 未离线判死，且都只需静态审计。

### 7.3 下一步（按性价比）

- **S2（唯一还值得打的实验）**：UTRL 自注入写**自己的 `mm->pgd` 页**。对照组 = 普通可分配页（判据 `8877665544332211` 式）；实验组 = `mm->pgd` 页（判据 = DMA 后 kbig 读回内容变没变，**不是"复位与否"**）。若成 ⇒ 造 `bit59=0` 的 1GB 映射 ⇒ 用户页 EL1 可执行。
  ⚠ 两个前置坑：pgd 页在 `uh_heap_region` 内（XPU 可能拦）；若要把 shellcode 放内核 VA，目标改成 `swapper_pg_dir` 页。
- **S3（零风险校准，建议先做）**：1 参调用 `__pte_alloc_kernel(&自己进程的 pgd[K])`（K 选不用的 1GB 槽），只替换自己进程的一个 pgd 项，失败最多本进程崩。用来把 PGT1/PGT2 模型从"反汇编推断"升到"实测"。
- **S4（若 S2 也失败）**：那才是真终局 —— 需与用户重新确认「用户态 root + 隐藏」能否作为另一交付（K00 §1.4 目前否决，那是用户裁决，不能替改）。

---
