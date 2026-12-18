# Proxmox VE 9 + Terraform + Ansible

**Doel:** automatisch een Ubuntu Server-VM aanmaken op Proxmox VE 9 met
Terraform en die VM daarna configureren met Ansible vanaf een aparte
Linux Control Node.

Deze handleiding gebruikt:

-   Proxmox VE 9.x
-   `local-lvm` als VM-disk storage
-   `vmbr0` als netwerkbridge
-   DHCP voor het VM-IP-adres
-   Ubuntu Server 24.04 Cloud Image als Cloud-init-template
-   Terraform met de `bpg/proxmox` provider
-   Ansible via SSH vanaf een aparte Linux-machine

> Vervang voorbeeld-IP's, node-namen, gebruikersnamen en SSH-paden door
> de waarden uit jouw omgeving. Voer de commando's eerst uit in een
> testomgeving.

------------------------------------------------------------------------

## 1. Architectuur en workflow

1.  Terraform maakt via de Proxmox API een clone van een
    Cloud-init-template.
2.  Cloud-init stelt de gebruiker `ansible` en diens publieke
    SSH-sleutel in.
3.  De VM start en vraagt via DHCP een IP-adres aan.
4.  De QEMU Guest Agent rapporteert het IP-adres aan Proxmox.
5.  Terraform geeft het IP-adres als output terug.
6.  Een deploy-script maakt een Ansible-inventory en voert het playbook
    uit.
7.  Ansible configureert de VM via SSH.

De Proxmox API wordt gebruikt voor provisioning; SSH wordt gebruikt voor
configuratie. Ansible hoeft niet op Proxmox zelf geïnstalleerd te
worden.

## 2. Voorbeeldwaarden

  Onderdeel              Voorbeeld
  ---------------------- ------------------------------
  Proxmox API            `https://10.20.x.x:8006/`
  Proxmox node           `pve1`
  Ansible Control Node   `10.20.x.x`
  Storage                `local-lvm`
  Network bridge         `vmbr0`
  Template VMID          `9000`
  Nieuwe VMID            `101`
  VM-naam                `ubuntu-web01`
  Gast-OS                Ubuntu Server 24.04
  Gastgebruiker          `ansible`
  Netwerk                DHCP

Controleer de echte node-naam en storage-ID in de Proxmox-webinterface.
`local-lvm` moet beschikbaar zijn op de node waarop de VM wordt
aangemaakt.

------------------------------------------------------------------------

## 3. Proxmox voorbereiden

### 3.1 Controleer node, storage en bridge

Op de Proxmox-node:

``` bash
pvesh get /nodes
pvesm status
ip link show vmbr0
```

Controleer dat `local-lvm` geschikt is voor VM-disks en dat `vmbr0`
verbonden is met het netwerk waaruit de Control Node de VM via SSH kan
bereiken.

### 3.2 Maak een Ubuntu 24.04 Cloud-init-template

Onderstaand voorbeeld maakt template VMID `9000`. Voer dit uit op de
Proxmox-node. Controleer eerst of VMID 9000 nog niet in gebruik is.

``` bash
cd /var/lib/vz/template/iso
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img

qm create 9000 \
  --name ubuntu-2404-cloudinit \
  --memory 2048 \
  --cores 2 \
  --net0 virtio,bridge=vmbr0

qm importdisk 9000 noble-server-cloudimg-amd64.img local-lvm

qm set 9000 \
  --scsihw virtio-scsi-pci \
  --scsi0 local-lvm:vm-9000-disk-0

qm set 9000 \
  --ide2 local-lvm:cloudinit \
  --boot order=scsi0 \
  --serial0 socket \
  --vga serial0 \
  --agent enabled=1

qm template 9000
```

**Belangrijke template-opmerking:** de Ubuntu cloud image moet
`cloud-init` en `qemu-guest-agent` bevatten. Controleer dit door eerst
een tijdelijke VM uit de image te starten. Als de guest agent niet
aanwezig is, installeer die in de image/VM, schakel de service in en
maak daarna de template opnieuw. Een guest agent is nodig voor de
automatische IP-detectie via Proxmox.

Bijvoorbeeld in een tijdelijke VM:

``` bash
sudo apt update
sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
```

Voor je de tijdelijke VM als template vastlegt, maak je
cloud-init-status schoon en zet je de VM uit:

``` bash
sudo cloud-init clean
sudo poweroff
```

