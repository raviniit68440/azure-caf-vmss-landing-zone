# `.github/workflows/`

> **Repository:** [azure-caf-vmss-landing-zone](https://github.com/raviniit68440/azure-caf-vmss-landing-zone)

## Overview
GitHub Actions workflows for Terraform fmt/validate, tfsec IaC SAST, and OIDC deployments.

## Contents

### Files
- **`infra-cicd.yml`**: Configuration/definition file in `.github/workflows/`.

### Subdirectories
_None_

## Standards & Best Practices
- **CAF Naming**: Follows `<resource_type>-<workload>-<env>-eus2-001`.
- **Security**: Validated via `tfsec` and `terraform validate` in CI/CD.
- **Multi-Environment**: Isolated state and environment-specific SKUs across `dev`, `staging`, and `prod`.
