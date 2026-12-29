# Dohyeon Kim (`AIOADAA`)

B.S. in **Information Security (`정보보안전공`)**, IT Convergence College, **Chosun University** (Gwangju, Korea) — focused on **AI Agent & MCP Supply-Chain / Runtime Security**.

- **Academic Email:** `dohyeon2233@chosun.ac.kr` (`GitHub Student PRO` verified)

- **Portfolio:** [aioadaa.github.io](https://aioadaa.github.io/)
- **Google AI Professional Certificate (8/8):** [Verify `T7JMMKEERCW2`](https://coursera.org/verify/professional-cert/T7JMMKEERCW2)
- **Credly Digital Badge:** [Google AI for App Deployment](https://www.credly.com/badges/695f2bca-ff32-451b-8bb3-ac1b939360c2/public_url)
- **Award:** Gwangju InfoSec Center Director's Award (`광주정보보호지원센터장상`, 2026)

## Open-Source Security Tools & Research (MIT)

| Repository | Purpose | Key Measured Result |
| :--- | :--- | :--- |
| **[claude-code-mcp-shield](https://github.com/AIOADAA/claude-code-mcp-shield)** | Zero-dependency `PreToolUse`/`PostToolUse` security hook, Composite Action & MCP auditor (`v1.2.0`) | `action.yml`, `rules`/`explain` (31 IDs), SARIF 2.1.0, `107/107` tests · [Simulator](https://aioadaa.github.io/claude-shield/) |
| **[skill-audit-guard](https://github.com/AIOADAA/skill-audit-guard)** | Zero-dependency static supply-chain auditor for `SKILL.md` / MCP bundles | Clean-room AST `{C,S,U}` taint, SARIF 2.1.0, `405+15` tests |
| **[mcp-runtime-guard](https://github.com/AIOADAA/mcp-runtime-guard)** | Runtime security proxy for MCP stdio JSON-RPC & HTTP/1.1/SSE | `287` passed + `112` subtests; `55/55` deny, `0/30` false blocks (85-case bench) |
| **[agent-security-study-2027](https://github.com/AIOADAA/agent-security-study-2027)** | Static-only empirical snapshot with pinned SHAs | 8 flagship repos (`884,082` stars · `1,340` units · `4,308` files), v4.3→v4.4 ablation |
| **[mcp-guard-action](https://github.com/AIOADAA/mcp-guard-action)** | GitHub Action for MCP & AI skill drift monitoring (`v1.1.0`) | `.mcp.json`/`.vscode/mcp.json`, cloud IMDS, SHA-256 lockfile, `142/142` tests, SARIF 2.1.0 |
| **[agent-audit-kit](https://github.com/AIOADAA/agent-audit-kit)** | Unified CLI combining static scanning & runtime checks (`v2.3.0`) | OWASP ASI01–ASI10, `210` tests, Win+Ubuntu (3.11–3.13) + wheel smoke · [Case Study](https://aioadaa.github.io/writeups/mcp-static-vs-runtime-2027/) |
| **[mcp-redteam-bench](https://github.com/AIOADAA/mcp-redteam-bench)** | Reproducible red-team benchmark suite for MCP defenses | Holdout evaluation pairs & scoring scripts |
| **[mcp-vuln-lab](https://github.com/AIOADAA/mcp-vuln-lab)** | Interactive vulnerable-vs-patched MCP security lab (`v1.2`, 6 modules) | 4 real CVEs + rug-pull + defensive URL guard (Lab 06), `15/15` tests, Ubuntu CI (`--strict-symlink`) |
| **[mcp-soc-detection-rules](https://github.com/AIOADAA/mcp-soc-detection-rules)** | SOC Detection Engineering (YARA & Sigma) for AI/MCP threats & CVEs (`v1.5`) | 11 rules (5 YARA + 6 Sigma) · 4 real MCP CVEs + egress bypass · `pySigma`/`yara-python` CI |
| **[fastapi-devsecops-gate-demo](https://github.com/AIOADAA/fastapi-devsecops-gate-demo)** | DevSecOps CI/CD Security Gate (FastAPI + Docker + AST SAST + SBOM, `v1.2`) | Non-root Docker (UID `100`), `OpenAPI==SBOM 1.2.0`, `18/18` tests, `FAIL -> PATCH -> PASS` CI |
| **[genrank-audit-lens](https://github.com/AIOADAA/genrank-audit-lens)** | Korean AI model divergence & citation HHI audit web app | GenRank API v2 thermal-receipt audit dashboard (`v6.0`) |

## Quickstart

```bash
git clone https://github.com/AIOADAA/skill-audit-guard.git
python skill-audit-guard/skill_audit_guard.py ./path/to/skill-bundle
```

Zero external runtime dependencies. Runs offline without executing target code.