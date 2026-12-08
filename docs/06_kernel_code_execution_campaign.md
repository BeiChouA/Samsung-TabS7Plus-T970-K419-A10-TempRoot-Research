# The Kernel-Code-Execution Campaign / 让内核代码跑起来 —— KSU 前提目标的全部尝试

> **This document answers one question:** *For the goal "make arbitrary kernel code run" (the only prerequisite for KernelSU), what exactly did we try, in what order, and why did each attempt succeed or fail?*
> **本文只回答一个问题**：为了「让任意内核代码跑起来」这个 KSU 的唯一前提，我们**到底试了什么、按什么顺序、每条为什么成或不成**。

---

## 0. The goal and why it cannot be substituted / 目标与为何不可妥协

### 0.1 Causal chain / 因果链

```
susfs (hide root)
  └─ requires KernelSU
       └─ requires kernel-mode capability (LKM / kprobe / hook)
            └─ requires ARBITRARY KERNEL CODE EXECUTION (EL1 executing our bytes)
```

This chain was fixed by the device owner and **could not be substituted**. In particular:

- Temporary root (`uid=0` in the `dumpstate` SELinux domain) is an **executor / channel**, not a deliverable — it cannot load a module, cannot write kernel memory, and does not provide per-app root grants.
- "Just give up on KSU" was explicitly rejected as an endpoint.

**Owner's rulings (verbatim, translated):**

| Date | Ruling |
|---|---|
| 2026-11-17 | "T970's only goal = kernel-mode write capability"; "do not use DirtyFrag user-space `uid=0` as a substitute deliverable" |
| 2026-12-05 | "Goal = make arbitrary kernel code run" |
| 2026-12-06 | "We need KSU's susfs, so we must achieve arbitrary kernel code execution"; "stop proposing 'we can't do KSU'" |
| 2026-12-08 | "Temporary root (`uid=0` dumpstate domain) **is** an achievement, record it as such"; "goal remains: arbitrary kernel code execution" |

### 0.2 Device / 设备

| Item | Value |
|---|---|
| Device | Samsung Galaxy Tab S7+ (SM-T970 / gts7xlwifi, CN) |
| Kernel | `4.19.81-19844723` (official Samsung OSS source available locally) |
| Android | 10 |
| Bootloader | **Locked** — `flash.locked=1`, `verifiedbootstate=green`, `warranty_bit=0` |
| Security | Samsung RKP + QHEE EL2, KDP, DEFEX, `CONFIG_UH_LKM_BLOCK=y` |
| Red lines | No BL unlock · no partition write · no persistence · no Knox trip · no action that could leave the device unable to work after reboot |

---

## 1. The central thesis changed once — and that correction matters / 命题演变（最重要的一处订正）

This is the single most misunderstood part of the campaign. There were **two different propositions**, and the first was proven impossible.

### 1.1 Old proposition (2026-12-06 21:4x) — **VOID** / 旧命题（作废）

> "If we can write 8 bytes to `.text`, we can change `lkm_block()` from `return 2` to `return 0`, which re-opens the module loader; then we just `insmod` a KernelSU `.ko`."

**Why it died:** the module loader does not exist at runtime. Three independent checks:

1. ELF `.symtab` (152,400 symbols, including `static`): `load_module`, `do_init_module`, `simplify_symbols`, `elf_header_check`, `lkm_block` — **all 0 hits**.
2. Disassembly of `__arm64_sys_init_module`: total length **`0x1cc`**; after the ELF checks pass it goes straight to `printk("UH: LKM is not allowed by Samsung security policy.")` → `vfree` → return `-ENOEXEC`. **No `bl load_module` anywhere in the function.**
3. Root cause: `lkm_block()` is a compile-time constant `return 2`; `elf_header_check()` folds to always `-ENOEXEC`; everything after `load_module` is unreachable and was removed by the compiler (DCE).

⇒ **There is no loader to "open". Writing those 8 bytes would achieve nothing.**

