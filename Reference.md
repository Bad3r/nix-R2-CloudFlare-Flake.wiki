# Option Reference

Canonical option reference for all public module surfaces in this repository.

## NixOS modules

- [`services.r2-sync`](Reference-services-r2-sync)
- [`services.r2-restic`](Reference-services-r2-restic)
- [`programs.git-annex-r2`](Reference-programs-git-annex-r2)

## Home Manager modules

- [`programs.r2-cloud`](Reference-programs-r2-cloud)
- [`programs.r2-cloud.credentials`](Reference-programs-r2-cloud-credentials)
- [`programs.r2-cloud` managed rclone config behavior](Reference-programs-r2-cloud-rclone-config)

## Scope and guarantees

- Each option entry includes type, default, requirement semantics, and a usage snippet.
- Failure semantics are listed using the exact assertion messages from module code.
- For architecture and phased roadmap context, see [Plan](https://github.com/Bad3r/nix-R2-CloudFlare-Flake/blob/main/docs/plan.md).
