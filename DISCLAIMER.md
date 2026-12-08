# Disclaimer / 免责声明

> Read this before using anything in this repository. / 使用本仓库任何内容前请先读完本文件。

---

## English

**Authorized research only.** This repository documents security research conducted on the author's **own** device (Samsung Galaxy Tab S7+ / SM-T970, kernel 4.19.81, Android 10). It is published for **educational, defensive, and research purposes only**.

**What this repository is:** a research archive documenting what was tried, what worked (user-space `uid=0` executor via a public CVE), and — more importantly — **what does not work and why** (kernel code execution, KernelSU / susfs on a locked stock Samsung 4.19 kernel). The main value to the community is the **negative-result evidence chain**: dozens of dead ends with reproducible reasoning, so others do not repeat them.

**What this repository is NOT:** a turnkey rooting tool, a weaponized exploit, or a general-purpose privilege-escalation framework. This repository is **documentation only** — it contains **no executable code of any kind**: no scripts, no ready-to-run privilege-escalation payloads, no evidence screenshots or logs. All findings are described in prose in `docs/`.

By using any part of this repository you agree that:

1. You will only use this material on devices you own or on systems for which you have **explicit written authorization** from the owner.
2. You will not deploy any technique here against production, corporate, or third-party systems.
3. You understand that unauthorized access may violate applicable laws — including but not limited to the **Computer Fraud and Abuse Act (US)**, the **Computer Misuse Act (UK)**, and in the **People's Republic of China**: 《网络安全法》《数据安全法》《刑法》第 285/286 条、《计算机信息系统安全保护条例》、《网络产品安全漏洞管理规定》 — as well as other national and international cybercrime laws.
4. You are solely responsible for your own actions and for any damage, data loss, or legal consequences arising from them. The authors accept **no liability** for misuse.
5. All material is provided **"AS IS"**, without warranty of any kind, express or implied.

**Responsible disclosure:** The vulnerabilities referenced here (CVE-2026-43284, CVE-2026-43499) are already public with vendor fixes available. If you discover a new issue, report it privately to the vendor first and allow a reasonable remediation window before public disclosure.

**Third-party material:** This archive references public research projects and articles but contains **no third-party source code**. Published ideas, facts, and conclusions were referenced with attribution and never copied. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the itemized list, license notes, and the policy for repositories without a LICENSE.

---

## 中文

**仅限授权研究。** 本仓库记录的是作者在**自己拥有**的设备（三星 Galaxy Tab S7+ / SM-T970，内核 4.19.81，Android 10）上所做的安全研究。发布目的**仅限教育、防御性研究与技术交流**。

**本仓库是什么**：一份研究档案，记录尝试过什么、什么有效（借助公开 CVE 拿到用户态 `uid=0` 执行器），以及**更重要的是什么无效、为什么无效**（在锁 BL 的原厂三星 4.19 内核上实现内核代码执行、KernelSU / susfs）。对社区的主要价值是**负结果证据链**——大量死路及其可复核的推理，避免他人重复踩坑。

**本仓库不是**：一键 root 工具、武器化漏洞利用、通用提权框架。本仓库**只有文档**——**不含任何可执行代码**：无脚本、无可直接运行的提权载荷、无证据截图或日志。所有发现均以文字形式记录在 `docs/`。

使用本仓库任何内容，即表示你同意：

1. 仅在**你自己拥有**的设备，或已获得设备所有者**明确书面授权**的系统上使用。
2. 不将此处任何技术用于生产环境、企业系统或第三方系统。
3. 你理解未经授权的访问可能违反适用法律——包括但不限于美国《计算机欺诈与滥用法》(CFAA)、英国《计算机滥用法》，以及**中华人民共和国**的《网络安全法》《数据安全法》《刑法》第 285/286 条、《计算机信息系统安全保护条例》《网络产品安全漏洞管理规定》等国内与国际网络犯罪法律。
4. 你对自己的行为以及由此造成的任何损害、数据丢失或法律后果**负全部责任**；作者对滥用行为**不承担任何责任**。
5. 所有内容均按**"原样"(AS IS)** 提供，不作任何明示或暗示的保证。

**负责任披露**：本文引用的漏洞（CVE-2026-43284、CVE-2026-43499）均已公开且厂商已有修复。若你发现新的问题，请先私下向厂商报告并给予合理的修复窗口，再进行公开披露。

**第三方材料**：本包引用了公开的研究项目与文章，但**不含任何第三方源码**。引用的公开思想、事实与结论均注明出处，从未复制。逐项清单、许可说明，以及对无 LICENSE 仓库的处置原则见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
