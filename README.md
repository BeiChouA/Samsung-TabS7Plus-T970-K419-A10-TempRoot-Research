# Samsung Galaxy Tab S7+ (SM-T970) · Kernel 4.19 / Android 10 — Temp-Root & KernelSU Research Archive

> **Research archive, not a rooting tool.** Read [DISCLAIMER.md](DISCLAIMER.md) first.
> **研究档案，不是 root 工具。** 请先读 [DISCLAIMER.md](DISCLAIMER.md)。

---

## What this is

A documented security-research journey on a **bootloader-locked, stock Samsung Galaxy Tab S7+ (SM-T970 / gts7xlwifi)** running **Android 10 / kernel 4.19.81**. The goal was to determine whether *arbitrary kernel code execution* — and therefore KernelSU with susfs — is achievable on this device **without** unlocking the bootloader, flashing, or writing any partition.

**Target profile**

| Item | Value |
|---|---|
| Device | Samsung Galaxy Tab S7+ (SM-T970 / gts7xlwifi, CN) |
| Kernel | `4.19.81-19844723` (matching official Samsung OSS source) |
| Android | 10 (`ro.build.version.release=10`) |
| Bootloader | **Locked** — `flash.locked=1`, `verifiedbootstate=green`, `warranty_bit=0` |
| Red lines | No BL unlock · no partition write · no persistence · no Knox trip |

---

## What was achieved

- **User-space temporary root** (`uid=0`, `u:r:dumpstate:s0`) via **CVE-2026-43284 (DirtyFrag)** — page-cache write of `libdumpstateutil.so`, triggered through `bugreport`. Volatile: gone on reboot. *This is an executor, not a deliverable.*
- **Arbitrary kernel read** and **write-to-writable-pages** via a sysctl jump table.
- **Deterministic 4 KiB DMA write to arbitrary physical addresses** via UFS UTRL self-injection (own UTRD/UPIU/PRDT + doorbell).
- **Arbitrary one-argument kernel function call** via `task_work` + JOPP springboard.
- **KASLR slide** from `/proc/iomem` (`Kernel code`) with `init_cred.usage==4` as a hard check.

## What was NOT achieved — the main contribution

> **Start here:** [`docs/06_kernel_code_execution_campaign.md`](docs/06_kernel_code_execution_campaign.md) — a full narrative of *what we tried for the goal "make arbitrary kernel code run"*, why the goal cannot be substituted, how the central thesis changed once, and the six families of attempts with their outcomes.
> **先读这份：** `docs/06_kernel_code_execution_campaign.md` —— 「让任意内核代码跑起来」这一目标的完整攻关记录：目标为何不可妥协、命题如何演变、六大路线族各试了什么、结果如何，以及**与最接近的公开案例 S20 FE（4.19.113/锁 BL）的逐条对比——它没做、我们做过的 16 项尝试**（§3.7）。

This archive's real value is the **negative-result evidence chain**: *why KernelSU / kernel code execution is not reachable on a locked stock Samsung 4.19 kernel*. Key blockers:

| Goal | Why it fails | Evidence |
|---|---|---|
| Write to kernel `.text` | XPU per-VMID write bitmap rejects the write **event itself** — even writing the original bytes back causes `kernel_panic,bug` | `docs/03_dead_ends.md` |
| New executable mapping | EL2 stage-2 forcibly sets PXN / `PXNTable` (bit59) on every page-table write, no whitelist | `docs/03_dead_ends.md` |
| `insmod` a KernelSU `.ko` | `CONFIG_MODULE_SIG_FORCE=y` + `CONFIG_UH_LKM_BLOCK=y`; `load_module` success path is **compile-time DCE'd away** (ELF symtab: 0 hits) | `docs/03_dead_ends.md` |
| no-patch-text KernelSU | No `CONFIG_KPROBES`; dumpstate domain gets `-EPERM` on `init_module`; DEFEX + UH guard | `docs/03_dead_ends.md` |
| cred / SELinux tricks | KDP/RKP protects cred contents and `enforcing`; EL2 rejects `uh_call` | `docs/03_dead_ends.md` |

An independent external study on a **Samsung Galaxy S20 FE 5G (SM-G781W, kernel 4.19.113, locked BL)** reproduced the same wall: temporary root succeeded, KernelSU explicitly did **not** ("KernelSU: Not working; research and failed experiments only"). See `docs/05_cross_device.md`. That makes this a **class-level Samsung 4.19 limitation**, not a T970-only issue.

---

## Repository layout

```
.
├── README.md              ← this file
├── DISCLAIMER.md          ← legal / authorized-use notice (EN + 中文)
├── LICENSE                ← Apache License 2.0
├── THIRD_PARTY_NOTICES.md ← third-party sources: what was referenced vs. NOT copied (EN + 中文)
├── SECURITY.md            ← responsible disclosure contact
└── docs/
    ├── 01_research_archive.md   ← device profile, capabilities, red lines, verdicts
    ├── 02_methodology.md        ← evidence discipline, reliable-oracle rules, safety rules
    ├── 03_dead_ends.md          ← ADR ledger: every dead route and why
    ├── 04_cve_ledger.md         ← CVE triage for this kernel
    ├── 05_cross_device.md       ← what other 4.19 / Samsung devices tell us
    └── 06_kernel_code_execution_campaign.md  ← ★ full campaign narrative for the L4 goal
```

**Documentation only.** This archive contains **no executable code at all** — no scripts, no ready-to-run privilege-escalation payloads, no evidence screenshots/logs. All findings are described in prose in `docs/`.

> ### Read this before trying to reproduce / 复现前必读
>
> **What you can reproduce from this archive:** the *reasoning and negative results* — why arbitrary kernel code execution / KernelSU is not reachable on a locked stock Samsung 4.19 kernel. The evidence chain (test conditions → observed oracle → conclusion) is documented in full so an independent researcher can check it.
>
> **What you cannot reproduce from this archive:** a working exploit. **No scripts, helper binaries, or payloads are included** — by design (see [DISCLAIMER.md](DISCLAIMER.md)). Where `docs/` names a script or gives an address/offset, that is a **record of what we did**, not a runnable instruction. The numeric tables in `docs/01_research_archive.md` §2.6 are published **as research data to support verification of our conclusions**, not as a ready-to-use exploitation recipe; reproducing the described capabilities requires a matching device/firmware, an independent implementation, and your own authorized environment.
>
> 你能复现的是**推理与负结果**（为何此路不通），不是**可运行的利用**。本包**不含任何脚本/helper/载荷**，文档中出现的脚本名与地址是我们工作的**记录**，不是可照抄的指令；§2.6 的数值表是**支撑结论复核的研究数据**，不构成可直接使用的利用配方。复现所述能力需自备同型号设备/固件、独立实现，并在你自己的授权环境下进行。

---

## License

Apache License 2.0 — see [LICENSE](LICENSE). Use is further subject to [DISCLAIMER.md](DISCLAIMER.md).

**Third-party sources:** this archive references public research projects and articles (CVEs, papers, kernel patches, cross-device cases) but **contains no third-party source code** — only independently written documents. Ideas and published facts were referenced, never copied. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the itemized list and license notes.

**第三方来源**：本包引用了公开的研究项目与文章（CVE、论文、内核补丁、跨设备案例），但**不含任何第三方源码**——只有独立撰写的文档。借鉴的是思想与公开事实，从未复制代码。逐项清单与许可说明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
