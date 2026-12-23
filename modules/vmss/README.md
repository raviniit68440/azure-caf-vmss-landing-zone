# `modules/vmss/`

> **Repository:** [azure-caf-vmss-landing-zone](https://github.com/raviniit68440/azure-caf-vmss-landing-zone)

## Overview
Workload-specific Terraform child module `modules/vmss` for `azure-caf-vmss-landing-zone`.

## Contents

### Files
- **`main.tf`**: Configuration/definition file in `modules/vmss/`.
- **`outputs.tf`**: Configuration/definition file in `modules/vmss/`.
- **`variables.tf`**: Configuration/definition file in `modules/vmss/`.

### Subdirectories
_None_

## Standards & Best Practices
- **CAF Naming**: Follows `<resource_type>-<workload>-<env>-eus2-001`.
- **Security**: Validated via `tfsec` and `terraform validate` in CI/CD.
- **Multi-Environment**: Isolated state and environment-specific SKUs across `dev`, `staging`, and `prod`.
