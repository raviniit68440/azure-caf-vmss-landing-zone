# `environments/`

> **Repository:** [azure-caf-vmss-landing-zone](https://github.com/raviniit68440/azure-caf-vmss-landing-zone)

## Overview
Multi-environment root configurations (`dev`, `staging`, `prod`) with isolated remote state.

## Contents

### Files
_No direct files (contains subdirectories)._

### Subdirectories
- **`dev/`**
- **`prod/`**
- **`staging/`**

## Standards & Best Practices
- **CAF Naming**: Follows `<resource_type>-<workload>-<env>-eus2-001`.
- **Security**: Validated via `tfsec` and `terraform validate` in CI/CD.
- **Multi-Environment**: Isolated state and environment-specific SKUs across `dev`, `staging`, and `prod`.