### 1.2 New proposition (2026-12-06 23:0x onward) / 新命题（现行）

> "Obtain **EL1 code execution** (run code we wrote in kernel mode), then **manually load** the KernelSU `.ko` ourselves."

Building blocks that *do* exist: `apply_relocate_add` at `0xffffff800809ace4`, `module_alloc` at `0xffffff800809ac34`. But as Section 4.4 below shows, even these are not enough on this kernel.

---

## 2. Starting capability baseline / 出发点：手上有什么

Before attacking L4, we had already established (all A-class, device-measured):

| Level | Capability | Status |
|---|---|---|
| L0 | User-space `uid=0` in `u:r:dumpstate:s0` (DirtyFrag, CVE-2026-43284) | ✅ reproducible 3× |
| L1 | Arbitrary kernel **read** (sysctl jump table, 4 KiB/command) | ✅ |
| L2 | Arbitrary write to **writable** pages (`ro=0`) | ✅ |
| L3 | UFS UTRL self-injection: 4 KiB DMA write to **arbitrary physical address**, content controllable (ICE crypto bit disabled) | ✅ 2026-12-07 |
| — | Arbitrary **1-argument** kernel function call (`task_work` + JOPP springboard) | ✅ |
| — | KASLR slide via `/proc/iomem`, hard-checked by `init_cred.usage==4` | ✅ |
| **L4** | **Write `.text` / create an executable mapping** | ❌ **the wall** |
| L5 | KernelSU / susfs | ❌ depends on L4 |

So the problem had been reduced to a single question: **can we turn our bytes into code the CPU will fetch at EL1?** Six families of attempts answered it.

---

## 3.六大路线族 / Six families of attempts

### 3.1 Family A — Writing to `.text` / 直接写内核代码段

**Goal:** overwrite kernel code (either with our code, or with a no-op to test whether the write itself is blocked).

| Attempt | What we did | Result |
|---|---|---|
| A1 · CPU store via user PTE alias | Redirect a user PTE to `.text` PA, then store | stage-2 RO; device resets seconds later |
| A2 · CPU store via kernel linear map | Direct write to linear alias | stage-1 `AP[2]=1` → fault |
| A3 · UFS DMA to `.text` PA | Self-injected UTRL, PRDT → `.text` physical address | **`kernel_panic,fatal_exception`** — and crucially, **writing the original bytes back (noop) panics too** ⇒ the write *event* is rejected, not the content |
| A4 · SDHCI (SD card) DMA | Same target via SD controller | `kernel_panic, fatal_exception` |
| A5 · EL2 `write_pgt3` (`str x1,[x0]`) | Try to use the hypervisor's own 8-byte write primitive | `x1` = `task->pi_lock` lock word (only {0,1}); `x0` must be a real page-table entry; **none of the 138 `bl uh_call` sites derives a second argument from `[x0+N]`** |
| A6 · Swap DMA master (dwc3/MDP/GPI/audio/qce) | Try another master, since UFS/SDHCI both failed | No difference expected; `.text` rejection is path-level. Caveat: "master-independent" is a **C-class inference** (only 2 masters tested); XPU `writeVmMask` value was never extracted |

**Verdict:** `.text` is closed. A6 is the only part not exhaustively proven — see Section 6.

### 3.2 Family B — Creating a new executable mapping / 造可执行映射

**Goal:** if we cannot overwrite existing code, put our code somewhere new and mark that page executable.