Controleer op Proxmox dat de template een Cloud-init-drive en een
netwerkdevice op `vmbr0` heeft.

------------------------------------------------------------------------

## 4. Proxmox API-token

Maak een aparte gebruiker voor Terraform. De precieze ACL's hangen af
van je template-, storage- en VM-indeling. Begin met een beperkte rol en
voeg alleen ontbrekende rechten toe wanneer de API een concrete
permissiefout meldt.

Voorbeeld van een rol voor gangbare VM clone-, configuratie-,
guest-agent- en storage-operaties:

``` bash
pveum user add terraform@pve

pveum role add TerraformRole -privs \
"VM.Allocate VM.Audit VM.Clone VM.Config.CPU VM.Config.Disk VM.Config.Memory VM.Config.Network VM.Config.Options VM.Config.Cloudinit VM.PowerMgmt VM.GuestAgent.Audit Datastore.AllocateSpace Datastore.Audit"

pveum aclmod / -user terraform@pve -role TerraformRole
```

Maak vervolgens een API-token:

``` bash
pveum user token add terraform@pve provider --privsep=0
```

Bewaar de volledige token-ID en secret veilig. Het token wordt doorgaans
getoond in deze vorm:

``` text
terraform@pve!provider=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

> De bovenstaande ACL is een startpunt, geen universeel minimaal
> rechtenprofiel. Beperk de ACL in productie tot de juiste pool, node,
> template en storage. Als je token `privsep=1` gebruikt, moet je ook de
> token-ACL's correct instellen.

Test vanaf de Ansible Control Node:

``` bash
export TF_VAR_proxmox_api_token='terraform@pve!provider=JOUW-SECRET'

curl -k \
  -H "Authorization: PVEAPIToken=$TF_VAR_proxmox_api_token" \
  https://10.20.x.x:8006/api2/json/version
```

Bij een self-signed TLS-certificaat is `-k` alleen geschikt voor een
tijdelijke test. Gebruik bij voorkeur een vertrouwd certificaat en
schakel TLS-verificatie in.

------------------------------------------------------------------------

## 5. Ansible Control Node voorbereiden

Voorbeelden hieronder zijn voor Ubuntu/Debian.

### 5.1 Installeer tools

``` bash
sudo apt update
sudo apt install -y ansible openssh-client curl wget gnupg software-properties-common
```

Installeer Terraform via de officiële HashiCorp APT-repository:

``` bash
wget -O- https://apt.releases.hashicorp.com/gpg \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg >/dev/null

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo "$VERSION_CODENAME") main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update
sudo apt install -y terraform
```

Controleer:

``` bash
terraform version
ansible --version
```

### 5.2 Maak een SSH-sleutel

Voer dit uit als de gebruiker die de deployment zal uitvoeren:

``` bash
ssh-keygen -t ed25519 -C "ansible-proxmox" \
  -f "$HOME/.ssh/id_ed25519"
```

Gebruik een passphrase als dat in jouw automatisering past. De publieke
sleutel wordt aan Cloud-init doorgegeven. De private sleutel blijft op
de Control Node en mag nooit naar Proxmox of de VM gekopieerd worden.

``` bash
cat "$HOME/.ssh/id_ed25519.pub"
```

### 5.3 Projectstructuur

``` bash
mkdir -p ~/proxmox-automation/{terraform,ansible,scripts}
cd ~/proxmox-automation
```

Verwachte structuur:

``` text
proxmox-automation/
├── .gitignore
├── terraform/
│   ├── versions.tf
│   ├── variables.tf
│   ├── main.tf
│   ├── outputs.tf
│   └── terraform.tfvars
├── ansible/
│   └── setup.yml
└── scripts/
    └── deploy.sh
```

------------------------------------------------------------------------

## 6. Terraform-configuratie

Deze configuratie gebruikt de `bpg/proxmox` provider. De versie
hieronder is vastgezet op een 0.x-release om onverwachte major-updates
te vermijden. Controleer de actuele providerrelease en compatibiliteit
in de officiële providerdocumentatie voordat je een productieomgeving
bouwt.

### 6.1 `terraform/versions.tf`

``` hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    proxmox = {
      source  = "bpg/proxmox"
      version = "~> 0.123"
    }
  }
}

