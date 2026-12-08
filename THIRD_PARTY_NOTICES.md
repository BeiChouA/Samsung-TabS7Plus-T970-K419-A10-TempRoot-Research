# Third-Party Notices / 第三方来源声明

> This archive references a number of public security-research projects and articles.
> This file states **what was referenced, what was borrowed, and — explicitly — what was NOT copied**.
> 本档案引用了若干公开的安全研究项目与文章。本文件说明**参考了什么、借鉴了什么，以及明确声明没有复制什么**。

---

## 0. 一句话结论 / Bottom line

- **本包不含任何源代码**：无 `.c` / `.h` / `.so` / `.ko` / 二进制 payload / Python 或其他脚本；本包是纯文档档案（`docs/` + 本文件与许可/免责文件）。
- 我们借鉴的是**公开事实**：CVE 机理、论文结论、内核补丁形态、跨设备对照结论、方法学教训。这些属于**思想与事实**层面，不受版权保护。
- 因此本包的 **Apache-2.0 授权不需要、也不会被任何 GPL / MIT 项目"传染"**——因为从未复制其受版权保护的表达（源代码或文档原文）。
- 出于透明与对原作者的尊重，下面逐项列明来源、许可（如可核实）、用途，以及是否复制代码（**全部为"否"**）。

---

## 1. 为什么"借鉴思路"不构成版权衍生 / Why ideas are not derivative works

版权保护的是**表达 (expression)**，不保护**思想、事实、方法、系统 (ideas, facts, methods, systems)**。这是通行的法律原则：

- 伯尔尼公约及各国著作权法普遍采用**思想/表达二分法**；
- 美国 `17 U.S.C. § 102(b)` 明确：版权不延及任何思想、程序、过程、系统、操作方法、概念、原理或发现本身；
- 中国《著作权法》同样不保护思想、事实与方法，只保护具有独创性的**表达**。

构成"衍生作品"通常需要**复制或改编受版权保护的表达**——例如照搬源代码、翻译或改写他人文档的原创措辞。本档案：

1. 文档为**独立撰写**，基于我们自己在设备上的实验记录与推理；
2. **未复制、未翻译、未改写**任何第三方源代码或文档原文；
3. 引用的论文/仓库结论，均作为**事实与方法学参照**并注明出处；
4. 未纳入任何 GPL / MIT 项目的一行代码。

**结论**：本包是一个独立创作的研究档案，不是任何第三方项目的衍生作品。

---

## 2. 许可兼容性说明 / License compatibility

- 由于**未纳入任何 GPL 代码**，本包内部不存在 Apache-2.0 与 GPL 的兼容性冲突。
- 上游 `mitschud/DirtyFrag` 明确为 **GPL-2.0-only**，其 README 声明不能吸收 GPL-3.0-only 代码——我们**未吸收其任何代码**，仅参考其公开披露的漏洞机理。
- 提示（供下游读者参考，与本包文档本身无关）：Apache-2.0 与 **GPL-2.0-only** 通常不兼容；若有人要把 Apache-2.0 许可的代码并入 GPL-2.0-only 项目，需另行评估。本包以文档为主，不涉及该情形。
- 对**无 LICENSE** 的仓库：仅引用其公开可见的事实与链接，**不复制内容、不声称获得任何授权**。

---

## 3. 参考来源逐项清单 / Itemized references

> "复制代码"一栏全部为**否**。License 一栏标注 "未核实" 者，表示本档案未独立验证其许可，**请读者以该上游仓库当前声明为准**；这不影响本包的授权，因为本包未使用其代码。

### A. 漏洞机理 / 公开论文 / 内核补丁（公开事实与思想）

| 来源 | 作者 / 组织 | 许可 | 我们借鉴了什么 | 复制代码 |
|---|---|---|---|---|
| `0xkol/badspin`（CVE-2022-20421 官方利用）及论文《Racing Against the Lock》 | Moshe Kol / JSOF | MIT（项目）；论文为公开出版物 | qspinlock UAF 的类型混淆思路、KASLR 绕过范式；本包仅记录"我们试过、在 T970 的 S5 卡住"的结论 | 否 |
| JSOF 论文 PDF (`0xkol.github.io/assets/files/...`) | JSOF | 公开论文 | 漏洞机理与影响版本（5.4/5.10，4.19 需重算偏移）——事实引用 | 否 |
| `mitschud/DirtyFrag`（CVE-2026-43284 上游） | mitschud | GPL-2.0-only | `splice` 只读页 → skb frag → `esp_input` 原地解密写回的**机理描述**；我们据此在自己的设备上独立复现并写文档 | 否 |
| DirtyFrag 内核补丁 `f4c50a40…` / BadSpin 补丁 `a0e44c64…` | Linux kernel / Android common kernel | GPL-2.0（内核） | 补丁形态与"T970 是否打补丁"的核对结论——公开事实 | 否 |
| `diabl0w/DFRoot`（借 DirtyFrag 写 `.ko` 加载 KSU） | diabl0w | 未核实 | 5.10+ KMI 覆盖范围的对照结论——事实引用 | 否 |
| `copy.fail`（Copy-Fail / CVE-2026-31431） | Theori | 公开研究站 | AF_ALG in-place 解密越界写的机理对照——事实引用 | 否 |
| bsauce / arttnba3 中文 CVE 分析博客 | 各作者 | 公开博客 | 竞态/喷堆方法学教训——思想层面引用并注明出处 | 否 |
| POC2024《GPUAF – Two ways of Rooting All Qualcomm based Android phones》 | 演讲者 | 公开演讲 | KGSL dma_buf UAF 链式利用的方法学——事实引用 | 否 |
| Google Android OffSec 博客（CVE-2024-23380） | Google | 公开文章 | GPU 内存破坏 root 方法学参照 | 否 |
| Android `init/README.md`（`STATIC_USERMODEHELPER`） | AOSP | Apache-2.0（AOSP） | UMH 口径的权威定义——事实引用 | 否 |
| SELinux `policydb.c` 参考（android-review 3009995） | AOSP / Google | Apache-2.0 / GPL（内核） | `permissive_map` 语义——事实引用 | 否 |
| docs.kernel.org / AOSPxref / XDA AIK 等文档站 | 各维护者 | 各自公开许可 | 文件系统语义、Framework 交叉、镜像解包的事实核对 | 否 |

