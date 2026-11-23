# homelab-infra — Contesto per il task: Ansible

## Scopo di questo documento

Fornisce il contesto necessario a una chat dedicata esclusivamente alla parte Ansible del progetto. Riassume l'architettura generale, il punto di partenza ereditato dalla fase Terraform e cosa Ansible deve produrre, lasciando alla chat dedicata l'elaborazione dei singoli passaggi. Le voci sono distinte tra decisioni già prese, raccomandazioni e voci ancora da confermare.

## Contesto del progetto (sintesi)

Laboratorio on-premise per l'esercizio di pratiche DevOps, platform engineering e automazione. Gira su un singolo host Proxmox in virtualizzazione annidata e simula un sistema di produzione. Gli applicativi (frontend, backend, database) sono un pretesto: l'interesse è l'infrastruttura.

Gli strumenti sono separati per fase del ciclo di vita: Terraform crea le VM, Ansible le configura ed esegue il bootstrap del cluster k3s.

## Punto di partenza: output della fase Terraform

La fase Terraform è conclusa e ha prodotto le macchine virtuali. Ansible parte da questo stato:

- Esistono **3 nodi Kubernetes**, tutti Debian 13, con **IP statici noti** (decisi a mano, non dipendenti dal guest agent).
- Terraform espone un output `ansible_inventory` in formato INI, con hostname e IP. È il punto di partenza dell'inventory di Ansible.
- Una **chiave SSH di servizio** è già stata iniettata nelle VM via cloud-init. La chiave privata è sull'host CachyOS; Ansible si connette con quella.
- La cloud-init nativa ha impostato solo hostname, IP statico e chiave SSH. Tutto il resto è demandato ad Ansible.
- Il **qemu-guest-agent non è installato** sulle VM e nel codice Terraform l'agent è disabilitato. La sua installazione è compito di Ansible.

## Ruolo di Ansible nel progetto

Ansible configura il sistema operativo delle VM e installa k3s. Ansible non crea VM (compito di Terraform) e non gestisce la distribuzione dei componenti e degli applicativi in-cluster.

## Ambiente di esecuzione

- Ansible viene eseguito dall'host CachyOS, dove è già installato.
- L'inventory proviene dall'output di Terraform.
- Tutti i target eseguono Debian 13.

## Cosa deve fare Ansible (scope)

### Tutti i nodi (configurazione comune)

- Hardening di base, gestione utenti e configurazione SSH.
- Installazione del `qemu-guest-agent` (la successiva riattivazione dell'agent lato Proxmox è una piccola modifica Terraform di follow-up, non un compito Ansible).
- Pacchetti comuni, aggiornamenti, timezone e sincronizzazione oraria.

### Nodi Kubernetes (k3s)

- Prerequisiti a livello di sistema operativo per Longhorn: `open-iscsi`, `nfs-common` e i moduli kernel necessari. Nota: Longhorn in sé non viene installato da Ansible, ma questi prerequisiti devono essere presenti sui nodi prima.
- Installazione di k3s in alta disponibilità: tre server con etcd embedded, con inizializzazione del cluster sul primo nodo e join degli altri due.

## Decisioni aperte per la chat Ansible

- **Endpoint HA del control-plane.** Con tre server e senza load balancer, l'API server non ha un indirizzo stabile unico. Raccomandazione: kube-vip, leggero e standard con k3s, che fornisce un IP virtuale. In alternativa si punta a un singolo nodo, perdendo l'alta disponibilità dell'endpoint. Se si sceglie kube-vip, la sua configurazione rientra nello scope Ansible (tipicamente un manifest collocato durante il setup di k3s).
- **Metodo di installazione di k3s**: script ufficiale invocato da Ansible, oppure una collection/role della community.

## Vincoli da rispettare

- Mantenere la distribuzione uniforme (Debian 13) su tutte le VM, così da consentire ruoli omogenei.
- Budget di RAM (circa 12 GB su 14-15 disponibili): non introdurre componenti pesanti senza un nuovo controllo.
- Nota ereditata dalla fase Terraform, rilevante solo lato Proxmox: i ruoli non usano il privilegio `VM.Monitor`, rimosso in PVE 9. Quando si riattiverà il guest agent per la lettura degli IP lato Proxmox, si useranno i nuovi privilegi `VM.GuestAgent.*`.

## Posizionamento nel repository

Il codice Ansible risiede nella repository `provisioning`, in una cartella dedicata (ad esempio `ansible/`), separata da `terraform/`. Suggerimento di struttura: ruoli distinti per la configurazione comune e per i nodi k3s; inventory derivato dall'output di Terraform; variabili di gruppo per i parametri.
