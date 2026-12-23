# `environments/prod/`

> **Repository:** [azure-caf-vmss-landing-zone](https://github.com/raviniit68440/azure-caf-vmss-landing-zone)

## Overview
Production environment root module with hardened SKUs, OIDC remote state, and CAF governance.

## Contents

### Files
- **`backend.tf`**: Configuration/definition file in `environments/prod/`.
- **`locals.tf`**: Configuration/definition file in `environments/prod/`.
- **`main.tf`**: Configuration/definition file in `environments/prod/`.
- **`terraform.tfvars.example`**: Configuration/definition file in `environments/prod/`.
- **`variables.tf`**: Configuration/definition file in `environments/prod/`.

### Subdirectories
_None_

## Standards & Best Practices
- **CAF Naming**: Follows `<resource_type>-<workload>-<env>-eus2-001`.
- **Security**: Validated via `tfsec` and `terraform validate` in CI/CD.
- **Multi-Environment**: Isolated state and environment-specific SKUs across `dev`, `staging`, and `prod`.
