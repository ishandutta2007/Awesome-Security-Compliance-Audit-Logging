![Awesome Security & Compliance Audit Logging Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome Security & Compliance Audit Logging

## Top Security, Compliance & Immutable Audit Logging Ecosystem

**Curated Directory of Enterprise SaaS SIEMs, Compliance Automation & Open-Source Audit Logging Tools**  
*Focused on Immutable Audit Trails, Tamper-Evident Ledgers, SOC 2 / ISO 27001 / HIPAA Evidence & Self-Hosted SIEMs*  
**Last updated: March 2026**

This repository curates the leading **SaaS platforms** and **open-source GitHub projects** for **Security & Compliance Audit Logging**. These tools capture, cryptographically sign, retain, and query tamper-evident records of user logins, API mutations, privilege escalations, and configuration changes—helping engineering and security teams satisfy **SOC 2, ISO 27001, HIPAA, PCI-DSS, GDPR, and forensic audit** requirements.

**Examples** include Splunk Cloud, Datadog Audit Trail, Dynatrace Audit Trail, Sumo Logic, Panther, CrowdStrike Falcon LogScale, Elastic Security, Vanta, Drata, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the tamper-evident ledger and self-hosted SIEM layers**. **auditchain** provides hash-chained audit logging for Python with HMAC-SHA256 sealing, checkpoint anchors, and a `verify()` API that reports the first broken link [citation:2]. **Security Shallots** is a lightweight self-hosted SIEM running on Python and SQLite—no Elastic, no Docker—with alert ingestion from Suricata, Syslog, pfSense, Wazuh, and more [citation:3]. **Probo** is a self-hostable GRC platform with 270+ MCP tools, immutable audit logs, and evidence chains [citation:4]. The gap versus SaaS is **managed retention at scale and vendor-backed compliance attestations**—Splunk Cloud starts at $675/month for 5 GB/day [citation:15], while open-source tools require you to operate the storage, retention, and verification pipeline yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## 📊 Sector Overview & Market Dynamics

The global security information and event management (SIEM) and compliance audit logging market is estimated at **$6.5B–$8.2B** (2025–2026), driven by SOC 2, ISO 27001, HIPAA, and AI governance mandates. The sector is **moderately fragmented**: enterprise incumbents (Splunk, CrowdStrike, Datadog, Elastic) dominate large-scale log retention and SIEM workflows, while specialized compliance automation platforms (Vanta, Drata) and detection-as-code challengers (Panther) capture fast-growing mid-market and cloud-native segments.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Splunk Cloud](https://www.splunk.com/)** | Enterprise SIEM and centralized log analytics with compliance frameworks and Audit Trail app (`index=_audit`). | $675/mo (5 GB/day baseline, annual) | 15-day free trial (5 GB/day limit) | $4.2B ARR ($28B Cisco acq.) |
| **[CrowdStrike Falcon LogScale](https://www.crowdstrike.com/)** | High-throughput, index-free log management for sub-second forensic search across petabytes. | $5.95/GB pay-as-you-go | 10 GB/day free (7-day retention) for Falcon Insight XDR | $4.0B ARR ($85B+ market cap) |
| **[Datadog Audit Trail](https://www.datadoghq.com/)** | Platform governance recording user actions, API calls, and configuration changes with 90-day search. | $0.10/GB ingested + $1.06/1M indexed events | 14-day free trial (excluded from free-forever tier) | $2.7B ARR ($45B+ market cap) |
| **[Dynatrace Audit Trail (Grail)](https://www.dynatrace.com/)** | Built-in immutable audit logging powered by Grail tracking logins, RBAC updates, and DQL queries. | $7/host/mo (Foundation) + $0.20/GiB Grail logs | 15-day free trial (full platform) | $1.7B ARR ($15B+ market cap) |
| **[Elastic Security](https://www.elastic.co/)** | Full-stack SIEM and security analytics on Elasticsearch with 365-day audit logging and searchable snapshots. | $0.09/GB ingested (Serverless Essentials) | 50 GB/month free forever (Serverless) | $1.4B ARR ($10B+ market cap) |
| **[SolarWinds Security Event Manager](https://www.solarwinds.com/)** | SIEM with firewall/router security auditing and 300+ built-in PCI DSS, SOX, HIPAA, and DISA STIG templates. | $1,789/yr (~$149/mo) | 30-day free trial (full features) | $750M+ rev ($2.2B market cap) |
| **[LogRhythm](https://www.logrhythm.com/)** | SIEM with NEI 08-09 compliance package, bundled audit reports, investigations, and alarms. | $3,000/mo (est. starting tier) | 14-day guided trial / POC | $400M+ ARR (merged w/ Exabeam) |
| **[Sumo Logic](https://www.sumologic.com/)** | Cloud-native SIEM with pre-built audit apps, HIPAA, FedRAMP-Moderate, and ISO 27001 compliance. | $99/mo (or $3.14/GB ingested) | 30-day free trial (1 GB/day limit) | $300M+ ARR ($1.7B acq.) |
| **[Vanta](https://www.vanta.com/)** | Compliance automation platform with Automated Test History and Audit Activity evidence tracking. | $625/mo ($7,500/yr starting) | 14-day guided trial / demo | $2.45B valuation ($100M+ ARR) |
| **[Drata](https://drata.com/)** | Continuous compliance automation connecting to Okta, AWS, GCP, and GitHub for SOC 2 evidence collection. | $625/mo ($7,500/yr starting) | 14-day guided trial / demo | $2.0B valuation ($100M+ ARR) |
| **[Panther](https://panther.com/)** | Detection-as-code SIEM with default audit log ingestion and webhook/forwarder support. | $3,000/mo ($50,000/yr enterprise min.) | 14-day guided trial / sandbox | $1.4B valuation ($30M+ ARR) |

## 🛠️ Open-Source GitHub Projects

- **[Elastic Audit Logging (Elasticsearch + EDOT Collector)](https://github.com/elastic/elasticsearch)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white)](https://github.com/elastic/elasticsearch/stargazers)  
  **Self-managed audit logging with 365-day retention**—EDOT Collector ships audit logs to Elasticsearch; one **ES|QL query** runs unchanged against hot data and mounted **searchable snapshots**. Configure a dedicated index template with a 365-day data stream lifecycle for long-term compliance retention. **Best for**: Elastic users wanting long-retention audit logs with searchable snapshots.

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  **High-performance observability data pipeline**—built in Rust for collecting, transforming, and routing security and audit logs to S3, ClickHouse, Elasticsearch, or SIEMs with guaranteed delivery and low overhead. **Best for**: high-throughput audit log routing, PII redaction, and schema normalization.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  **Open-source XDR and SIEM platform**—provides host-based intrusion detection, file integrity monitoring (FIM), log data analysis, and built-in compliance dashboards for PCI DSS, HIPAA, GDPR, and NIST 800-53. **Best for**: teams needing an all-in-one self-hosted SIEM with compliance reporting.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  **Community-driven, Apache 2.0-licensed search and analytics suite**—includes Security Analytics, immutable index state management, and audit logging plugins for tracking cluster access and query activity. **Best for**: organizations wanting an open-source, vendor-neutral log analytics and SIEM backend.

- **[Fluentd](https://github.com/fluent/fluentd)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluentd?style=social&color=white)](https://github.com/fluent/fluentd/stargazers)  
  **Unified logging layer (CNCF graduated)**—decouples data sources from backend systems with 500+ plugins for collecting, filtering, and archiving audit trails to immutable object storage. **Best for**: Kubernetes and cloud-native environments needing standardized audit log collection.

- **[Graylog (with AuditD Processing Pack)](https://github.com/Graylog2/graylog2-server)** [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  **Centralized log management with Linux AuditD processing**—extracts, normalizes, and enriches AuditD events (`event_outcome`, real/effective/audit user IDs) so you can trace actions even after `su` or `sudo`. **Best for**: organizations wanting AuditD logs searchable alongside other security data.

- **[Probo](https://github.com/getprobo/probo)** [![GitHub_Stars](https://img.shields.io/github/stars/getprobo/probo?style=social&color=white)](https://github.com/getprobo/probo/stargazers)  
  **Self-hostable GRC platform for engineering and security teams** (ISC licensed)—covers risk management, controls, vendor risk, access reviews, **immutable audit logs**, and evidence chains with **270+ MCP tools** for AI-agent workflows. **Best for**: engineering-led compliance teams wanting self-hosted GRC.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  **Centralized security and audit logging for Hadoop/data lake ecosystems**—captures access decisions and policy enforcement events across HDFS, Hive, HBase, Kafka, and Trino. **Best for**: data engineering teams needing fine-grained data access audit trails.

- **[auditd (Linux Audit Framework)](https://github.com/linux-audit/audit-userspace)** [![GitHub_Stars](https://img.shields.io/github/stars/linux-audit/audit-userspace?style=social&color=white)](https://github.com/linux-audit/audit-userspace/stargazers)  
  **Linux kernel-level audit logging**—records syscalls, file access, user logins, privilege escalation, and AuditD configuration changes directly from the kernel. **Best for**: Linux systems needing kernel-level audit telemetry.

- **[auditchain](https://pypi.org/project/auditchain/)** *(PyPI)*  
  **Tamper-evident, hash-chained audit logging for Python**—async-first with zero runtime dependencies, HMAC-SHA256 sealing, signed checkpoints for tail-truncation detection, key rotation, and `auditchain verify` CLI. **Best for**: Python applications needing provable tamper-evidence.

- **[Security Shallots](https://pypi.org/project/security-shallots/)** *(PyPI)*  
  **Lightweight, self-hosted SIEM on Python and SQLite**—runs on Raspberry Pi to full servers without Elastic or Docker, ingesting Suricata, Syslog, pfSense, Wazuh, and CrowdSec. **Best for**: homelabs and small SOCs wanting zero-overhead self-hosted SIEM.

**Frameworks for building custom systems**: For **tamper-evident hash-chained audit logging in Python**, **auditchain** provides HMAC-SHA256 sealing, checkpoints for tail-truncation detection, and CI-friendly verification—accepting that without a seal key, write-access attackers can rewrite and re-seal [citation:2]. For **a lightweight self-hosted SIEM on minimal hardware**, **Security Shallots** runs on Python and SQLite—no Elastic, no Docker—with alert ingestion and optional AI triage [citation:3]. For **self-hosted GRC with AI-agent access**, **Probo** provides 270+ MCP tools, immutable audit logs, and evidence chains [citation:4]. For **Linux kernel-level audit telemetry**, **auditd** captures syscalls and file access—accepting that rule design and log processing are required [citation:11]. For **long-retention audit logs on Elastic**, **EDOT Collector + ES|QL** with searchable snapshots enables 365-day retention—accepting that lifecycle retention is a minimum mechanism [citation:5]. **No open-source project matches Splunk Cloud's mature compliance correlation rules** or **Drata's continuous SOC 2 evidence collection with vendor-backed attestations**—those are commercial platform capabilities [citation:14][citation:15].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Audit logging vs. compliance automation are distinct**: **auditchain**, **auditd**, and **Graylog AuditD** provide **tamper-evident audit trails**—they record and verify who did what [citation:2][citation:11]. **Vanta** and **Drata** are **compliance automation platforms**—they collect evidence, track control history, and prepare for audits [citation:13][citation:14]. **Splunk**, **Datadog**, and **Panther** are **SIEM/log analytics platforms**—they store and query audit logs at scale [citation:7][citation:8][citation:15]. These solve different problems and are often combined.
- **auditchain without a seal key is vulnerable to rewrite**: Without `seal_key`, tampering is still detected by integrity—but anyone who can write the log can rewrite it and re-seal it [citation:2]. **Use a seal key when attackers might have write access**; keep the key outside the log (env var, secret manager, file) [citation:2].
- **Tail truncation requires checkpoints**: The chain alone cannot detect someone deleting the last records—the remaining chain still links cleanly [citation:2]. **Checkpoints are signed anchors** ("at seq N, the chain hash was H") that you store **outside the log's trust boundary** and verify against later [citation:2].
- **Drata SOC 2 failure point**: **GCP Data Access audit logs are off by default**—must be explicitly enabled at the organization level to satisfy SOC 2 evidence requirements [citation:14]. Without it, Drata cannot pull the evidence auditors expect, and the gap appears as a control failure [citation:14].

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Security-Compliance-Audit-Logging&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Security-Compliance-Audit-Logging&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Security & Compliance Audit Logging**! If you found this curated list helpful, please consider **starring**, **forking**, and **sharing** this repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007) — [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
- **Elastic 365-day retention is a minimum mechanism**: Data stream lifecycle retention is based on backing-index lifecycle timing, not an exact per-event deletion deadline—a successful read-back proves configuration, not a year of availability [citation:5]. **Rehearse retrieving the oldest required records** [citation:5].
- **AuditD rule design matters as much as collection**: Kernel-level syscall and file monitoring only covers activity your rules are watching [citation:11]. Raw AuditD logs are verbose and dense—one action can produce several related records sharing an event ID [citation:11].
- **Graylog AuditD Processing Pack requires a commercial license**: It requires a **Graylog Illuminate license** with Graylog Enterprise or Graylog Security, running Graylog 6.1.3+ [citation:11].
- **Splunk Cloud has no free tier**: **$675/month** baseline for 5 GB/day—15-day trial only [citation:15]. **Datadog Audit Trail is excluded from the free-forever tier** [citation:1].

---

**Made for security engineers, compliance officers, and platform teams evaluating audit logging and compliance evidence infrastructure.**  
Let's make audit logging choices more open, tamper-evident, and honestly scoped.
