# Decisions

| Decision | Reason | Alternative not used |
|---|---|---|
| Use the `bpg/proxmox` provider | Chosen provider for this project | `telmate/proxmox` |
| Download the cloud image and import it as the VM disk | The whole setup stays reproducible from code | Hand-built golden template |
| Use minimal native cloud-init through the Proxmox API | Needs no snippets and no provider SSH access | Custom cloud-init snippets |
| Use static IPs defined in `var.vms` | IPs are known at plan time, without the guest agent | Reading IPs through the guest agent |
| Keep the guest agent disabled | The cloud image does not include it | Enabling it at creation, which can block apply |
| Authenticate with a dedicated `terraform@pve` API token | Avoids using root | `root` credentials |
| Use Debian 13 on all VMs | Keeps later configuration uniform | Mixed distributions |
| Limit Terraform to VM provisioning | Keeps responsibilities separate | Managing OS or apps from Terraform |
| Remove the `platform` VM from the example (2026-11-23) | ArgoCD, Vault and OpenSearch were removed, so it has no workload | Keeping an unused VM |
