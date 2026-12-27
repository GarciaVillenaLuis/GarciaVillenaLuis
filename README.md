# Luis García Villena

**Security Transformation Analyst @ Accenture** · Málaga, Spain ·
[LinkedIn](https://www.linkedin.com/in/luis-garcia-villena/)

Cybersecurity GRC and transformation by day — ISO 27001, NIST CSF 2.0, DORA,
IAM governance, third-party risk and cloud security. Defensive open-source
security research in my own time, using agentic AI workflows with human
verification: every finding below is public and checkable.

## Published security research

Coordinated disclosure in [Archmonger/django-dbbackup](https://github.com/Archmonger/django-dbbackup),
fixed in releases after 5.4.5:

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

- OWASP Cheat Sheet Series — 10 merged PRs keeping cheat sheets current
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
  [#3371](https://github.com/OWASP/CheatSheetSeries/pull/3371).
- [OWASP AI Security and Privacy Guide #353](https://github.com/OWASP/www-project-ai-security-and-privacy-guide/pull/353)
  — link-checker user-agent handling.

Under review:

- [prowler-cloud/prowler#13894](https://github.com/prowler-cloud/prowler/pull/13894) — ENS (RD 311/2022, CCN-STIC-885B/C/D) checks and compliance mappings for Microsoft 365.
- [prowler-cloud/prowler#13913](https://github.com/prowler-cloud/prowler/pull/13913) — Bedrock guardrail content/prompt-attack filters check (CIS AWS 7.2.4).
- [cloud-custodian/cloud-custodian#11467](https://github.com/cloud-custodian/cloud-custodian/pull/11467), [#11468](https://github.com/cloud-custodian/cloud-custodian/pull/11468) — ECS set-state across clusters; test environment loading.
- [OWASP/MCP-Security-Testing-Guide#74](https://github.com/OWASP/MCP-Security-Testing-Guide/pull/74) — MCP ATLAS taxonomy mappings refresh.
- OWASP Cheat Sheet Series [#3360](https://github.com/OWASP/CheatSheetSeries/pull/3360) (CSRF: RFC 6265bis) and [#3372](https://github.com/OWASP/CheatSheetSeries/pull/3372) (GraphQL: API Security Top 10:2023).
- [GenAI-Security-Project/crosswalk#477](https://github.com/GenAI-Security-Project/crosswalk/pull/477) — DSGAI entry titles aligned to the official 2026 v1.0.

Open issues: OWASP Cheat Sheet Series
[#3299](https://github.com/OWASP/CheatSheetSeries/issues/3299) (new cheat-sheet
proposal), AISVS [#1296](https://github.com/OWASP/AISVS/issues/1296), ASVS
[#3490](https://github.com/OWASP/ASVS/issues/3490).

## Selected projects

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
[Sentinel KQL detections](https://github.com/GarciaVillenaLuis/azure-sentinel-kql-detection-rules)

## How I work

Evidence over adjectives. Findings are verified defensively before disclosure,
contributions link to the public record, and my own tools declare what they do
not do. Background: Master's in Cybersecurity Management, Ethical Hacking and
Offensive Security (EIP); CCSP and CCGP (ISMS Forum); threat hunting, SIEM
operations, pentesting and CTI automation.
