# Operator Runbooks

This section contains operator-facing procedures for R2-Explorer sharing
operations.

For share mode architecture and end-user behavior, see [Sharing](Sharing).
For first-line triage across auth/sync/restic/multipart/token failures, start
with [Troubleshooting Matrix](Troubleshooting).

## Runbooks

- [Cloudflare Access routing](Operators-Access-Policy-Split)
- [Access service token rotation](Operators-Key-Rotation)
- [Readonly maintenance windows](Operators-Readonly-Maintenance)
- [Incident response](Operators-Incident-Response)
- [Web CSP and analytics](Operators-Web-Csp-Analytics)
- [Rollback of Worker/share configuration](Operators-Rollback-Worker-Share)
- [Rollback of CLI release](Operators-Rollback-Cli-Release)
- [Security gates remediation](Operators-Security-Gates-Remediation)

## Baseline prerequisites

- `wrangler` authenticated for the target account.
- Worker environment variables and KV bindings configured:
  - `R2E_SHARES_KV`
  - `R2E_ACCESS_TEAM_DOMAIN`
  - `R2E_ACCESS_AUD`
  - `R2E_READONLY`
- `r2c` CLI available for Worker share lifecycle checks.
- Access to the deployment target for `https://files.unsigned.sh`.
