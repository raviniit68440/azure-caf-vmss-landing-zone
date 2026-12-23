# `modules/`

> **Repository:** [azure-caf-vmss-landing-zone](https://github.com/raviniit68440/azure-caf-vmss-landing-zone)

## Overview
Clean, reusable Terraform child modules following Azure CAF naming and security baselines.

## Contents

### Files
_No direct files (contains subdirectories)._

### Subdirectories
- **`network/`**
- **`vmss/`**

## Standards & Best Practices
- **CAF Naming**: Follows `<resource_type>-<workload>-<env>-eus2-001`.
- **Security**: Validated via `tfsec` and `terraform validate` in CI/CD.
- **Multi-Environment**: Isolated state and environment-specific SKUs across `dev`, `staging`, and `prod`.
