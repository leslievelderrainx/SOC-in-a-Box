# SOC-in-a-Box — Elastic SIEM Detection Rules

## Overview

This directory contains 10 custom detection rules configured in Elastic Security for the SOC-in-a-Box project, covering Linux and Windows systems hosted in Google Cloud Platform (GCP).

## Detection rules

| # | Detection rule | Platform | Severity | Risk score | MITRE ATT&CK |
|---|---|---|---|---:|---|
| 1 | Linux Repeated Authentication Failures | Linux | Medium | 47 | T1110 |
| 2 | Suspicious PowerShell Execution | Windows | Medium | 47 | T1059.001 |
| 3 | Windows Event Log Cleared | Windows | High | 73 | T1070.001 |
| 4 | Windows New User Account Created | Windows | Medium | 47 | T1136.001 |
| 5 | Windows User Added to Administrators Group | Windows | High | 73 | T1098.007 |
| 6 | Linux Successful Root Login | Linux | High | 73 | T1078.003 |
| 7 | Linux User Account Creation | Linux | Medium | 47 | T1136.001 |
| 8 | Linux Sudo Authentication Failures | Linux | Medium | 47 | T1548.003 |
| 9 | Windows Brute Force Detection | Windows | Medium | 47 | T1110.001 |
| 10 | Windows Scheduled Task Creation | Windows | Medium | 47 | T1053.005 |

The MITRE mappings describe intended detection coverage, not confirmed attack activity.

## Configuration

- SIEM: Elastic Security
- Index pattern: `logs-*`
- Query language: KQL
- Rule types: Custom query and threshold
- Planned execution interval: 5 minutes
- Planned additional look-back: 1 minute
- Export format: NDJSON
- Coverage: 4 Linux rules and 6 Windows rules

## Files

```text
detection-rules/
├── README.md
└── soc_detection_rules.ndjson
```

The NDJSON file is the combined Elastic Security rule export. The exported configuration is the source of truth for exact rule settings.

## Import instructions

1. Open Elastic Security and navigate to **Rules → Detection rules (SIEM)**.
2. Locate the **Import rules** option.
3. Select `soc_detection_rules.ndjson`.
4. Review any duplicate-rule or overwrite options before importing.
5. Confirm the index patterns, required fields, schedules and thresholds match the target environment.
6. Enable the rules when authorized and check their execution status in Rule management.

## Verification and testing

The Rule management screenshot showed the following at the time of verification:

| Check | Result |
|---|---|
| Custom rules installed | 10/10 |
| Rules enabled | 10/10 |
| Last execution succeeded | 10/10 |
| Visible execution errors | None |
| Linux Auditd authentication failure telemetry | Observed in Discover |
| Controlled end-to-end alert testing | Pending |

Successful rule execution confirms that the rule ran without a reported execution failure. It does not establish that matching telemetry exists or that the rule generates an alert for its intended behavior.

## Known limitations and next steps

- VM access limitations prevent complete controlled end-to-end testing at this stage.
- Confirm Windows Security event ingestion and required ECS/Auditd field mappings.
- Validate each rule against authorized test events and review resulting alerts.
- Tune thresholds and false positives, including duplicate Auditd records and routine administrative activity.
- Review the export for environment-specific identifiers and sensitive information before committing.
- Document test results and investigation procedures as validation progresses.

## Project

SOC-in-a-Box — cloud-based security monitoring and detection engineering.
