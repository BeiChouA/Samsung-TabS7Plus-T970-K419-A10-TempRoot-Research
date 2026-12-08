# Cross-Device Evidence / 跨机证据

## §6 跨机禁区

| 机型 | 内核 | 成功路线 | 与 T970 的关键差异 |
|---|---|---|---|
| **S22U**（SM-S9080） | 5.10.43 | IonStack exp64 + 官方 KSU ko（去 altinstructions + SHN_ABS 132/132） | **GKI 5.10，有 KSU**；T970 是 4.19 非 GKI + `UH_LKM_BLOCK` ⇒ ko 不可照搬 |
| **M8P**（BKQ-N49） | 6.12.38 | GhostLock App（6.12 树形 waiter → `select_stack`） | T970 是 6.1 之前的 4.19；profile / payload 完全不同 |
| **魅族21**（M461H） | 6.1.25 | GhostLock 官方 offsets + `tcp_zerocopy{compact_waiter=1}` | T970 无 GhostLock 写原语（10 发判死） |
| **荣耀10**（COL-AL10） | 4.14.116 | CVE-2022-22706 Mali page-cache 写 → installd dexopt | 漏洞与链路完全不同 |
| **S908W / Android 15 / 5.10.226** | 5.10.226 | 社区 GhostLock S22U 案例 | **非本机固件**，偏移严禁沿用 |
| **S20 FE 5G**（SM-G781W，r8q）★ 同构反证 | **4.19.113** | GhostLock 临时 root **成功**（UID0 / `u:r:shell:s0`，Enforcing，green/locked）；**KSU 明确失败** | 2026-12-08 查得 `jojobear691/SM-G781W-HYJ1-GhostLock-Temporary-Root`。与 T970 几乎同构（骁龙 4.19 + 锁 BL + GhostLock）——**独立佐证「三星 4.19 锁 BL 下 KSU 装不上」不是 T970 个案** |

> **★ 2026-12-08 新证据 · 找「三星 4.19 成功临时 root + 用上 KSU」的结果**：
> **不存在这样的公开案例。** 最接近的 S20 FE（SM-G781W / 4.19.113 / 锁 BL / green）把 GhostLock 临时 root 做到了 UID0，但 README 明确 `KernelSU: Not working; research and failed experiments only`，`docs/KERNELSU-STATUS.md` 逐字「KernelSU is not installed by this repository and was not achieved on the SM-G781W HYJ1 stock kernel」。
> - 失败原因与 T970 **逐条同构**：`CONFIG_UH_LKM_BLOCK=y`（LKM guard 在签名校验前就拒普通 ELF 模块路径）+ `CONFIG_MODULE_SIG_FORCE=y` + `CONFIG_UH_RKP=y` + `CONFIG_STRICT_MODULE_RWX=y` + `CONFIG_SECURITY_DEFEX=y`；「UID 0 alone does not override either in-kernel decision」。
> - Attempt 65 手工重定位镜像绕过正常模块注册 → `kernel_panic,fatal exception` 复位；Attempt 69 只读页表诊断证明 payload 页**共 PMD 且 `PXNTable` 置位**（= T970 的 bit59/PXN 墙）。作者仍在 "help wanted"，未解决。
> - **三星上 KSU 的成功案例全是 5.10+**（F9360 5.10.236 / A53 5.10.237 / S22U 5.10.43，均 Root-My-Galaxy 生态）；4.19 的 KSU 成功案例全是**非三星**（xpad2 MT8797 4.19.191、CLK-AN00 MT6833、MatePad11 / OPPO A36 4.19.157）且无 `UH_LKM_BLOCK`。`not_samsung.sm8250-4.19`（S20 FE 自编内核）虽能让 KSU 跑但要**解 BL 刷自编内核**（T970 红线）。
> - **结论**：这条新证据**加强**既有终局（§4.4 模块加载判死、§7 三条全断），不翻案。本地早有裁决「4.19 的三星 KSU 成品为零，官方与社区最低三星 KMI = android12-5.10」被外部一手仓库独立证实。
>
> **★ 2026-12-08 追问三连的回答**（用户问「还有没有别的 / 临时 root 方式和我们一样吗 / 他攻 KSU 的办法我们试过吗」）：
> 1. **还有没有别的**：无。又查了 `YuKongA/ghostlock-app`（把 CVE-43499 做成「临时 root + 自动加载 KSU」成品 App，宣称兼容 KernelSU/SukiSU/BakaSU/KowSU）——其官方 `SUPPORTED_DEVICES` 表**无一台三星、无一行 4.19**（最低 `5.10.236-android12` Sony Xperia 5 IV）。成品工具路线也不覆盖本机。
> 2. **临时 root 方式一样吗**：**不一样，是不同漏洞**。T970 的临时 root = **CVE-2026-43284 DirtyFrag**（page-cache 写 `libdumpstateutil.so` → `bugreport` 拉起 `uid=0/u:r:dumpstate:s0`）；S20 FE 的临时 root = **CVE-2026-43499 GhostLock**（rtmutex PI UAF，`u:r:shell:s0`）。共同点只是「用户态 UID0 执行器、重启即失、非 KSU」；漏洞机理与落点全不同。**本机 CVE-43499 已判死**（U02 写原语 10 发、fops 落点不可控）——所以连"先用和他一样的漏洞打进内核"这条路在本机也不通。
> 3. **他攻 KSU 的办法我们试过吗**：**全试过，而且更深入**。S20 FE 只有两招：① 普通 `init_module/finit_module` 加载 → 被 `UH_LKM_BLOCK` 挡（=本机 ADR-023）；② Attempt 65 手工重定位镜像绕过模块注册 → panic + `__this_module` 重定位到 null（=本机 ADR-024/026 的 manual-ko-load 路线，本机已离线判定积木不足）。他没做出 RKP 安全的可执行映射（Attempt 69 只诊断出 `PXNTable` 置位）；本机则已把 `.text` 写、可执行映射、用户页借 EL1 三条终点层全测并封死（§4.1–4.3）。**⇒ 对方是"刚起步且公开的失败"，我们是"更彻底的失败"，没有可抄的新方法**。

**通用禁区**：
- 任何机型的 `offsets` / `payload` / `.ko` 不可跨机照搬（profile 按内核 commit + waiter 形态绑定）。
- 任何「刷 boot / 解 BL / 装 Magisk」建议一律否决（红线）。
- 上游 README 的 "Tested" 只代表作者设备；先做本机前置能力墙实测（cap / config / sepolicy）。

---
