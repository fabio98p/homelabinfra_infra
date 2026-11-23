# Architecture

## Provisioning flow

```mermaid
flowchart LR
    A[terraform.tfvars] --> T[Terraform]
    B[TF_VAR_proxmox_api_token] --> T
    C[SSH public key] --> T
    T -->|Proxmox API| D[Download Debian 13 image]
    D --> E[Create one VM per entry in var.vms]
    E --> F[Cloud-init: hostname, IP, user, SSH key]
    T --> G[Outputs: vm_ips, ansible_inventory]
```

## Files

| File | Responsibility |
|---|---|
| `terraform/versions.tf` | Terraform and provider version constraints |
| `terraform/providers.tf` | Proxmox connection |
| `terraform/variables.tf` | Input variable declarations |
| `terraform/main.tf` | Cloud image download and VM resources |
| `terraform/outputs.tf` | VM IP map and INI-style inventory |
| `terraform/terraform.tfvars.example` | Template for local values |
| `terraform/.terraform.lock.hcl` | Locked provider versions, committed to git |

`terraform.tfvars` and `*.tfstate` are local files ignored by git.

## Resources

### `proxmox_virtual_environment_download_file.debian13`

Downloads the cloud image once to `var.image_datastore` with content type `import`. `overwrite = false` prevents a new download on each apply.

### `proxmox_virtual_environment_vm.vm`

Creates one VM for each entry in `var.vms`. The map key is both the VM name and its hostname.

| Setting | Value |
|---|---|
| CPU type | `x86-64-v2-AES` |
| Disk | Imported from the cloud image on `virtio0`, with discard enabled |
| Network | One device on `var.network_bridge` |
| DNS | `1.1.1.1`, `8.8.8.8` |
| Tags | `terraform`, `debian13` |
| QEMU guest agent | Disabled |
| `stop_on_destroy` | `true`, so VMs can stop cleanly without the agent |

## Behavior to know

- Removing an entry from `var.vms` destroys that VM on the next apply.
- Changing the cloud-init SSH keys forces the VM to be recreated.
- IP addresses are static, so outputs do not depend on the guest agent.
- The provider accepts the self-signed Proxmox certificate (`insecure = true`).