| Attempt | What we did | Result |
|---|---|---|
| B1 · Runtime page tables (vmalloc / module / user subtree) | Build new PTEs pointing at our bytes | Table descriptor **bit59 (PXNTable) = 1** ⇒ whole subtree is NX. The kernel source has no table-PXN constant ⇒ it is added by EL2 on every page-table write, no whitelist |
| B2 · Search all images for an existing RWX 2 MiB block | Scan 512 block descriptors | `PXN=0 ∧ AP2=0` block count = **0** |
| B3 · Clear leaf PTE PXN (bit53) | — | Table-level bit59 blocks first |
| B4 · `fixmap` / `bm_pte` | — | Inside `.rkp_bss ⊂ RKP_RO_SECTION`, read-only |
| B5 · Build fake L1/L2/L3 tables | Three anonymous pages, pagemap → PA, fake descriptors | Dies at step ⑤: requires writing `init_mm` page-table pages (`ro=1`) ⇒ hard reset. Only an EL2-side writer (Family A5) could do it |

**Verdict:** no executable mapping can be created at runtime.

### 3.3 Family C — Module loading / 模块加载

**Goal:** avoid writing `.text` ourselves; make the kernel copy our code into executable memory.

| Attempt | What we did | Result |
|---|---|---|
| C1 · `insmod` a self-built `.ko` | Compile against recovered config/symbols, relocate UND → `SHN_ABS`, patch vermagic | `MODULE_SIG_FORCE=y` + `UH_LKM_BLOCK=y`; returns `Exec format error` (not even EPERM) |
| C2 · Patch `lkm_block()`'s 8 bytes | Old proposition §1.1 | **Void** — loader is DCE'd away |
| C3 · no-patch-text KernelSU | Samsung 5.10/6.x KSU patch uses kprobe/kretprobe fallback instead of patching `sys_call_table` | Kernel has no `CONFIG_KPROBES`/fallback; dumpstate domain gets `-EPERM` on `init_module`; DEFEX + UH guard; `F9360`'s `kernel:s0` starting domain is not comparable |
| C4 · "4th route" — neither `.text` nor `load_module` | Exhaustive search across 72,504 JOPP targets and 80,354 function entries for a gadget that derives `x1`/`x2` from `x0` and then branches | **0 hits** ⇒ only 1-argument calls; anything needing 2–3 arguments is unreachable; and there is still nowhere executable to land |
| C5 · Manual `.ko` load using surviving building blocks | `apply_relocate_add` + `module_alloc` via the 1-arg call primitive | Return value of `module_alloc` cannot be captured (JOPP gives only `x0` in); no clean path to register a module; no executable page for `init()` |

**Verdict:** module loading is closed at several independent layers. An external 4.19 device (xpad2, MT8797) proved a KernelSU late-load port works — but it has **no `UH_LKM_BLOCK`**, so it does not transfer.

### 3.4 Family D — Privilege side-routes / 提权绕行

**Goal:** skip kernel code execution; directly become root in a way that survives SCM/KDP.

| Attempt | Result |
|---|---|
| Direct write of `cred->uid` / `cap_effective` | KDP protects all cred fields; hard reset |
| `task->cred = &init_cred` | `RKP CRED PROTECTION VIOLATION` hard reset |
| `commit_creds(forged cred)` via `task_work` | Callback **did execute**, but uid unchanged and device reset ⇒ EL2 `prepare_ro_creds` replaces our cred with its own |
| `commit_creds(legal cred_jar cred)` via `set_current_groups` | Succeeds, but uid stays 2000 — no uid=0 legal cred obtainable |
| `prepare_kernel_cred` | No observable effect (slab-objects oracle unreliable; `init_cred` use count unchanged) |
| `kworker + forged cred` | `commit_creds` always acts on `current` ⇒ root would land on the kworker, not us |
| Direct write of SELinux `enforcing` | Oops `9600004f` (WnR=1) ⇒ stage-2 read-only; `enforcing_set()` goes through `uh_call` and is rejected by EL2 |
| UMH (`modprobe_path` / `core_pattern` / `uevent_helper`) | All three symbols were writable and restored, but SELinux `neverallow kernel … execute_no_trans` blocks execution; `corehelper_exec` path does not exist in firmware |
| BPF JIT spray | `bpf_jit_compile` is a weak stub; `/proc/sys/net/core/bpf_jit_enable` absent ⇒ interpreter only |

