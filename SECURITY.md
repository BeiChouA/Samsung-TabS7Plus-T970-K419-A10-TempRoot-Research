# Security Policy / 安全政策

## Reporting a vulnerability / 报告漏洞

If you believe you have found a **new** security issue related to this research (not the already-public CVE-2026-43284 / CVE-2026-43499), please **do not open a public issue**. Contact the repository owner privately through GitHub so we can coordinate responsible disclosure with the vendor.

如果你发现了与本仓库相关的**新**安全问题（不是已公开的 CVE-2026-43284 / CVE-2026-43499），请**不要公开 issue**。通过 GitHub 私下联系仓库所有者，以便与厂商协调负责任披露。

Please include:
- Affected device model / kernel version / build
- Reproduction steps in an isolated lab
- Impact assessment
- Whether the vendor has been notified

## Supported scope / 支持范围

This is a **research archive**, not maintained software. No security fixes or feature updates are guaranteed. The vulnerabilities discussed here are public and already patched upstream; this repository does not distribute working exploit chains.

本仓库是**研究档案**，不是维护中的软件，不保证安全修复或功能更新。所讨论的漏洞均已公开且上游已修复；本仓库不分发可用的利用链。

## Disclosure history / 披露情况

| CVE | Status |
|---|---|
| CVE-2026-43284 (DirtyFrag) | Public, vendor fix available |
| CVE-2026-43499 (GhostLock/rtmutex UAF) | Public, upstream kernel fix available (`rtmutex: use waiter::task in remove_waiter()`) |
