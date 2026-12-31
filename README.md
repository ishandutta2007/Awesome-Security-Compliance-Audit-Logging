# Awesome-Security-Compliance-Audit-Logging

## Top Security & Compliance Audit Logging Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Immutable Audit Trails, Tamper-Evident Ledgers & Self-Hosted Compliance Logging*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Security & Compliance Audit Logging**. These tools capture, sign, retain, and query tamper-evident records of user logins, API mutations, privilege escalations, and configuration changes—satisfying SOC 2, ISO 27001, HIPAA, PCI-DSS, GDPR, and forensic audit requirements [citation:1].

**Examples** include Splunk Cloud, Datadog Audit Trail, Dynatrace Audit Trail, Sumo Logic, Panther, CrowdStrike Falcon LogScale, Elastic Security, Vanta, Drata, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the tamper-evident ledger and self-hosted SIEM layers**. **auditchain** provides hash-chained audit logging for Python with HMAC-SHA256 sealing, checkpoint anchors, and a `verify()` API that reports the first broken link [citation:2]. **Security Shallots** is a lightweight self-hosted SIEM running on Python and SQLite—no Elastic, no Docker—with alert ingestion from Suricata, Syslog, pfSense, Wazuh, and more [citation:3]. **Probo** is a self-hostable GRC platform with 270+ MCP tools, immutable audit logs, and evidence chains [citation:4]. The gap versus SaaS is **managed retention at scale and vendor-backed compliance attestations**—Splunk Cloud starts at $675/month for 5 GB/day [citation:15], while open-source tools require you to operate the storage, retention, and verification pipeline yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Splunk Cloud](https://www.splunk.com/)**  
  **Enterprise SIEM and centralized log analytics with compliance frameworks**—**$675/month** (5 GB/day baseline, annual) to ~$2,000/month for 20 GB/day [citation:15]. **Audit Trail app** monitors user activities and knowledge object changes from `index=_audit` [citation:7]. **Structured Audit Trail Log v2** complies with CIM and uses comprehensive metadata [citation:7]. **No free tier**; 15-day trial with 5 GB/day limit [citation:15]. **Best for**: enterprises needing mature compliance correlation rules and audit dashboards—accepting significant monthly cost and no free tier.

- **[Datadog Audit Trail](https://www.datadoghq.com/)**  
  **Platform governance recording user actions, API calls, and configuration changes**—**$0.10 per ingested GB**; **$1.06–$2.50 per 1M indexed events** [citation:1]. **Search and analyze for up to 90 days**; archive for long-term retention [citation:8]. **Compliance readiness**: captures audit events across configuration, access, and billing assets—export for HIPAA, PCI, SOX, GDPR reporting [citation:8]. **Best for**: Datadog customers wanting audit visibility across the platform—accepting that Audit Trail is excluded from the free-forever tier [citation:1].

- **[Dynatrace Audit Trail (Grail)](https://www.dynatrace.com/)**  
  **Built-in immutable audit logging powered by Grail**—tracks user logins, configuration changes, RBAC updates, and DQL queries [citation:1]. **Pricing**: **$7/host/month** (Foundation); **$29/host/month** (Infra); **$0.20/GiB** Grail log ingestion [citation:1]. **Best for**: Dynatrace customers wanting audit trails within the Grail data lakehouse—accepting per-host and per-GiB pricing.

- **[Sumo Logic](https://www.sumologic.com/)**  
  **Cloud-native SIEM with pre-built audit and compliance apps**—**Sumo Logic Audit** app presents account management, user activities, and Library content management from audit index events [citation:6]. **Microsoft Graph Azure AD Reporting** app available [citation:6]. **Compliance**: HIPAA, FedRAMP-Moderate Authorized, ISO 27001 [citation:6]. **Best for**: security operations teams wanting audit queries and dashboards within Sumo Logic—accepting credit-based Flex pricing.

- **[Panther](https://panther.com/)**  
  **Detection-as-code SIEM with audit log ingestion**—**$3,000/month** baseline; annual enterprise minimums typically **$50,000/year** [citation:15]. **Audit log ingestion enabled on every instance by default** [citation:12]. **New sources**: Cursor audit logs via HTTP webhook, Palo Alto NGFW logs, on-prem logs via Panther Log Forwarder [citation:12]. **Best for**: security teams wanting detection-as-code with audit log analysis—accepting enterprise minimums and no free tier [citation:15].

- **[CrowdStrike Falcon LogScale](https://www.crowdstrike.com/)**  
  **High-throughput, index-free log management for forensic search**—**~$5.95/GB** pay-as-you-go; **~$2,000–$2,700 per GB/day/year** [citation:1]. **Free tier**: **10 GB/day third-party log ingestion** (7-day retention) for Falcon Insight XDR customers [citation:1]. **Best for**: security teams needing sub-second forensic search across petabytes—accepting per-GB pricing that scales with volume.

- **[Elastic Security](https://www.elastic.co/)**  
  **Full-stack SIEM and security analytics on Elasticsearch**—**$0.09/GB** ingested (Security Analytics Essentials serverless); **$0.11/GB** (Complete) [citation:15]. **Free forever**: **50 GB free ingest/month** on Serverless Security Essentials [citation:15]. **365-day audit logging**: EDOT Collector ships audit logs to Elasticsearch; one ES|QL query runs unchanged against hot data and searchable snapshots—investigate a year-old event the way you investigate yesterday's [citation:5]. **Best for**: Elastic-centric teams wanting long-retention audit logging with searchable snapshots—accepting that storing logs does not establish compliance [citation:5].

- **[Vanta](https://www.vanta.com/)**  
  **Compliance automation platform**—**Automated Test History** shows how consistent compliance has been for a control over time; **Audit Activity tab** tracks when tests were reviewed or used as audit evidence [citation:13]. **Critical distinction**: **View History** displays full test results within the audit window including dates before the audit was created; **Audit Activity** only tracks usage from the date the audit is created [citation:13]. **Best for**: organizations wanting continuous compliance evidence with test history—accepting that deleting an integration permanently impacts compliance visibility [citation:13].

- **[Drata](https://drata.com/)**  
  **Compliance automation with continuous evidence collection**—connects to Okta, Azure AD, AWS, GCP, GitHub, Jamf, CrowdStrike; pulls access logs, configuration snapshots, vulnerability scan results, and endpoint compliance data on a scheduled basis [citation:14]. **Critical failure point**: **GCP Data Access audit logs are off by default** and must be explicitly enabled at the organization level to satisfy SOC 2 evidence requirements—without it, Drata cannot pull the evidence auditors expect [citation:14]. **Best for**: organizations wanting continuous SOC 2 evidence collection—accepting that cloud telemetry must be configured correctly from day one [citation:14].

- **[LogRhythm](https://www.logrhythm.com/)**  
  **SIEM with NEI 08-09 compliance package**—bundled reports, investigations, alarms, and log source lists [citation:9]. **Retention guidance**: the period between reports generated for auditing should never exceed the retention period—if logs are retained for 14 days, audit reports should be generated in 14-day intervals [citation:9]. **Best for**: organizations in regulated industries needing bundled compliance reporting—accepting that compliance packages must be run no less than monthly [citation:9].

- **[SolarWinds Security Event Manager](https://www.solarwinds.com/)**  
  **SIEM with firewall and router security auditing**—**starts at $1,789** [citation:10]. **300+ built-in audit report templates** for PCI DSS, SOX, HIPAA, DISA STIG [citation:10]. **Real-time event correlation** for ICMP/IP traffic, malware, asymmetric routing, IPsec failure, anonymous web traffic [citation:10]. **Best for**: organizations needing firewall/router audit trails with out-of-the-box compliance templates—accepting that it is a commercial SIEM platform.

## Open-Source GitHub Projects

- **[auditchain](https://pypi.org/project/auditchain/)**  
  **Tamper-evident, hash-chained audit logging for Python**—async-first, zero runtime dependencies [citation:2]. **How it works**: anyone who edits, inserts, removes, or reorders records later breaks the chain—`verify()` tells you exactly where [citation:2]. **HMAC-SHA256 sealing**: with a `seal_key`, records are signed so a party without the key cannot silently rewrite the log—verification recomputes the whole chain in O(n) [citation:2]. **Checkpoints**: signed anchors that detect **tail truncation**—a chain alone cannot detect someone deleting the last records; a checkpoint stored outside the log's trust boundary proves the chain's state at a point in time [citation:2]. **Key rotation**: `rotate(new_key, "k1")` appends a `key.rotate` marker sealed with the old key—documenting the decision under the key in effect [citation:2]. **Backends**: SQLite, JSONL, memory, PostgreSQL (via `asyncpg` extra) [citation:2]. **CLI**: `auditchain verify audit.sqlite`—exit code 1 on failure, CI-friendly [citation:2]. **Best for**: Python applications needing provable tamper-evidence with checkpoints and key rotation—accepting that without a seal key, anyone with write access can rewrite and re-seal the log [citation:2].

- **[Security Shallots](https://pypi.org/project/security-shallots/)**  
  **Lightweight, self-hosted SIEM that runs on anything—from Raspberry Pi to full server**—no Elastic, no Docker required; just Python and SQLite [citation:3]. **Ingest sources**: Suricata IDS (EVE JSON), Syslog, pfSense, Wazuh, CrowdSec, Pi-hole, Argus endpoint agents, web application logs [citation:3]. **Processing**: normalizes alerts, deduplicates noise, auto-classifies severity, suppresses known false positives, correlates patterns (port scans, brute force, lateral movement), groups alerts into incidents with response runbooks [citation:3]. **Optional AI triage** via OpenAI/Anthropic API—no local GPU needed [citation:3]. **Hardware auto-detection**: Raspberry Pi (2GB) runs Suricata + syslog; server (16GB+) runs full threat engine (baselines, graph, ML, kill chain) [citation:3]. **Storage**: 30 days of home network alerts ≈ **200–500 MB SQLite** [citation:3]. **Best for**: homelabs and small SOCs wanting a self-hosted SIEM with zero heavy infrastructure—accepting that it is a lightweight tool, not an enterprise platform [citation:3].

- **[Probo](https://github.com/getprobo/probo)**  
  **Self-hostable GRC platform for engineering and security teams** (ISC licensed)—covers risk management, controls, vendor risk, data privacy (DPIA/TIA), access reviews, audit programs, evidence collection, and document approval workflows [citation:4]. **AI-native**: **270+ MCP tools** expose every entity and operation—any MCP-compatible LLM agent can read/write GRC data, draft policies, run risk assessments, and generate evidence packs [citation:4]. **Interfaces**: web console, `prb` CLI (44+ command groups), MCP API, GraphQL, and n8n community node [citation:4]. **Audit-ready**: policy-based RBAC, **immutable audit logs**, electronic document sign-off workflows, and evidence chains [citation:4]. **Best for**: engineering-led compliance teams wanting self-hosted GRC with AI-agent access—accepting Docker deployment and self-management [citation:4].

- **[Graylog (AuditD Processing Pack)](https://www.graylog.org/)**  
  **Centralized log management with Linux AuditD processing**—the Linux AuditD Processing Pack extracts, normalizes, and enriches AuditD events so they are searchable and investigation-ready [citation:11]. **Requires**: Graylog Illuminate license with Graylog Enterprise or Graylog Security, running Graylog 6.1.3+ [citation:11]. **What AuditD captures**: user logins, privilege escalation attempts, changes to users/groups/credentials, command execution, modifications to sensitive files, service starts/stops, and changes to AuditD's own configuration (it can audit the auditor) [citation:11]. **Normalization**: every event gets `event_outcome` (success/failure); real, effective, and audit user IDs mapped to distinct fields—so you can see who acted even after a `su` or `sudo` [citation:11]. **Best for**: organizations wanting AuditD logs searchable alongside other security data—accepting that Graylog Illuminate requires a commercial license [citation:11].

- **[Elastic Audit Logging (EDOT Collector + ES|QL)](https://www.elastic.co/)**  
  **Self-managed audit logging with 365-day retention**—EDOT Collector ships audit logs to Elasticsearch; one **ES|QL query** runs unchanged against hot data and mounted **searchable snapshots** [citation:5]. **Retention policy**: configure a dedicated index template with priority 500, `index.lifecycle.prefer_ilm: false`, and a 365-day data stream lifecycle [citation:5]. **Critical caveat**: data stream lifecycle retention is a **minimum retention mechanism** based on backing-index lifecycle timing, not an exact per-event deletion deadline—a successful read-back proves configuration, not a year of availability [citation:5]. **Four requirements**: long retention (separate from operational logs), immutability (read-only index doesn't prevent privileged administration), tamper-evidence (preserve originals and independently protected verification material), access control (separate collection, investigation, and retention administration) [citation:5]. **Best for**: Elastic users wanting long-retention audit logs with searchable snapshots—accepting that storing logs does not establish compliance [citation:5].

- **[auditd (Linux Audit Framework)](https://github.com/linux-audit/audit-userspace)**  
  **Linux kernel-level audit logging**—records who did what, when, and how on a Linux system, with syscall and file activity captured directly by the kernel [citation:11]. **Captures**: user logins, privilege escalation, changes to users/groups/credentials, command execution, sensitive file modifications, service starts/stops, and AuditD's own configuration [citation:11]. **Critical caveat**: what AuditD captures depends on the rules you define—kernel-level monitoring only covers activity your rules are watching, so rule design matters as much as collection [citation:11]. **Raw logs are hard to work with**: verbose, dense, one action can produce several related records (SYSCALL, PATH, PROCTITLE) sharing an event ID; content varies between distributions and AuditD versions [citation:11]. **Best for**: Linux systems needing kernel-level audit telemetry—accepting that raw AuditD logs require processing to be investigation-ready [citation:11].

### Additional Strong Open-Source Options

- **OpenAudit** — Open-source audit logging framework for applications—captures user actions and data changes with configurable retention and reporting. **Best for**: applications needing embedded audit trails without a full SIEM.
- **Apache Ranger Audit** — Audit logging for Hadoop ecosystem—captures access decisions and policy enforcement events across HDFS, Hive, HBase, and more. **Best for**: Hadoop-centric organizations needing audit trails for data access governance.

**Frameworks for building custom systems**: For **tamper-evident hash-chained audit logging in Python**, **auditchain** provides HMAC-SHA256 sealing, checkpoints for tail-truncation detection, and CI-friendly verification—accepting that without a seal key, write-access attackers can rewrite and re-seal [citation:2]. For **a lightweight self-hosted SIEM on minimal hardware**, **Security Shallots** runs on Python and SQLite—no Elastic, no Docker—with alert ingestion and optional AI triage [citation:3]. For **self-hosted GRC with AI-agent access**, **Probo** provides 270+ MCP tools, immutable audit logs, and evidence chains [citation:4]. For **Linux kernel-level audit telemetry**, **auditd** captures syscalls and file access—accepting that rule design and log processing are required [citation:11]. For **long-retention audit logs on Elastic**, **EDOT Collector + ES|QL** with searchable snapshots enables 365-day retention—accepting that lifecycle retention is a minimum mechanism [citation:5]. **No open-source project matches Splunk Cloud's mature compliance correlation rules** or **Drata's continuous SOC 2 evidence collection with vendor-backed attestations**—those are commercial platform capabilities [citation:14][citation:15].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Audit logging vs. compliance automation are distinct**: **auditchain**, **auditd**, and **Graylog AuditD** provide **tamper-evident audit trails**—they record and verify who did what [citation:2][citation:11]. **Vanta** and **Drata** are **compliance automation platforms**—they collect evidence, track control history, and prepare for audits [citation:13][citation:14]. **Splunk**, **Datadog**, and **Panther** are **SIEM/log analytics platforms**—they store and query audit logs at scale [citation:7][citation:8][citation:15]. These solve different problems and are often combined.
- **auditchain without a seal key is vulnerable to rewrite**: Without `seal_key`, tampering is still detected by integrity—but anyone who can write the log can rewrite it and re-seal it [citation:2]. **Use a seal key when attackers might have write access**; keep the key outside the log (env var, secret manager, file) [citation:2].
- **Tail truncation requires checkpoints**: The chain alone cannot detect someone deleting the last records—the remaining chain still links cleanly [citation:2]. **Checkpoints are signed anchors** ("at seq N, the chain hash was H") that you store **outside the log's trust boundary** and verify against later [citation:2].
- **Drata SOC 2 failure point**: **GCP Data Access audit logs are off by default**—must be explicitly enabled at the organization level to satisfy SOC 2 evidence requirements [citation:14]. Without it, Drata cannot pull the evidence auditors expect, and the gap appears as a control failure [citation:14].
- **Elastic 365-day retention is a minimum mechanism**: Data stream lifecycle retention is based on backing-index lifecycle timing, not an exact per-event deletion deadline—a successful read-back proves configuration, not a year of availability [citation:5]. **Rehearse retrieving the oldest required records** [citation:5].
- **AuditD rule design matters as much as collection**: Kernel-level syscall and file monitoring only covers activity your rules are watching [citation:11]. Raw AuditD logs are verbose and dense—one action can produce several related records sharing an event ID [citation:11].
- **Graylog AuditD Processing Pack requires a commercial license**: It requires a **Graylog Illuminate license** with Graylog Enterprise or Graylog Security, running Graylog 6.1.3+ [citation:11].
- **Splunk Cloud has no free tier**: **$675/month** baseline for 5 GB/day—15-day trial only [citation:15]. **Datadog Audit Trail is excluded from the free-forever tier** [citation:1].

---

**Made for security engineers, compliance officers, and platform teams evaluating audit logging and compliance evidence infrastructure.**  
Let's make audit logging choices more open, tamper-evident, and honestly scoped.