**Verdict:** none reaches uid=0 in the `kernel` domain with module-load capability.

### 3.5 Family E — Attacking the hypervisor itself / 打 EL2 自身

**Goal:** the policy is enforced by EL2; if we could write EL2's own memory or invoke an unmodelled command, all of the above might open.

| Attempt | Result |
|---|---|
| Map/read `hyp.mbn` | Image lives in `removed_region@0x80B00000` (121 MB), **not in EL1-visible DRAM** — cannot read, cannot write; only static analysis of the binary is possible |
| Command table | 138 entries mapped from `0x800201b8`; `write_pgt3` is `str x1,[x0]` (see A5) |
| X43 command | Only does `*(u64*)(cred+0xb8) = pgd`, no registration/validation path |
| Registry pages | Two-level sparse table, writes go through `0x80004930`, whole page must be `0xFF`; pages are `ro=1` in `uh_heap` |
| Strict mode | `RKP_3d2b5ff2 %lx, %lx, %x` log's third field is always `0` ⇒ strict mode ON; the "fast path" is closed |
| Mode-0 `write_pgt3` to relax `.text` | Source-level: mode-0 requires the target `pa` to be a **page-table page** (type 2); leaf pages return immediately |
| `__dma_clear_pte(ptep)` with a fake ptep | hyp rejects non-page-table addresses; a *real* ptep passes but clears the entry |

**Verdict:** no EL1-reachable write primitive in the hypervisor, and its image cannot even be inspected at runtime.

### 3.6 Family F — Cross-device precedent checks / 外部先例对照

| Device | Kernel | Result | Why it does not transfer |
|---|---|---|---|
| Galaxy S22 Ultra (SM-S9080) | 5.10.43 | KernelSU working via official `.ko` + SHN_ABS patching | GKI 5.10; T970 is 4.19 non-GKI with `UH_LKM_BLOCK` |
| Galaxy Z Fold4 (F9360) | 5.10.236 | Root-My-Galaxy payload, no-patch-text KSU | Starts in `kernel:s0` domain, not `dumpstate:s0` |
| Galaxy S20 FE 5G (SM-G781W) | **4.19.113**, locked BL | GhostLock temporary root **worked**; **KernelSU explicitly did not** — "KernelSU: Not working; research and failed experiments only" | Almost identical to T970: `UH_LKM_BLOCK`, `MODULE_SIG_FORCE`, `UH_RKP`, `STRICT_MODULE_RWX`, `DEFEX`; manual-image attempt → panic; page-table diagnostic found `PXNTable` set |
| xpad2 (MT8797), CLK-AN00 (MT6833), MatePad11 / OPPO A36 | 4.19.x | KernelSU or module loading worked | **All non-Samsung**, no `UH_LKM_BLOCK` |
| `not_samsung.sm8250-4.19` (S20 FE custom kernel) | 4.19 | KSU runs | Requires **unlocked BL + flashing a custom kernel** — violates our red lines |

⇒ **The S20 FE result is the strongest evidence**: the problem is a **class-level Samsung 4.19 locked-BL limitation**, not a T970-specific oversight.

---

## 3.7 What the S20 FE study did NOT try — and what we did / S20 FE 没做、我们做过的尝试

The S20 FE study (`jojobear691/SM-G781W-HYJ1-GhostLock-Temporary-Root`, SM-G781W / kernel **4.19.113** / locked BL / green) is the closest public analogue to our device. This section makes the comparison precise, so a reader can see **exactly which questions we already answered that it left open**.

S20 FE 是与本机最接近的公开案例。本节把对比做精确，让读者看清**它留下的问号里，哪些我们已经回答了**。

### 3.7.1 What S20 FE actually did / 它实际做的（只有 4 件）

