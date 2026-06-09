# kemettech-sentinel-detection-pack

Microsoft Sentinel analytic rules and SOAR-friendly KQL, pulled out of
real detection-engineering engagements.

Every rule in this pack:

- Maps to a MITRE ATT&CK technique (single-source `ATTACK_MAPPING.md`).
- Has a documented noise profile (what triggers it falsely, what to tune).
- Ships with a suggested SOAR action and a human-loop checkpoint.
- Has been run in at least one production tenant for thirty days.


> **Need these deployed and tuned in your tenant?** KeMeT Tech does
> Microsoft Sentinel implementation and detection engineering: rules mapped to
> MITRE ATT&CK, SOAR playbooks, MMA-to-AMA migration, cost tuning.
> [Book a 30-minute call](https://kemettech.net/contact) and get a written
> scope within 48 hours, or browse [the practice page](https://kemettech.net/services/detection).

## Files

| Rule | Technique | What it catches |
|---|---|---|
| `entra-impossible-token-replay.kql` | T1078.004 / T1550 | OAuth refresh-token reuse from a location that does not match the original interactive sign-in. |
| `graph-mass-permission-grant.kql` | T1098.003 | A single principal granting tenant-wide high-impact Graph permissions to a new app. |
| `defender-encoded-powershell-non-it.kql` | T1059.001 | EncodedCommand PowerShell launched from a non-IT user identity. |
| `activity-policy-change-outside-window.kql` | T1562.001 | Azure Policy assignment changes outside the documented change window. |
| `aws-cloudtrail-console-login-new-ip-no-mfa.kql` | T1078.004 | AWS console login without MFA from an IP the principal has never used. |
| `sentinel-incident-fanout-dedupe.kql` | (procedural) | Deduplicates Defender-XDR-sourced incidents within a tight window to keep SOAR fan-out clean. |

## How to use

1. Read `ATTACK_MAPPING.md` to confirm the coverage gap each rule addresses.
2. Open the `.kql` file in your Sentinel workspace's **Logs** blade and run it
   against the last seven days. Read the comment block at the top before
   converting it to an analytic rule.
3. Tune the noise filters (every file has a `// TUNE:` block) for your tenant.
4. Wire the suggested SOAR Logic App. Each rule's comment block names the
   Logic-App trigger and the human-loop checkpoint.

## Compatibility

All rules target Microsoft Sentinel on a Log Analytics workspace with:

- `SigninLogs` and `AuditLogs` from Entra ID diagnostic settings.
- `DeviceProcessEvents` from Defender for Endpoint via the M365D connector.
- `AzureActivity` from the Azure Activity connector at the management-group
  scope.
- `AWSCloudTrail` via the AWS S3 connector (CloudTrail Organization Trail).

If a table is missing the rule will surface a clear error in Sentinel. No rule
silently does nothing.

## License

MIT. Use it, fork it, ship it. If a rule saves your SOC a quarter of
analyst-hours, send a note to support@kemettech.net — and if you want the
full rollout done for you, [start here](https://kemettech.net/contact).
