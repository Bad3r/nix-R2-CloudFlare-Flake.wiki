# nix-R2-CloudFlare-Flake

## Getting Started

- [Quickstart](Quickstart) — Template-based bootstrap for sync-only and full setups
- [Credentials](Credentials) — Credential paths, environment variables, and secret file layout

## Guides

- [Sync](Sync) — rclone mount and bisync configuration
- [Versioning](Versioning) — restic snapshots and git-annex large file tracking
- [Sharing](Sharing) — Presigned URLs, Worker shares, and Access policy setup
- [Troubleshooting](Troubleshooting) — Diagnostic matrix for auth, sync, backup, and share failures

## Operator Runbooks

- [Operator Runbooks](Operators) — Index of all operational procedures
  - [Key Rotation](Operators-Key-Rotation)
  - [Readonly Maintenance](Operators-Readonly-Maintenance)
  - [Access Policy Split](Operators-Access-Policy-Split)
  - [Incident Response](Operators-Incident-Response)
  - [Rollback Worker/Share](Operators-Rollback-Worker-Share)
  - [Rollback CLI Release](Operators-Rollback-Cli-Release)
  - [Security Gates Remediation](Operators-Security-Gates-Remediation)
  - [Web CSP/Analytics](Operators-Web-Csp-Analytics)

## Option Reference

- [Option Reference](Reference) — Index of all module option pages
  - [`services.r2-sync`](Reference-services-r2-sync)
  - [`services.r2-restic`](Reference-services-r2-restic)
  - [`programs.git-annex-r2`](Reference-programs-git-annex-r2)
  - [`programs.r2-cloud`](Reference-programs-r2-cloud)
  - [`programs.r2-cloud.credentials`](Reference-programs-r2-cloud-credentials)
  - [`programs.r2-cloud` rclone config](Reference-programs-r2-cloud-rclone-config)

---

> This wiki mirrors [`docs/`](https://github.com/Bad3r/nix-R2-CloudFlare-Flake/tree/main/docs). Edit source files in the main repository.