| # | What it did | Outcome |
|---|---|---|
| 1 | Ordinary `init_module` / `finit_module` of an unsigned `.ko` | Blocked by `UH_LKM_BLOCK` + `MODULE_SIG_FORCE` before signature verification |
| 2 | **Attempt 65** — manually relocated image, bypassing normal module-loader registration, calling KernelSU init directly | Panic / fatal exception; no run-matched PC/ESR; three `__this_module` relocations resolved to null ⇒ **not a valid module** |
| 3 | **Attempt 69** — read-only page-table diagnostic | Proved all **14 payload pages share one PMD with `PXNTable` set**; no descriptor writes, no module init |
| 4 | WIP patch (23 files) based on `yoyicue/xpad2-ksu-lateload` v0.2.1, commit `9af3e0ea` | Explicitly "uncommitted research delta … not a claim of hardware success" |

Its own `COMMUNITY-REQUEST.md` lists **five unsolved questions** (= things it did NOT do):

1. A correct Samsung 4.19 module-registration strategy.
2. An RKP-safe executable-mapping and synchronization contract.
3. Exact crash attribution with run-matched PC/ESR.
4. Reconciling legacy 4.19 KernelSU hooks with KDP/RKP/DEFEX.
5. A safe transition from bootstrap `u:r:shell:s0` root to the KSU domain.

Its bootstrap is `u:r:shell:s0` via **CVE-2026-43499 (GhostLock / rtmutex UAF)**; ours is `u:r:dumpstate:s0` via **CVE-2026-43284 (DirtyFrag)** — different exploit and different domain.

### 3.7.2 The single biggest thing it did not know / 它不知道的最关键一件事

