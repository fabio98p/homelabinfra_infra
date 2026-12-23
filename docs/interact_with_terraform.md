# Interact with terraform

return to the main Readme.md [here](../README.md)



### start terraform
```bash
cd homelabinfra_infra/terraform
export TF_VAR_proxmox_api_token='terraform@pve!provider=cb525748-0240-4a2c-a4e4-7427c3c93c86'
terraform init
terraform plan
terraform apply
cd ../..
```

### destroy terraform
```bash
export TF_VAR_proxmox_api_token='terraform@pve!provider=cb525748-0240-4a2c-a4e4-7427c3c93c86'
terraform destroy
```

### clean terraform cache
```bash
cd homelabinfra_infra/terraform
rm -rf .terraform
rm -f terraform.tfstate
cd ../..
```
