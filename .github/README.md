# `.github/`

> **Repository:** [azure-caf-vmss-landing-zone](https://github.com/raviniit68440/azure-caf-vmss-landing-zone)

## Overview
GitHub platform configuration, automation, and CI/CD workflows.

## Contents

### Files
_No direct files (contains subdirectories)._

### Subdirectories
- **`workflows/`**

## Standards & Best Practices
- **CAF Naming**: Follows `<resource_type>-<workload>-<env>-eus2-001`.
- **Security**: Validated via `tfsec` and `terraform validate` in CI/CD.
- **Multi-Environment**: Isolated state and environment-specific SKUs across `dev`, `staging`, and `prod`.
