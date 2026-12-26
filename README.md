# Luis García Villena

**Security Transformation Analyst @ Accenture** · Málaga, Spain ·
[LinkedIn](https://www.linkedin.com/in/luis-garcia-villena/)

I work in cybersecurity GRC and transformation: **ISO 27001, NIST CSF 2.0, DORA,
IAM governance, third-party risk and cloud security** — turning frameworks into
controls, evidence and decisions that survive an audit. Background in threat
hunting, SIEM operations, pentesting and CTI automation; Master's in
Cybersecurity Management, Ethical Hacking and Offensive Security (EIP).
CCSP® and CCGP (ISMS Forum).

This GitHub is where the frameworks become code: small, honest tools that do one
thing, declare their limitations, and ship with tests and CI.

## Flagship projects

- **[grc-control-mapping](https://github.com/GarciaVillenaLuis/grc-control-mapping)** —
  ISO 27001:2022 ↔ NIST CSF 2.0 ↔ DORA control mapping as versioned CSV/JSON,
  with a coverage script that shows where the frameworks overlap and where they
  don't. The GRC artefact I wished existed.
- **[threat-intel-watcher](https://github.com/GarciaVillenaLuis/threat-intel-watcher)** —
  vulnerability prioritisation with real data: the CISA KEV catalogue and FIRST
  EPSS scores, combined into a dated, actionable report.
- **[terraform-azure-landing-zone-guardrails](https://github.com/GarciaVillenaLuis/terraform-azure-landing-zone-guardrails)** —
  Azure landing-zone guardrails as code: management groups, Azure Policy
  assignments and logging, validated in CI with `terraform fmt`/`validate`.

## More tools

- [kubernetes-devsecops-admission-sentinel](https://github.com/GarciaVillenaLuis/kubernetes-devsecops-admission-sentinel) — offline Kubernetes manifest auditor (Pod Security Standards / CIS), with AdmissionReview output.
- [aws-iam-least-privilege-auditor](https://github.com/GarciaVillenaLuis/aws-iam-least-privilege-auditor) — offline linter for AWS IAM policy JSON: wildcards, privilege-escalation paths, MFA conditions.
- [zero-trust-posture-matrix](https://github.com/GarciaVillenaLuis/zero-trust-posture-matrix) — Zero Trust maturity matrix (NIST SP 800-207 / CISA ZTMM) as a scored questionnaire.
- [cloud-sec-benchmarks](https://github.com/GarciaVillenaLuis/cloud-sec-benchmarks) — offline CIS benchmark evaluator over a JSON inventory.
- [azure-sentinel-kql-detection-rules](https://github.com/GarciaVillenaLuis/azure-sentinel-kql-detection-rules) — four commented Microsoft Sentinel KQL detections with a local simulator.

## How I work

Evidence over adjectives. Every public repo states what it does, what it does
not do, and how to verify it: tests in CI, examples with real output, and
limitations written down instead of hidden. If a tool is offline, it says so
on the first screen.
