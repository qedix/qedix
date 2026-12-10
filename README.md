# Qedix by Qohere

**Production-safety security checks for TypeScript & JavaScript pull requests.**

Automated GitHub pull-request security built for TypeScript backends. Catches multi-tenant IDOR, RBAC, authentication, SSRF, crypto, and injection flaws traditional scanners miss — without PR alert spam.

[![Install Qedix Free on GitHub](https://img.shields.io/badge/Install%20Qedix%20on%20GitHub-Free%20Beta-0f3d32?style=for-the-badge&logo=github)](https://github.com/apps/qedix)
[![Explore Qedix](https://img.shields.io/badge/Explore%20Qedix-qedix.qohere.ai-1a73e8?style=for-the-badge)](https://qedix.qohere.ai)

> **2-minute install** · **Selected repos only** · **Zero custom rules** · **Never trains on your code**

---

### Benchmark Performance

Measured across **490 unseen open-source pull requests** (OWASP A01 Access Control, A02 Crypto, A03 Injection) — zero custom rules:

| Metric | Score | What It Means |
| :--- | :---: | :--- |
| **Access Control & Auth Recall** | **70.5%** | Across 32 OWASP A01, IDOR, RBAC & auth classes |
| **Injection Recall** | **80.8%** | SQLi, NoSQL, command injection, XSS, SSTI & prototype pollution |
| **Diff Precision** | **96.4%** | Every finding verified against the PR head commit |
| **Pure False Positives** | **1.2%** | Clean PRs pass quietly without developer alert fatigue |

---

### Works Across Modern JS/TS Backends

`Next.js` · `NestJS` · `Express` · `Fastify` · `Hono` · `Koa` · `tRPC` · `GraphQL` · `Prisma` · `Drizzle` · `TypeORM` · `Mongoose` · `Sequelize` · any TypeScript / JavaScript stack

---

### Responsible Open-Source Security Research

We continuously run Qedix on open-source TypeScript projects and disclose verified Critical/High findings **privately** to maintainers before any public advisory (100% static source-code analysis — zero live probing of production services).

- **Hardened with Qedix:** [SveltyCMS](https://github.com/SveltyCMS/SveltyCMS) *(and additional open-source TypeScript maintainers listed once their advisories/releases are publicly published)*
- **Questions, re-verification, or coordinated disclosure:** `info@qohere.in`
- **Website:** [https://qedix.qohere.ai](https://qedix.qohere.ai) · [https://qohere.ai](https://qohere.ai)