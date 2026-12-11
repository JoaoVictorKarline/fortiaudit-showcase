# FortiAudit

**Offline FortiGate configuration auditor** — CIS Benchmark compliance, version-based vulnerability exposure (Fortinet PSIRT + NVD + CISA KEV + EPSS), attack-surface mapping and policy hygiene, with a multi-tenant web dashboard and Word reports for technical teams and management.

> 🔒 This repository is a **project showcase** (idea, architecture and screenshots). The source code is kept private and can be walked through in an interview on request.

![Operations overview](screenshots/01-overview.png)

---

## The problem

Auditing FortiGate firewalls by hand is slow and inconsistent: hundreds of CIS controls, dozens of PSIRT advisories per FortiOS branch, and large policy tables where shadowed rules and forgotten port-forwards hide. For an MSSP managing many customers, there is also no single view of *which* customer and *which* firewall needs attention first.

**FortiAudit turns a configuration backup (`.conf`) into an evidence-based assessment in seconds — fully offline, with no access to the firewall or the customer network.**

## What it does

| Area | Capability |
|---|---|
| **CIS Benchmark (FortiOS 7.4)** | 68 declarative rules covering 64 CIS controls. Each rule knows the FortiOS default value, so settings omitted from the backup are evaluated correctly; anything that cannot be proven from config is flagged `MANUAL` instead of a false PASS/FAIL. |
| **Vulnerability management** | Matches model + FortiOS version against Fortinet PSIRT, NVD, CISA KEV and EPSS. Checks *applicability* — is the vulnerable feature (SSL-VPN, admin on WAN, IPsec…) actually enabled and exposed? — and recommends the upgrade target. Threats mapped to MITRE ATT&CK. |
| **Attack surface** | Maps *Internet → interface → exposed service → internal destination* (VIPs, admin access on WAN, VPNs) with a risk rating and reasons. |
| **Policy hygiene (beyond CIS)** | Shadowed/redundant rules, any-any rules, unused objects, unapplied blocklists, policies without logging or security profiles, expired schedules. |
| **Scoring & risk acceptance** | Severity-weighted score, % compliant controls and per-object coverage. Formal risk exceptions (justification, owner, expiry) per control or per object; expired exceptions count again. |
| **Multi-tenant dashboard** | Customer → site → firewall → audit history, with trends, risk map (customers × themes), prioritized actions (30/60/90 days) and drill-down to the technical evidence. |
| **Reports (.docx)** | Technical assessment per firewall (methodology, every CIS control, CVEs, attack surface, action plan) and an executive report per customer in business language, mapped to ISO/IEC 27001:2022 Annex A. |

## Architecture

```mermaid
flowchart LR
    A[".conf backup upload"] --> B["Parser<br/>config/edit/set → tree<br/>secrets redacted at parse time"]
    B --> C["Rule engine<br/>CIS rules in YAML<br/>with FortiOS defaults"]
    B --> D["Vulnerability matcher<br/>version + feature applicability"]
    B --> E["Insights<br/>attack surface · shadowed rules · hygiene"]
    F[("CVE feed<br/>PSIRT · NVD · CISA KEV · EPSS")] --> D
    C --> G[("SQLite<br/>tenants · devices · audit runs")]
    D --> G
    E --> G
    G --> H["Risk posture<br/>themes mapped to ISO 27001"]
    H --> I["Web dashboard<br/>FastAPI + vanilla JS"]
    H --> J["Word reports<br/>technical + executive"]
    G --> K["CLI / Markdown / JSON"]
```

**Design principles**

1. **Dumb parser, declarative rules** — no CIS logic hard-coded; a new control is a new YAML entry.
2. **Backups omit defaults** — every rule declares its default; a missing key without a default becomes `MANUAL`, never a false result.
3. **Vulnerability with applicability** — CVE version range *and* feature in use → prioritize "affected **and** exposed".
4. **Privacy by design** — runs offline; only public identifiers (CPE/CVE) are used to fetch the feed; secrets (`ENC`, PSKs, private keys, SNMP communities) are never stored.
5. **Same numbers everywhere** — dashboards and reports read the same risk posture, so screens and documents always agree.

## Screenshots

> All screenshots use a lab FortiGate VM (evaluation license) — no customer data.

**Security findings, risk map and customer portfolio**
![Findings and risk map](screenshots/02-findings-and-risk-map.png)

**CIS controls per firewall** — compliance by section, object coverage and filtering
![CIS controls](screenshots/03-cis-controls.png)

**Vulnerability management** — recommended upgrade, risk bands and applicability per CVE
![Vulnerabilities](screenshots/04-vulnerabilities.png)

## Tech stack

Python 3.10+ · FastAPI · SQLite · python-docx · matplotlib · vanilla JavaScript front-end · pytest (70 automated tests)

## Roadmap

- Scheduled daily feed update and end-of-life tracking per FortiOS branch
- Postgres with per-tenant row-level security and encrypted config storage
- SSO/RBAC and optional read-only API collection (FortiGate / FortiManager)
- Support for additional vendors

## Author

**João Victor Knob** — Network Security Engineer (Fortinet NSE 4) · FortiGate · SD-WAN · IPsec VPN · SIEM

---

Fortinet, FortiGate and FortiOS are trademarks of Fortinet, Inc. This is an independent project, not affiliated with or endorsed by Fortinet. CIS® Benchmarks are a trademark of the Center for Internet Security.