> **S20 FE was still searching for "a correct module-registration strategy" (its help-wanted #1). We had already proven there is no loader to register with.**

Our §1.1 / §3.3-C2 evidence: ELF `.symtab` has **0 hits** for `load_module` / `do_init_module` / `simplify_symbols` / `elf_header_check` / `lkm_block`; `__arm64_sys_init_module` is only **`0x1cc`** bytes and contains **no `bl load_module`** — after the ELF checks it goes straight to `printk("UH: LKM is not allowed…")` → `-ENOEXEC`. The loader's success path was removed at compile time (DCE).

⇒ S20 FE's Attempt 65 was trying to *emulate* a registration the kernel no longer performs. Our DCE finding explains **why** it could never work, and why no amount of "correct registration strategy" on a stock 4.19 Samsung kernel will help.

### 3.7.3 Everything else we did that it did not / 其余我们做过、它没做的尝试

Each row: the attempt, our finding, and which S20 FE help-wanted item it answers.

| # | Our attempt (not in S20 FE) | Our finding | Answers its Q# |
|---|---|---|---|
| 1 | **noop control on `.text` write** (write original bytes back) | Same `kernel_panic` as a real write ⇒ the **write event** is rejected, not the content | #2 (mapping contract) |
| 2 | **XPU per-VMID write-bitmap forensics** (`tz.mbn`) | Master rights are per-VMID; all HLOS masters are VMID3 with write bit 0; switching master is structurally useless | #2 |
| 3 | **门 A — EL2 `write_pgt3` (`str x1,[x0]`) full analysis** | `x1` = `task->pi_lock` lock word (only {0,1}); `x0` must be a real page-table entry; scanned all **138 `bl uh_call` sites** — none derives a 2nd argument from `[x0+N]` | #2 |
| 4 | **UFS UTRL self-injection** — deterministic 4 KiB DMA write to arbitrary PA, content controllable (ICE bit23 off) | A new write primitive S20 FE does not have; got落点+内容双可控, but `.text` still blocked | #2 |
| 5 | **New executable-mapping family** — bit59 `PXNTable` forced by EL2, RWX 2 MiB block count = **0**, fake L1/L2/L3 dies at `init_mm` page-table write | No runtime mapping can be created; answers its "RKP-safe executable mapping" question with a **negative result** | #2 |
| 6 | **Cred escalation family (6 routes)** — `cred->uid` direct write, `task->cred=&init_cred`, `commit_creds(forged/legal)`, `prepare_kernel_cred`, `kworker+forged cred`, SELinux `enforcing` | KDP protects all cred fields; `prepare_ro_creds` replaces our cred; `enforcing` goes through `uh_call` and resets | #4, #5 |
| 7 | **UMH family (3 hooks)** | `modprobe_path`/`core_pattern`/`uevent_helper` all writable and restored, but `neverallow kernel … execute_no_trans` + `corehelper_exec` absent ⇒ no execution | #4, #5 |
| 8 | **no-patch-text KSU full feasibility** | No `CONFIG_KPROBES` fallback; dumpstate domain `-EPERM` on `init_module`; DEFEX; UH block — four layers | #1, #4 |
| 9 | **"4th route" exhaustive scan** — 72,504 JOPP targets + 80,354 function entries | **0** gadgets derive `x1`/`x2` from `x0` ⇒ only 1-arg calls; no byte→EL1-code entry | #1 |
| 10 | **Hypervisor-internals audit** — 138-entry command table, X43 semantics, registry `0xFF` page writes, strict mode measured ON, hyp image not in EL1-visible DRAM | No EL1-reachable write primitive; image cannot even be read at runtime | #2, #3 |
| 11 | **Crash-forensics methodology** — pstore prefix (`bug` vs `fatal_exception` = same `die()` path), noop control, reliable-oracle rules | S20 FE explicitly says "previous reboots lack a trustworthy run-matched PC/ESR"; we built a full attribution method | #3 |
| 12 | **KASLR slide — 3 sources + `init_cred.usage==4` hard check** | tracefs unreliable; `/proc/iomem Kernel code` works; every boot verified by `init_cred.usage==4` | #3 |
| 13 | **task_work trigger correction** — `TIF_NOTIFY_RESUME(0x4)` | Without the flag the callback never runs; several earlier "resets" were misattributed | #5 (domain/control channel) |
| 14 | **SELinux equivalent-permissive** — `policydb.permissive_map`, not `selinux_enforcing` | Domain-equivalent permissive without touching the `uh_call`-protected global | #5 |
| 15 | **Cross-device precedent matrix** | S22U 5.10 / F9360 5.10 / xpad2 MT8797 / CLK-AN00 / MatePad11 / OPPO A36 / `not_samsung.sm8250-4.19` / GhostLock-App support table (no Samsung, no 4.19) — shows the wall is class-level | #1, #4 |
| 16 | **7 honest probability candidates + ≈15% confidence** | Only VMID 9/10/11 and unmodelled hyp commands remain un-ruled-out, both needing static analysis, not live loads | all |

### 3.7.4 Bottom line / 结论

S20 FE's unsolved questions are, for this T970 campaign, **already answered — mostly with negative results backed by closed evidence**:

- "Correct module-registration strategy?" → **no loader exists** (DCE).
- "RKP-safe executable mapping?" → **no runtime mapping is possible** (bit59 / XPU / `init_mm` ro=1).
- "Exact crash attribution?" → **methodology built** (pstore prefix + noop control + oracle rules).
- "Reconcile 4.19 hooks with KDP/RKP/DEFEX?" → **all four layers measured and documented**.
- "Transition shell/dumpstate root to KSU domain?" → **the domain problem is moot** because there is no code to run in it.

Both devices independently converge on the same verdict: **a locked stock Samsung 4.19 kernel cannot be turned into an EL1-code-execution platform under these red lines.** The studies are complementary: S20 FE provides a clean second data point; this archive provides the depth.

---

## 4. How we judged success and failure / 判据方法论

A recurring source of false conclusions was **unreliable oracles**. The rules we adopted:

1. **"Page changed" is not proof of DMA landing** — the page may be freed and reused. Use a helper process that holds the page and reads it back itself.
2. **"OCS=0" must be read from `dword_2`'s low 4 bits**, not `bit[23:16]`; a mask bug once faked success.
3. **`kernel_panic,bug` vs `kernel_panic,fatal_exception` are pstore prefix classifications** of the same `die()` path — not two different protection mechanisms.
4. **`noop` write (original bytes back) is the decisive control** — if it still panics, the write *event* is blocked, not the content.
5. **Before writing any symbol address into a kernel structure**, assert it is non-zero and in the kernel mapping; a `None` written as `0` once caused a NULL call and a reset.
6. **`/sys/kernel/slab/*/objects` gives total objects, not active** — it cannot prove a single allocation.
7. After every reset, read `console-ramoops-0` (plaintext via `adb exec-out cat`) within 30 seconds.

---

## 5. Timeline of the campaign / 攻关时间线

| Date | Event |
|---|---|
| 2026-11-29 | Temporary root (`uid=0` dumpstate) achieved via DirtyFrag; reproduced 3× |
| 2026-12-01 | Fake-page-table route designed; later found to die at the `init_mm` page-table write |
| 2026-12-06 | Module-loading source audit: `lkm_block` ⇒ `-ENOEXEC` (initially misread as "loader exists"); later the same day **DCE discovered**, old proposition void |
| 2026-12-06 | `.text` write re-tested with the noop control ⇒ path-level rejection; Family A/B/C closed |
| 2026-12-07 | UFS UTRL self-injection: 4 KiB DMA to arbitrary PA with controllable content — L3 achieved, but `.text` still blocked |
| 2026-12-07 | task_work trigger mechanism corrected (`TIF_NOTIFY_RESUME`), cred side-routes closed; "4th route" and no-patch-text ruled out |
| 2026-12-08 | External S20 FE (4.19.113, locked BL) study confirms: temporary root works, KernelSU does not — class-level Samsung 4.19 limitation |

---

## 6. Current verdict and what remains / 当前裁决与未闭合项

**Verdict:** on this device, under the owner's red lines, **there is no known path to EL1 code execution**. The wall is not a single missing trick but a convergence of independent hardware/firmware policy layers, each with closed evidence. The highest level reachable is a user-space `uid=0` executor.

**Seven candidate ideas were assessed honestly (C-class, not verified):**

| # | Candidate | Assessment |
|---|---|---|
| 1 | Rewrite RKP's `ro_bitmap` | ~15% — requires writing a `ro=1` page (back to the same wall) |
| 2 | **XPU VMID 9/10/11** (video/display/CVP masters) | **only true unknown** — needs `writeVmMask` extraction / static audit of `tz.mbn` |
| 3 | GPU `CP_MEM_TO_MEM` | essentially no — Adreno 650 4-level tables + its own IOMMU |
| 4 | 2-/3-argument call primitive | tool upgrade, not a breakthrough — 0 JOPP hits |
| 5 | `free_ro_pages` | low |
| 6 | Unmodelled hypervisor commands | 10–20% — needs static audit of an image that cannot be read at runtime |
| 7 | crypto / notifier callbacks | circular — needs an executable page first |

**Overall short-term confidence ≈ 15%.** Only #2 and #6 were not ruled out offline, and both require static analysis rather than live experimentation.

**Unclosed questions:** exact XPU `writeVmMask` values; whether VMID 9/10/11 masters exist on this SoC; `prepare_kernel_cred` failure point (low value).

---

## 7. Note for readers / 给后来者

If you are reading this because you want to continue the work:

- **Do not re-derive the old proposition.** The module loader is DCE'd away; there is nothing to unlock.
- **Do not treat a user-space root as the goal.** It is a channel, not a deliverable.
- **Compare the compile-time flags first.** A 4.19 success on a non-Samsung device proves nothing if your kernel has `CONFIG_UH_LKM_BLOCK=y`.
- **The negative results here are the contribution.** They are documented with enough evidence (addresses, offsets, boot reasons, control experiments) that you can check them rather than repeat them.
