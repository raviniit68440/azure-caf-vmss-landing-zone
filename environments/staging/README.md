# `environments/staging/`

> **Repository:** [azure-caf-vmss-landing-zone](https://github.com/raviniit68440/azure-caf-vmss-landing-zone)

## Overview
Staging environment root module mirroring production topology for pre-release validation.

## Contents

### Files
- **`backend.tf`**: Configuration/definition file in `environments/staging/`.
- **`locals.tf`**: Configuration/definition file in `environments/staging/`.
- **`main.tf`**: Configuration/definition file in `environments/staging/`.
- **`terraform.tfvars.example`**: Configuration/definition file in `environments/staging/`.
- **`variables.tf`**: Configuration/definition file in `environments/staging/`.

### Subdirectories
_None_

## Standards & Best Practices
- **CAF Naming**: Follows `<resource_type>-<workload>-<env>-eus2-001`.
- **Security**: Validated via `tfsec` and `terraform validate` in CI/CD.
- **Multi-Environment**: Isolated state and environment-specific SKUs across `dev`, `staging`, and `prod`.
