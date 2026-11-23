# Configuration

Values are set in `terraform/terraform.tfvars`. The API token is passed through the `TF_VAR_proxmox_api_token` environment variable.

## Variables

| Variable | Type | Default | Description |
|---|---|---|---|
| `proxmox_endpoint` | string | required | Proxmox API URL |
| `proxmox_api_token` | string, sensitive | required | Full API token |
| `proxmox_node` | string | `pve` | Proxmox node name |
| `image_datastore` | string | `local` | Storage for the cloud image, must allow `Import` content |
| `vm_datastore` | string | `local-lvm` | Storage for VM disks and cloud-init |
| `network_bridge` | string | `vmbr0` | Proxmox network bridge |
| `gateway` | string | required | Network gateway |
| `ip_prefix` | number | `24` | Network prefix length |
| `ssh_public_key_path` | string | `~/.ssh/homelab.pub` | Public key injected into the VMs |
| `ci_user` | string | `debian` | User created by cloud-init |
| `debian_image_url` | string | Debian 13 genericcloud amd64 | Cloud image URL |
| `vms` | map of objects | required | VMs to create |

## VM definition

Each `vms` key is the VM name. Each value has these fields:

| Field | Type | Description |
|---|---|---|
| `vm_id` | number | Unique Proxmox VM ID |
| `cores` | number | vCPUs |
| `memory` | number | RAM in MB |
| `disk` | number | Disk size in GB |
| `ip` | string | Static IPv4 address, without prefix |

```hcl
vms = {
  "k3s-1" = { vm_id = 9011, cores = 2, memory = 4096, disk = 10, ip = "192.168.122.131" }
}
```

## Outputs

| Output | Description |
|---|---|
| `vm_ips` | Map of hostname to IP address |
| `ansible_inventory` | One `<name> ansible_host=<ip>` line per VM |

## Proxmox prerequisites

- A `terraform@pve` user with the `Terraform` role on `/` and an API token created with `--privsep=0`. The role uses the privilege list recommended by the `bpg/proxmox` provider for Proxmox VE 9.
- No `VM.Monitor` privilege in the role, because Proxmox VE 9 removed it.
- The `Import` content type enabled on the image datastore.

The setup commands are in the root [README](../../README.md).
