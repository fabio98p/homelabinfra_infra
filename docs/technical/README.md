# Terraform technical documentation

The code in `terraform/` provisions Debian 13 VMs on a single local Proxmox host. It only creates the machines and exposes their IP addresses. OS configuration and k3s are handled outside Terraform.

## Stack

| Component | Version |
|---|---|
| Terraform | `>= 1.6` |
| Provider `bpg/proxmox` | `~> 0.97` |
| Proxmox VE | 9 |
| Guest OS | Debian 13 genericcloud (qcow2) |

## Contents

- [Architecture](architecture.md): files, resources and provisioning flow.
- [Configuration](configuration.md): variables, outputs and Proxmox prerequisites.
- [Decisions](decisions.md): design choices and their reasons.

Setup and run commands are in the root [README](../../README.md).

## Tests

The Terraform code has no automated tests. Use `terraform plan` to review changes before applying them.