provider "proxmox" {
  endpoint  = var.proxmox_endpoint
  api_token = var.proxmox_api_token

  # Alleen voor een testomgeving met self-signed TLS.
  # Gebruik in productie een vertrouwd certificaat en false.
  insecure = var.proxmox_insecure
}
```

### 6.2 `terraform/variables.tf`

``` hcl
variable "proxmox_endpoint" {
  description = "Proxmox API endpoint, inclusief trailing slash"
  type        = string
}

variable "proxmox_api_token" {
  description = "Proxmox API token ID en secret"
  type        = string
  sensitive   = true
}

variable "proxmox_insecure" {
  description = "TLS-certificaatcontrole uitschakelen; alleen voor test"
  type        = bool
  default     = false
}

variable "proxmox_node" {
  description = "Naam van de Proxmox-node"
  type        = string
}

variable "vm_name" {
  description = "Naam van de VM"
  type        = string
}

variable "vm_id" {
  description = "Uniek VMID"
  type        = number
}

variable "template_id" {
  description = "VMID van de Cloud-init-template"
  type        = number
}

variable "ssh_public_key_path" {
  description = "Absoluut pad naar de publieke SSH-sleutel"
  type        = string
}

variable "vm_cores" {
  type    = number
  default = 2
}

variable "vm_memory_mb" {
  type    = number
  default = 2048
}
```

### 6.3 `terraform/main.tf`

``` hcl
resource "proxmox_virtual_environment_vm" "ubuntu_vm" {
  name      = var.vm_name
  vm_id     = var.vm_id
  node_name = var.proxmox_node

  started = true
  on_boot = true

  clone {
    vm_id = var.template_id
    full  = true
  }

  agent {
    enabled = true
  }

  cpu {
    cores = var.vm_cores
    type  = "x86-64-v2-AES"
  }

  memory {
    dedicated = var.vm_memory_mb
  }

  initialization {
    ip_config {
      ipv4 {
        address = "dhcp"
      }
    }

    user_account {
      username = "ansible"
      keys = [
        trimspace(file(var.ssh_public_key_path))
      ]
    }
  }

  network_device {
    bridge = "vmbr0"
    model  = "virtio"
  }

  operating_system {
    type = "l26"
  }

  # Optioneel: plaats de VM op de gewenste Proxmox-pool.
  # pool_id = "production"
}
```

`full = true` vraagt een volledige clone aan. Dat voorkomt
afhankelijkheid van een linked clone, maar verbruikt meer storage.
`local-lvm` is de storage waarop de template-disk staat; de clone
gebruikt de storage-instellingen van de template/provider. Controleer na
de eerste deployment dat de VM-disk daadwerkelijk op `local-lvm` staat.
Als je template of providerconfiguratie expliciet een disk-clone
override vereist, configureer die volgens de versie van de provider die
je installeert.

### 6.4 `terraform/outputs.tf`

``` hcl
output "vm_name" {
  description = "Naam van de aangemaakte VM"
  value       = proxmox_virtual_environment_vm.ubuntu_vm.name
}

output "vm_ipv4_address" {
  description = "IPv4-adres dat door de QEMU Guest Agent wordt gerapporteerd"
  value       = try(
    one(flatten(proxmox_virtual_environment_vm.ubuntu_vm.ipv4_addresses)),
    null
  )
}
```

De guest agent moet draaien en een IP-adres rapporteren. Het IP kan
tijdens de eerste boot nog niet beschikbaar zijn; het deploy-script
hieronder wacht daarom op de output.

### 6.5 `terraform/terraform.tfvars`

``` hcl
proxmox_endpoint      = "https://10.20.x.x:8006/"
proxmox_node          = "pve1"

vm_name               = "ubuntu-web01"
vm_id                 = 101
template_id           = 9000

ssh_public_key_path   = "/home/ubuntu/.ssh/id_ed25519.pub"

vm_cores              = 2
vm_memory_mb          = 2048

