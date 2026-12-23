# `environments/dev/`

> **Repository:** [azure-caf-vmss-landing-zone](https://github.com/raviniit68440/azure-caf-vmss-landing-zone)

## Overview
Development environment root module using cost-optimized SKUs and isolated `dev` state.

## Contents

### Files
- **`backend.tf`**: Configuration/definition file in `environments/dev/`.
- **`locals.tf`**: Configuration/definition file in `environments/dev/`.
- **`main.tf`**: Configuration/definition file in `environments/dev/`.
- **`terraform.tfvars.example`**: Configuration/definition file in `environments/dev/`.
- **`variables.tf`**: Configuration/definition file in `environments/dev/`.

### Subdirectories
_None_

## Standards & Best Practices
- **CAF Naming**: Follows `<resource_type>-<workload>-<env>-eus2-001`.
- **Security**: Validated via `tfsec` and `terraform validate` in CI/CD.
- **Multi-Environment**: Isolated state and environment-specific SKUs across `dev`, `staging`, and `prod`.
