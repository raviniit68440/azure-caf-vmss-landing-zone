# `modules/network/`

> **Repository:** [azure-caf-vmss-landing-zone](https://github.com/raviniit68440/azure-caf-vmss-landing-zone)

## Overview
Reusable Virtual Network and Workload Subnet child module with CAF naming and tagging.

## Contents

### Files
- **`main.tf`**: Configuration/definition file in `modules/network/`.
- **`outputs.tf`**: Configuration/definition file in `modules/network/`.
- **`variables.tf`**: Configuration/definition file in `modules/network/`.

### Subdirectories
_None_

## Standards & Best Practices
- **CAF Naming**: Follows `<resource_type>-<workload>-<env>-eus2-001`.
- **Security**: Validated via `tfsec` and `terraform validate` in CI/CD.
- **Multi-Environment**: Isolated state and environment-specific SKUs across `dev`, `staging`, and `prod`.
