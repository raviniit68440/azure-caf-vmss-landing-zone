# `pipelines/`

> **Repository:** [azure-caf-vmss-landing-zone](https://github.com/raviniit68440/azure-caf-vmss-landing-zone)

## Overview
Azure DevOps (ADO) multi-stage YAML pipelines for Terraform validation and deployment.

## Contents

### Files
- **`azure-pipelines-infra.yml`**: Configuration/definition file in `pipelines/`.

### Subdirectories
_None_

## Standards & Best Practices
- **CAF Naming**: Follows `<resource_type>-<workload>-<env>-eus2-001`.
- **Security**: Validated via `tfsec` and `terraform validate` in CI/CD.
- **Multi-Environment**: Isolated state and environment-specific SKUs across `dev`, `staging`, and `prod`.
