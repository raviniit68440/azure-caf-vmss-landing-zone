# Azure CAF Virtual Machine Scale Set (VMSS) Landing Zone

![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.9.0-623CE4?logo=terraform)
![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4?logo=microsoftazure)
![CAF](https://img.shields.io/badge/Framework-Azure%20CAF-blue)

Clean, modular Azure Cloud Adoption Framework (CAF) Landing Zone for **VMSS** with simple reusable child modules, multi-environment support (`dev`, `staging`, `prod`), usage examples, and an operations runbook.

## Architecture

```mermaid
flowchart LR
    Env[environments/dev | staging | prod] --> Net[modules/network]
    Env --> Res[modules/vmss]
    Net -->|subnet_id| Res
```

## CAF Naming Convention

All resources follow `<resource_type>-<workload>-<env>-<region>-<instance>`:
- Resource Group: `rg-vmss-<env>-eus2-001`
- Virtual Network: `vnet-vmss-<env>-eus2-001`
- Workload Resource: `vmss-vmss-<env>-eus2-001`

## Multi-Environment Sizing

| Environment | Directory | SKU / Size |
|---|---|---|
| `dev` | `environments/dev/` | `Standard_B2s` |
| `staging` | `environments/staging/` | `Standard_D2s_v5` |
| `prod` | `environments/prod/` | `Standard_D4s_v5` |

## Usage Example

See [`examples/complete/main.tf`](examples/complete/main.tf) for a standalone consumption example.

## Operations Runbook

### Day-0: Initial Deployment
```bash
cd environments/prod
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

### Day-2: Scaling / SKU Upgrade
1. Update the SKU/instance variable in `environments/<env>/main.tf`.
2. Open a PR — GitHub Actions runs `terraform fmt`, `terraform validate`, and `tfsec`.
3. Merge to `main` to apply via OIDC.

### Rollback
1. Revert the commit on `main` (`git revert <sha>`).
2. Re-run the `CAF Landing Zone CI/CD` workflow.