# Alleen true bij een self-signed certificaat in een testomgeving.
proxmox_insecure      = true
```

Vervang `/home/ubuntu` door de werkelijke home-directory van de
deployment-gebruiker. Zet het API-token niet in `terraform.tfvars`.

### 6.6 `.gitignore`

Plaats dit in de projectroot:

``` gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
terraform.tfvars
crash.log
ansible/inventory.ini
```

Terraform state kan gevoelige gegevens bevatten. Commit die nooit naar
een publieke repository.

------------------------------------------------------------------------

## 7. Ansible-playbook

### `ansible/setup.yml`

``` yaml
---
- name: Configure Ubuntu VM on Proxmox
  hosts: webservers
  become: true
  gather_facts: false

  tasks:
    - name: Wait until SSH is available
      ansible.builtin.wait_for_connection:
        delay: 5
        sleep: 5
        timeout: 600

    - name: Gather system facts
      ansible.builtin.setup:

    - name: Update apt cache
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600

    - name: Install packages
      ansible.builtin.apt:
        name:
          - nginx
          - curl
          - git
          - htop
          - vim
        state: present

    - name: Ensure Nginx is enabled and running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Install a test homepage
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: "0644"
        content: |
          <!doctype html>
          <html>
            <head><title>Proxmox Automation</title></head>
            <body>
              <h1>VM successfully configured!</h1>
              <p>Provisioned by Terraform and configured by Ansible.</p>
            </body>
          </html>
```

------------------------------------------------------------------------

## 8. Deploy-script: Terraform gevolgd door Ansible

Het script hieronder:

-   controleert of het API-token gezet is;
-   initialiseert Terraform;
-   maakt de VM aan;
-   wacht tot de VM een IPv4-adres rapporteert;
-   genereert de inventory;
-   wacht op SSH en voert het Ansible-playbook uit.

### `scripts/deploy.sh`

``` bash
#!/usr/bin/env bash
set -Eeuo pipefail

PROJECT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
TF_DIR="$PROJECT_DIR/terraform"
ANSIBLE_DIR="$PROJECT_DIR/ansible"

SSH_PRIVATE_KEY="${SSH_PRIVATE_KEY:-$HOME/.ssh/id_ed25519}"
SSH_PUBLIC_KEY="${SSH_PUBLIC_KEY:-$SSH_PRIVATE_KEY.pub}"

: "${TF_VAR_proxmox_api_token:?Stel TF_VAR_proxmox_api_token in}"

if [[ ! -f "$SSH_PRIVATE_KEY" ]]; then
  echo "SSH private key niet gevonden: $SSH_PRIVATE_KEY" >&2
  exit 1
fi

if [[ ! -f "$SSH_PUBLIC_KEY" ]]; then
  echo "SSH public key niet gevonden: $SSH_PUBLIC_KEY" >&2
  exit 1
fi

export TF_VAR_ssh_public_key_path="$SSH_PUBLIC_KEY"

echo "[1/6] Terraform initialiseren"
terraform -chdir="$TF_DIR" init

echo "[2/6] Terraform valideren"
terraform -chdir="$TF_DIR" validate

echo "[3/6] VM aanmaken op Proxmox"
terraform -chdir="$TF_DIR" apply -auto-approve

echo "[4/6] Wachten op DHCP-IP via QEMU Guest Agent"
VM_IP=""

for attempt in $(seq 1 30); do
  VM_IP="$(terraform -chdir="$TF_DIR" output -raw vm_ipv4_address 2>/dev/null || true)"

  if [[ -n "$VM_IP" && "$VM_IP" != "null" ]]; then
    break
  fi

  echo "Nog geen IP-adres beschikbaar ($attempt/30)..."
  sleep 10
done

if [[ -z "$VM_IP" || "$VM_IP" == "null" ]]; then
  echo "Geen IPv4-adres ontvangen. Controleer DHCP en QEMU Guest Agent." >&2
  exit 1
fi

echo "VM IP: $VM_IP"

echo "[5/6] Ansible-inventory genereren"
cat > "$ANSIBLE_DIR/inventory.ini" <<EOF
[webservers]
$VM_IP ansible_user=ansible ansible_ssh_private_key_file=$SSH_PRIVATE_KEY ansible_python_interpreter=/usr/bin/python3 ansible_ssh_common_args='-o StrictHostKeyChecking=accept-new'
EOF

echo "[6/6] Ansible uitvoeren"
ansible-playbook \
  -i "$ANSIBLE_DIR/inventory.ini" \
  "$ANSIBLE_DIR/setup.yml"

