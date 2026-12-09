# homelabinfra_infra

Infrastructure code for a local homelab running on a single Proxmox host. Terraform runs on your PC and creates Debian 13 VMs through the Proxmox API.

Technical documentation: [docs/technical/README.md](docs/technical/README.md)

## Prerequisites

- Proxmox VE 9 installed with the default options.
- Your PC can reach Proxmox on the network.
- You know the Proxmox `root` password.

In the commands below, replace `<PROXMOX_IP>` with the IP address of Proxmox.

## 1. Set up your PC

Install Terraform (CachyOS / Arch Linux).

```bash
sudo pacman -S terraform
```

Check the installation. The version must be 1.6 or later.

```bash
terraform version
```

Create the SSH key used to access the VMs. Skip this step if `~/.ssh/homelab` already exists.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/homelab
```

## 2. Set up Proxmox

Connect to Proxmox from your PC.

```bash
ssh root@<PROXMOX_IP>
```

Run the next commands inside this SSH session.

Create the Terraform user.

```bash
pveum user add terraform@pve
```

Create the Terraform role.

```bash
pveum role add Terraform -privs "Realm.AllocateUser, VM.PowerMgmt, VM.GuestAgent.Unrestricted, Sys.Console, Sys.Audit, Sys.AccessNetwork, VM.Config.Cloudinit, VM.Replicate, Pool.Allocate, SDN.Audit, Realm.Allocate, SDN.Use, Mapping.Modify, VM.Config.Memory, VM.GuestAgent.FileSystemMgmt, VM.Allocate, SDN.Allocate, VM.Console, VM.Clone, VM.Backup, Datastore.AllocateTemplate, VM.Snapshot, VM.Config.Network, Sys.Incoming, Sys.Modify, VM.Snapshot.Rollback, VM.Config.Disk, Datastore.Allocate, VM.Config.CPU, VM.Config.CDROM, Group.Allocate, Datastore.Audit, VM.Migrate, VM.GuestAgent.FileWrite, Mapping.Use, Datastore.AllocateSpace, Sys.Syslog, VM.Config.Options, Pool.Audit, User.Modify, VM.Config.HWType, VM.Audit, Sys.PowerMgmt, VM.GuestAgent.Audit, Mapping.Audit, VM.GuestAgent.FileRead, Permissions.Modify"
```

Assign the role to the user.

```bash
pveum aclmod / -user terraform@pve -role Terraform
```

Create the API token. Copy the `value` field from the output, because Proxmox shows it only once.

```bash
pveum user token add terraform@pve provider --privsep=0
```

Allow the `local` storage to hold importable disk images.

```bash
pvesm set local --content iso,vztmpl,backup,import
```

Show the node name. You need it in step 3.

```bash
hostname
```

Show the network gateway, which is the IP after `default via`. You need it in step 3.

```bash
ip route show default
```

Close the SSH session.

```bash
exit
```

## 3. Configure Terraform

From the root of this repository, open the Terraform folder.

```bash
cd terraform
```

Create your values file. Skip this step if `terraform.tfvars` already exists.

```bash
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` and set these values:

| Value | What to write |
|---|---|
| `proxmox_endpoint` | `https://<PROXMOX_IP>:8006/` |
| `proxmox_node` | The output of `hostname` |
| `gateway` | The gateway found in step 2 |
| `vms` | One entry per VM, each with a free IP on the Proxmox network and a free VM ID |

Set the API token. Replace `<TOKEN_VALUE>` with the value copied in step 2. Repeat this command in every new terminal.

```bash
export TF_VAR_proxmox_api_token='terraform@pve!provider=<TOKEN_VALUE>'
```

## 4. Create the VMs

Download the provider.

```bash
terraform init
```

Review the planned changes.

```bash
terraform plan
```

Create the VMs.

```bash
export TF_VAR_proxmox_api_token='terraform@pve!provider=cb525748-0240-4a2c-a4e4-7427c3c93c86'
terraform apply
```

Show the VM IP addresses.

```bash
terraform output vm_ips
```

Connect to a VM. Replace `<VM_IP>` with its address.

```bash
ssh -i ~/.ssh/homelab debian@<VM_IP>
ssh -i ~/.ssh/homelab debian@192.168.122.131
```

## Delete the VMs

```bash
terraform destroy
```