### B. 阅读过的开源利用实现（未复制任何代码）

| 仓库 / 项目 | 许可 | 我们借鉴了什么 | 复制代码 |
|---|---|---|---|
| `yoyicue/xpad2-ksu-lateload` v0.2.1 | GPL-2.0（基于 KernelSU upstream GPL，已核实） | "4.19 上 KSU late-load 可行、靠 137 符号 SHN_ABS 重定位"这一**结论**；同时指出其设备 MT8797 **无 `UH_LKM_BLOCK`**，故不可移植——对照结论 | 否 |
| `sarabpal-dev/KernelSU-Next` v3.3.0 | GPL-2.0（KernelSU fork） | 官方 LKM `.ko` 的存在与"去 altinstructions + SHN_ABS"配方作为**对照样本**；T970 因编译期硬门加载失败——失败结论 | 否 |
| KernelSU / SukiSU / BakaSU 生态 | GPL-2.0（KernelSU 及其 fork） | KSU 的 susfs 目标、no-patch-text Patch 分支（kprobe fallback）的**技术路线认知**——思想层面 | 否 |
| `NebuSec/CyberMeowfia`（GhostLock 披露方） | 未核实 | CVE-2026-43499（rtmutex `remove_waiter()` UAF）的**漏洞本体事实** | 否 |
| `yijiacloud/ghostlock-cve-2026-43499-4.19-k40`、`Repobor/...-thyme`、`awjdxcy/ghostlock-pju110-4.19-ksu` | 未核实 | 4.19 线上"已有完整交付形态 / 4.19+KSU 完整实现"的**存在性结论**；均非三星、偏移不可照搬 | 否 |
| `sarabpal-dev/IonStack-S22U`、`JoinChang/ghostlock-oneplus`、`x-spy/CVE-2026-43499-popsicle` | 未核实 | 5.10 移植与多上游生态的**对照结论** | 否 |
| `natsuu233/GhostLock-MatePad11` | **无 LICENSE**（仓库自述 research-only） | 4.19.157 同 LTS 的**最接近外部实现**；方法学要点（慢速 IO 拉长窗口、`tcp_mem` 读桥、写址几何）——仅引用公开可见事实与结论，**未复制其内容、不声称授权** | 否 |
| `YuKongA/ghostlock-app`（Apache-2.0，已核实） | Apache-2.0 | 其 `SUPPORTED_DEVICES` 表"无三星、无 4.19"的**事实核对** | 否 |
| `BuSung-dev/Root-My-Galaxy`、`NanoTurtle1145/root-my-s24` 等三星生态 | 未核实 | 三星 KDP/RKP/DEFEX 方法论与 Knox/SELinux 生存技术的**公开结论** | 否 |
| `marin-m/vmlinux-to-elf` | 未核实 | CLI 在本环境双失败的**工具结论**；我们自写脚本恢复符号 | 否 |

### C. 对照案例 / 设备生态（结论引用，非代码来源）

| 来源 | 用途 | 复制代码 |
|---|---|---|
| `jojobear691/SM-G781W-HYJ1-GhostLock-Temporary-Root`（S20 FE 5G / 4.19.113 / 锁 BL） | ★ 最接近的公开同构案例：临时 root 成功、**KernelSU 明确失败**；其 Attempt 65/69 的失败结论被我们引用作"类级别三星 4.19 限制"的佐证——事实引用 | 否 |
| S22U / Z Fold4 (F9360) / A53 的 Root-My-Galaxy 系 5.10 KSU 案例 | "三星 KSU 成功案例全在 5.10+"的对照事实 | 否 |
| xpad2 (MT8797) / CLK-AN00 / MatePad11 / OPPO A36 等非三星 4.19 案例 | "4.19 KSU 成功案例全在非三星、无 `UH_LKM_BLOCK`"的对照事实 | 否 |
| 酷安帖子 `coolapk.com/feed/74675917` | "临时 root 用上 KSU"的讨论线索——事实引用 | 否 |

---

## 4. 处置原则与更正 / Policy and corrections

1. **不复制**：未从上述任何项目复制源代码或文档原文到本包。
2. **只引事实**：对无 LICENSE 或未核实许可的项目，仅引用公开可见的事实与链接，不复制内容、不声称授权或背书。
3. **注明出处**：所有引用的论文、仓库、文章均在正文 `docs/` 中标注来源；本文件作统一索引。
4. **欢迎更正**：若任一上游认为本包对其工作的描述不准确或引用不当，请通过 [SECURITY.md](SECURITY.md) 中的联系方式告知，我们会核实并更正或移除相关表述。
5. **不背书**：列出某项目不代表本项目认可其安全性、可用性或立场。

---

## 5. 与本包授权的关系 / Relation to this archive's license

本包整体以 [Apache License 2.0](LICENSE) 授权，并受 [DISCLAIMER.md](DISCLAIMER.md) 约束。上述第三方来源**不因此获得或失去任何授权**；其各自权利仍归原作者所有。使用本包即表示你已阅读本声明。