echo
echo "Deployment voltooid."
echo "VM IP: $VM_IP"
echo "Website: http://$VM_IP"
```

Maak het script uitvoerbaar:

``` bash
chmod +x scripts/deploy.sh
```

`StrictHostKeyChecking=accept-new` accepteert een nieuwe host key
automatisch, maar weigert gewijzigde host keys. Voor strengere
productiebeveiliging beheer je `known_hosts` vooraf via een vertrouwd
kanaal.

------------------------------------------------------------------------

## 9. Deployment uitvoeren

Ga naar de projectroot:

``` bash
cd ~/proxmox-automation
```

Stel het API-token in de huidige shell in:

``` bash
export TF_VAR_proxmox_api_token='terraform@pve!provider=JOUW-SECRET'
```

Voer de deployment uit:

``` bash
./scripts/deploy.sh
```

Terraform vraagt mogelijk om bevestiging als je `-auto-approve`
verwijdert. In productie is het verstandig eerst een plan te bekijken:

``` bash
terraform -chdir=terraform plan
```

Na succesvolle uitvoering is de webserver bereikbaar op:

``` text
http://<VM-IP>
```

------------------------------------------------------------------------

## 10. Validatie en troubleshooting

### Controleer Proxmox API

``` bash
curl -k \
  -H "Authorization: PVEAPIToken=$TF_VAR_proxmox_api_token" \
  https://10.20.x.x:8006/api2/json/version
```

### Controleer QEMU Guest Agent

Op Proxmox:

``` bash
qm agent 101 ping
qm agent 101 network-get-interfaces
```

Als de agent niet reageert, controleer dan of de agent in de VM
geïnstalleerd en gestart is en of de VM-hardwareoptie `agent: 1`
aanstaat.

### Controleer SSH vanaf de Control Node

``` bash
ssh -i ~/.ssh/id_ed25519 ansible@<VM-IP>
```

### Test Ansible

``` bash
ansible -i ansible/inventory.ini webservers -m ping
```

Verwacht:

``` text
<VM-IP> | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

### Voer het playbook opnieuw uit

``` bash
ansible-playbook \
  -i ansible/inventory.ini \
  ansible/setup.yml
```

### Veelvoorkomende problemen

  -----------------------------------------------------------------------
  Probleem                            Mogelijke oorzaak en controle
  ----------------------------------- -----------------------------------
  API 401/403                         Token-ID/secret of ACL's zijn
                                      onjuist.

  Clone mislukt                       Controleer template-ACL, node en
                                      storage.

  Disk/storage-fout                   Controleer of `local-lvm` bestaat
                                      en voldoende ruimte heeft.

  Geen IP-output                      DHCP, bridge, Cloud-init of QEMU
                                      Guest Agent controleren.

  SSH timeout                         Routing, firewall, DHCP en
                                      SSH-service controleren.

  Permission denied (publickey)       Controleer of Cloud-init de juiste
                                      publieke sleutel heeft toegevoegd.

  Ansible Python-fout                 Controleer of Python 3 op de guest
                                      geïnstalleerd is.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 11. VM verwijderen

Terraform beheert de levenscyclus van de VM. Verwijder een door
Terraform beheerde VM via:

``` bash
terraform -chdir=terraform destroy
```

> Dit verwijdert de resources die door deze Terraform-configuratie
> beheerd worden. Controleer altijd eerst het plan en de VMID. Verwijder
> de template niet als je die voor andere VM's gebruikt.

------------------------------------------------------------------------

## 12. Aanbevelingen voor productie

1.  Gebruik een vertrouwd TLS-certificaat voor de Proxmox API en zet
    `proxmox_insecure = false`.
2.  Beperk API-tokenrechten tot de benodigde resources.
3.  Bewaar tokens in een secret manager of CI/CD secret store, niet in
    Git of scripts.
4.  Gebruik een remote Terraform backend met locking en toegangscontrole
    als meerdere beheerders samenwerken.
5.  Beheer SSH host keys op een betrouwbare manier.
6.  Gebruik aparte Terraform-configuraties of modules voor verschillende
    VM-rollen.
7.  Pin provider-versies en test upgrades vooraf.
8.  Voeg firewallregels en netwerksegmentatie toe zodat alleen de
    Control Node SSH naar de VM's kan openen.
9.  Gebruik Ansible roles voor herbruikbare configuraties zoals Docker,
    Nginx en monitoring.

------------------------------------------------------------------------

## 13. Bronnen

-   Proxmox VE-documentatie: https://pve.proxmox.com/pve-docs/
-   Proxmox Cloud-init:
    https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_cloud_init
-   Proxmox API-tokenbeheer:
    https://pve.proxmox.com/pve-docs/pveum.1.html
-   Terraform Proxmox provider (`bpg/proxmox`):
    https://registry.terraform.io/providers/bpg/proxmox/latest/docs
-   HashiCorp Terraform installatie:
    https://developer.hashicorp.com/terraform/install
-   Ansible-documentatie: https://docs.ansible.com/
