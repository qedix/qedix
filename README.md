# Qedix by Qohere

**Production-safety security checks for multi-language pull requests.**

Automated GitHub PR security for human and AI-authored code across multiple languages — commit-verified evidence and 1-click GitHub fix suggestions before merge.

[![Secured by Qedix](https://qedix.qohere.ai/badge.svg)](https://qedix.qohere.ai/benchmarks)
[![Install Qedix Free](https://img.shields.io/badge/Install%20GitHub%20App-10%20Free%20Audits-0d6e66?style=for-the-badge&logo=github)](https://qedix.qohere.ai/github/install)
[![Verified Advisories](https://img.shields.io/badge/Verified%20Advisories-65%2B%20Repos-111318?style=for-the-badge)](https://qedix.qohere.ai/advisories)
[![Security & Privacy](https://img.shields.io/badge/Security%20%26%20Privacy-Isolated%20Sandboxes-0d6e66?style=for-the-badge)](https://qedix.qohere.ai/security)

> **2-minute install** · **Read-only code access** · **Isolated sandboxes** · **Zero code stored** · **Never trains on your code**

---

### Benchmark Performance

Measured across **1,477 real-world GitHub pull requests** spanning 56 security classes — zero custom rules ([full benchmarks & Access Control proof →](https://qedix.qohere.ai/benchmarks) · [public benchmark repo →](https://github.com/qedix/access-control-pr-benchmarks)):

| Metric | Score | What It Means |
| :--- | :---: | :--- |
| **Production Precision** | **99.7%** | Every finding verified against exact code at the PR head commit |
| **Clean-PR False Positives** | **0.77%** | Clean pull requests stay quiet with zero developer alert fatigue |
| **Real-World CVE Recall** | **72.5%** | Catches cross-file IDOR, RBAC, auth, injection, SSRF & crypto flaws |
| **Verified 1-Click Fixes** | **98.3%** | Syntax-checked patches ready to commit directly on GitHub |

---

### Verified Open-Source Security Disclosures (`63+` Publicly Credited Repos · `58` Published GHSAs & CVEs)

Selected publicly disclosed and maintainer-credited vulnerabilities discovered with Qedix — [browse the full 65+ archive →](https://qedix.qohere.ai/advisories)

| Project | Stars | Language | Public Proof |
| :--- | :---: | :---: | :--- |
| **`mermaid-js/mermaid`** | 91.6k★ | TypeScript | [PR #9353](https://github.com/mermaid-js/mermaid/pull/9353) — Secure-key policy bypass |
| **`mifi/lossless-cut`** | 47.4k★ | TypeScript | [PR #3298](https://github.com/mifi/lossless-cut/pull/3298) — Template injection & sandbox hardening |
| **`responsively-org/responsively-app`** | 25.6k★ | TypeScript | [Release v2.0.1](https://github.com/responsively-org/responsively-app/releases/tag/v2.0.1) — TLS bypass & iframe hardening |
| **`FreshRSS/FreshRSS`** | 16.8k★ | PHP | [PR #9878](https://github.com/FreshRSS/FreshRSS/pull/9878) — Fail-open URI sanitization bypass |
| **`abpframework/abp`** | 14.5k★ | C# / .NET | [GHSA-9q4v-wm7w-9vhj](https://qedix.qohere.ai/advisories/ghsa-9q4v-wm7w-9vhj) — SignalR stale dynamic claims authz bypass |
| **`electerm/electerm`** | 15.9k★ | JavaScript | [GHSA-27q5-52mr-9j8c](https://qedix.qohere.ai/advisories/ghsa-27q5-52mr-9j8c) — Origin bypass, RCE & SFTP traversal |
| **`JustArchiNET/ArchiSteamFarm`** | 13.9k★ | C# / .NET | [Release 7.0.1.6](https://github.com/JustArchiNET/ArchiSteamFarm/releases/tag/7.0.1.6) — IPC origin bypass & path traversal |
| **`browserslist/browserslist`** | 13.6k★ | JavaScript | [PR #978](https://github.com/browserslist/browserslist/pull/978) — Quadratic memory DoS fix |
| **`spring-projects/spring-ai`** | 9.7k★ | Java | [CVE-2026-123888](https://qedix.qohere.ai/advisories/cve-2026-123888) — Official Spring CVE (metadata filter bypass) |
| **`langchain4j/langchain4j`** | 13.6k★ | Java | [GHSA-g9px-85h7-m7f6](https://qedix.qohere.ai/advisories/ghsa-g9px-85h7-m7f6) — 4 published advisories (SQLi, MCP redirect, JSONPath) |
| **`ash-project/ash`** | 2.6k★ | Elixir | [CVE-2026-155842](https://qedix.qohere.ai/advisories/cve-2026-155842) · [CVE-2026-140865](https://qedix.qohere.ai/advisories/cve-2026-140865) · [CVE-2026-154312](https://qedix.qohere.ai/advisories/cve-2026-154312) — 3 official MITRE CVEs |
| **`OpenOSINT/OpenOSINT`** | 2.1k★ | Python | [GHSA-6rqg-r9wj-92j9](https://qedix.qohere.ai/advisories/ghsa-6rqg-r9wj-92j9) — SSRF / arbitrary file access |
| **`invoicerr-app/invoicerr`** | 739★ | TypeScript | [GHSA-p59p-vm8p-c367](https://qedix.qohere.ai/advisories/ghsa-p59p-vm8p-c367) — Portuguese AT tax channel SSRF |
| **`atinux/nuxt-auth-utils`** | 1.6k★ | TypeScript | [Release v0.6.4](https://github.com/atinux/nuxt-auth-utils/releases/tag/v0.6.4) — 2 Critical + 1 High OAuth/WebAuthn bypasses |

---

### Security Guides & Documentation

- [Production-Readiness Security Checks for Pull Requests](https://qedix.qohere.ai/guides/production-readiness-security-checks-pull-requests) — How automated PR checks stop high-severity issues before merge
- [Production Security Issues Caught in Pull Requests](https://qedix.qohere.ai/guides/production-security-issues-pull-requests) — Real-world auth, RBAC, injection, and SSRF patterns caught pre-merge
- [Broken Access Control & RBAC Field Study (60+ Open-Source Audits)](https://qedix.qohere.ai/guides/broken-access-control-multi-tenant-rbac-open-source-study) — Real multi-tenant, RBAC & field-policy bypasses caught pre-merge
- [Authentication, OAuth & MCP Proxy Security for PRs](https://qedix.qohere.ai/guides/authentication-oauth-mcp-proxy-bypasses-pull-requests) — Proxy normalization, loopback auth & MCP credential leaks
- [Qedix vs. Pattern SAST & AI PR Reviewers (1,477 PR Benchmark)](https://qedix.qohere.ai/guides/qedix-vs-traditional-sast-and-ai-reviewers) — 99.7% precision, 0.77% clean-PR false positives
- [Low False Positive PR Security Scanner (0.77% FP Rate)](https://qedix.qohere.ai/guides/low-false-positive-pr-security-scanner) — Stop PR alert fatigue across 1,477 real GitHub PRs with 99.7% precision
- [AI-Generated Code & Coding-Agent PR Security Checks](https://qedix.qohere.ai/guides/ai-generated-code-pr-security-checks) — Scan coding-agent & GitHub App PRs while skipping noisy bump bots
- [Private PR Security Scanning for Public GitHub Repos](https://qedix.qohere.ai/guides/private-security-scanning-public-github-repos) — Dashboard-only Private mode keeps zero-days 100% silent on GitHub
- [Next.js App Router, Server Actions & Prisma PR Security](https://qedix.qohere.ai/guides/nextjs-server-actions-prisma-pr-security) — Catch unprotected `"use server"` actions, Prisma IDOR & proxy bypasses
- [C# / .NET, ASP.NET Core & SignalR PR Security Checks](https://qedix.qohere.ai/guides/csharp-dotnet-aspnet-signalr-pr-security) — SignalR dynamic claims, EF Core SQLi & path traversal (backed by ABP 14.5k★)
- [PHP, Rust & Elixir Pull Request Security Checks](https://qedix.qohere.ai/guides/php-rust-elixir-pull-request-security) — Backed by FreshRSS, Rector, Ash (3 CVEs), rustrak & gosub-sonar
- [GitHub App Permissions & Trust Model](https://qedix.qohere.ai/docs/permissions) — Exact read-only scopes, isolated sandboxes, and zero code retention
- [Qedix Documentation](https://qedix.qohere.ai/docs) — 2-minute GitHub App setup and workflow reference

---

### Supported Languages & Ecosystems

`TypeScript` · `JavaScript` · `Python` · `Go` · `Java` · `Kotlin` · `C# / .NET` · `Rust` · `PHP` · `Ruby` · `Swift` · `IaC / Shell`

---

### Responsible Open-Source Security Research

We continuously run Qedix on open-source multi-language repositories and disclose verified security findings **privately** to maintainers before any public advisory (100% static source-code analysis in isolated sandboxes — zero live probing of production services, strict embargo compliance).

- **Coordinated disclosure & engineering support:** `info@qohere.in`
- **Links:** [qedix.qohere.ai](https://qedix.qohere.ai) · [Verified Advisories](https://qedix.qohere.ai/advisories) · [Security & Privacy](https://qedix.qohere.ai/security) · [Documentation](https://qedix.qohere.ai/docs) · [Qohere](https://qohere.ai)
