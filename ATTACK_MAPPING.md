# MITRE ATT&CK coverage map

| Rule file | Tactic | Technique | Sub-technique |
|---|---|---|---|
| `entra-impossible-token-replay.kql` | Initial Access · Defense Evasion | T1078 Valid Accounts · T1550 Use Alt Auth Material | T1078.004 Cloud Accounts |
| `graph-mass-permission-grant.kql` | Persistence · Privilege Escalation | T1098 Account Manipulation | T1098.003 Additional Cloud Roles |
| `defender-encoded-powershell-non-it.kql` | Execution · Defense Evasion | T1059 Command and Scripting Interpreter · T1027 Obfuscated Files or Information | T1059.001 PowerShell |
| `activity-policy-change-outside-window.kql` | Defense Evasion | T1562 Impair Defenses | T1562.001 Disable or Modify Tools |
| `aws-cloudtrail-console-login-new-ip-no-mfa.kql` | Initial Access | T1078 Valid Accounts | T1078.004 Cloud Accounts |
| `sentinel-incident-fanout-dedupe.kql` | (procedural / hygiene) | n/a | n/a |

## Coverage notes

- The pack focuses on identity and policy attack surface. Endpoint coverage
  stays thin on purpose, because Microsoft Defender for Endpoint and
  CrowdStrike both ship strong endpoint baselines and the marginal value of
  an in-house rule there is low.
- Every rule has been run in at least one production tenant for thirty days.
  Noise profiles in the rule headers come from real telemetry.
- The pack is pared down on purpose. Six rules a SOC actually uses beat
  sixty rules the SOC has muted.
