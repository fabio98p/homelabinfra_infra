# homelabinfra_infra

Infrastructure code for a local homelab running on a single Proxmox host. Terraform runs on your PC and creates Debian 13 VMs through the Proxmox API.

This operation must be do on a linux pc

## Setup Proxmox
Setup proxmox [here](docs/setup_proxmox.md)

## Setup Terraform on Proxmox
Setup proxmox [here](docs/setup_terraform_on_proxmox.md)

## Interact with terraform
full documentation [here](docs/interact_with_terraform.md)

Download the provider.

create with terraform
```bash
export TF_VAR_proxmox_api_token='terraform@pve!provider=cb525748-0240-4a2c-a4e4-7427c3c93c86'
terraform init
terraform plan
terraform apply
```

destroy with terraform
```bash
export TF_VAR_proxmox_api_token='terraform@pve!provider=cb525748-0240-4a2c-a4e4-7427c3c93c86'
terraform destroy
```

## Interact with Ansible
full documentation [here](docs/interact_with_ansible.md)

### Run Playbook
```bash
cd homelabinfra_infra/ansible
ansible-playbook -i inventory/hosts.yml setup_vm.yml
cd ../..
```

### Connect with the VMs

Show the VM IP addresses.

```bash
terraform output vm_ips
```

Connect to a VM. Replace `<VM_IP>` with its address.

```bash
ssh -i ~/.ssh/homelab debian@<VM_IP>
ssh -i ~/.ssh/homelab debian@192.168.122.131
```