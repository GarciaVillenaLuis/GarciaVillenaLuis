# Luis García Villena

**Security Transformation Analyst @Accenture** · Málaga, Spain ·
[LinkedIn](https://www.linkedin.com/in/luis-garcia-villena/)

Cybersecurity GRC and transformation by day — ISO 27001, NIST CSF 2.0, DORA,
IAM governance, third-party risk and cloud security. Defensive open-source
security research in my own time, using agentic AI workflows with human
verification: every finding below is public and checkable.

**6 published GHSA advisories (2 High) · 14 merged OWASP PRs ·
contributions under review in Prowler, Cloud Custodian and OWASP.**

## Published security research

Coordinated disclosure in [jaylfc/taOS](https://github.com/jaylfc/taOS)
(Dec 2026), fixed in 1.0.0-beta.64, credited as reporter:

- [GHSA-5v49-gw4w-wc4m](https://github.com/jaylfc/taOS/security/advisories/GHSA-5v49-gw4w-wc4m)
  — Missing admin authorization on userspace app lifecycle routes and
  pre-trust-check `first-party` bundle overwrite/deletion. CWE-862, CWE-73,
  CWE-269, CVSS 8.8 (High).
- [GHSA-jg2p-qgr7-8ccm](https://github.com/jaylfc/taOS/security/advisories/GHSA-jg2p-qgr7-8ccm)
  — Same-origin stored XSS via `.taostheme` assets (`script-src 'self'`
  bypass) and missing admin authorization on theme routes. CWE-79, CWE-862,
  CWE-434, CVSS 8.0 (High).

Coordinated disclosure in
[zereight/gitlab-mcp](https://github.com/zereight/gitlab-mcp) (Dec 2026):

- [GHSA-868c-626m-7m44](https://github.com/zereight/gitlab-mcp/security/advisories/GHSA-868c-626m-7m44)
  — SSE DNS rebinding (Host/Origin) guard bypassed when
  `MCP_TRUST_PROXY=true` via self-trusted `Forwarded` / `X-Forwarded-Host`
  headers. CWE-348, CWE-290, CVSS 6.8 (Medium).
- [GHSA-444j-hx6f-vvpw](https://github.com/zereight/gitlab-mcp/security/advisories/GHSA-444j-hx6f-vvpw)
  — `orbit_query` bypasses `GITLAB_ALLOWED_PROJECT_IDS` / session project
  scope when `ENABLE_STRICT_PROJECT_SCOPE` is not enabled. CWE-863,
  CVSS 4.3 (Medium).

Coordinated disclosure in [Archmonger/django-dbbackup](https://github.com/Archmonger/django-dbbackup)
(Dec 2026), fixed in releases after 5.4.5:

- [GHSA-j7cp-v8ch-9f9w](https://github.com/Archmonger/django-dbbackup/security/advisories/GHSA-j7cp-v8ch-9f9w)
  — Arbitrary module import and secret forwarding via untrusted `.metadata`
  connector in `dbrestore`. CWE-470, CVSS 6.4 (Moderate).
- [GHSA-9v6f-cgxm-656v](https://github.com/Archmonger/django-dbbackup/security/advisories/GHSA-9v6f-cgxm-656v)
  — SQL injection via naive line matching in the PostgreSQL identity-column
  restore prelude. CWE-89, CVSS 6.4 (Moderate).

<!-- Future published GHSA/CVE entries go in the list above, newest first.
Only add entries after the advisory is public. -->

## Open-source contributions

Merged:

- OWASP Cheat Sheet Series — 12 merged PRs keeping cheat sheets current
  with the standards they cite (NIST SP 800-63B-4, OWASP Top 10:2025,
  OWASP API Security Top 10:2023, current RFCs):
  [#3349](https://github.com/OWASP/CheatSheetSeries/pull/3349),
  [#3351](https://github.com/OWASP/CheatSheetSeries/pull/3351),
  [#3357](https://github.com/OWASP/CheatSheetSeries/pull/3357),
  [#3358](https://github.com/OWASP/CheatSheetSeries/pull/3358),
  [#3359](https://github.com/OWASP/CheatSheetSeries/pull/3359),
  [#3367](https://github.com/OWASP/CheatSheetSeries/pull/3367),
  [#3368](https://github.com/OWASP/CheatSheetSeries/pull/3368),
  [#3369](https://github.com/OWASP/CheatSheetSeries/pull/3369),
  [#3370](https://github.com/OWASP/CheatSheetSeries/pull/3370),
  [#3371](https://github.com/OWASP/CheatSheetSeries/pull/3371),
  [#3360](https://github.com/OWASP/CheatSheetSeries/pull/3360),
  [#3372](https://github.com/OWASP/CheatSheetSeries/pull/3372).
- [OWASP AI Security and Privacy Guide #353](https://github.com/OWASP/www-project-ai-security-and-privacy-guide/pull/353)
  — link-checker user-agent handling.
- [OWASP AISVS #1303](https://github.com/OWASP/AISVS/pull/1303) — NIST SP
  800-63-4 and unversioned OAuth 2.1 references in the 1.02-dev guide,
  closing issue #1296 (merged 30 Dec 2026).

Under review:

- [prowler-cloud/prowler#13894](https://github.com/prowler-cloud/prowler/pull/13894) — ENS (RD 311/2022, CCN-STIC-885B/C/D) checks and compliance mappings for Microsoft 365 (opened 20 Dec 2026).
- [prowler-cloud/prowler#13913](https://github.com/prowler-cloud/prowler/pull/13913) — Bedrock guardrail content/prompt-attack filters check (CIS AWS 7.2.4) (opened 22 Dec 2026).
- [cloud-custodian/cloud-custodian#11467](https://github.com/cloud-custodian/cloud-custodian/pull/11467), [#11468](https://github.com/cloud-custodian/cloud-custodian/pull/11468) — ECS set-state across clusters; test environment loading (opened 25 Dec 2026).
- [OWASP/MCP-Security-Testing-Guide#74](https://github.com/OWASP/MCP-Security-Testing-Guide/pull/74) — MCP ATLAS taxonomy mappings refresh (opened 20 Dec 2026).
- [GenAI-Security-Project/crosswalk#477](https://github.com/GenAI-Security-Project/crosswalk/pull/477) — DSGAI entry titles aligned to the official 2026 v1.0 (opened 25 Dec 2026).

## Selected projects

- **[grc-control-mapping](https://github.com/GarciaVillenaLuis/grc-control-mapping)** —
  ISO 27001:2022 / NIST CSF 2.0 / DORA control mapping as versioned CSV/JSON
  with a coverage script.
- **[threat-intel-watcher](https://github.com/GarciaVillenaLuis/threat-intel-watcher)** —
  vulnerability prioritisation with real data: CISA KEV catalogue plus FIRST
  EPSS scores, as a dated, actionable report.
- **[terraform-azure-landing-zone-guardrails](https://github.com/GarciaVillenaLuis/terraform-azure-landing-zone-guardrails)** —
  Azure landing-zone guardrails as code (management groups, Azure Policy,
  logging).

More small tools, each stating its limitations on the first screen:
[Kubernetes manifest auditor](https://github.com/GarciaVillenaLuis/kubernetes-devsecops-admission-sentinel) ·
[IAM policy linter](https://github.com/GarciaVillenaLuis/aws-iam-least-privilege-auditor) ·
[Zero Trust maturity matrix](https://github.com/GarciaVillenaLuis/zero-trust-posture-matrix) ·
[CIS evaluator](https://github.com/GarciaVillenaLuis/cloud-sec-benchmarks) ·
[Sentinel KQL detections](https://github.com/GarciaVillenaLuis/azure-sentinel-kql-detection-rules) ·
[HTTP security header checker](https://github.com/GarciaVillenaLuis/Web-Security-Header-Checker-v2.1)

## How I work

Evidence over adjectives. Findings are verified defensively before disclosure,
contributions link to the public record, and my own tools declare what they do
not do. Background: Master's in Cybersecurity Management, Ethical Hacking and
Offensive Security (EIP); CCSP and CCGP (ISMS Forum); threat hunting, SIEM
operations, pentesting and CTI automation.
