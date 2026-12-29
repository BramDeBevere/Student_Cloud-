# StudentenCloud – Network Experience

## Over het project

StudentenCloud is een project ontwikkeld voor het vak
Network Experience binnen de opleiding Elektronica-ICT
aan VIVES.

Het doel van dit project is het automatiseren van het
aanmaken, beheren en configureren van virtuele machines
binnen een Proxmox-omgeving.

Hiervoor worden twee technologieën gebruikt:

- OpenTofu voor Infrastructure as Code (IaC).
- Ansible voor Configuration Management.

Beide onderdelen zijn afzonderlijk ontwikkeld met als
oorspronkelijke doelstelling ze samen te brengen tot
één geautomatiseerde infrastructuuromgeving.

## Projectonderdelen

### OpenTofu – Infrastructure Management

OpenTofu is een opensourcealternatief voor Terraform
waarmee infrastructuur via configuratiebestanden
kan worden beheerd.

Voor dit onderdeel werd een eigen WebUI ontwikkeld
waarmee virtuele machines op Proxmox beheerd kunnen
worden zonder handmatig configuratiebestanden
te moeten aanpassen.

Functionaliteiten:

- Virtuele machines aanmaken, aanpassen en verwijderen.
- Virtuele machines starten, stoppen en herstarten.
- CPU, RAM, opslag en netwerk configureren.
- ISO-bestanden en Cloud Images selecteren.
- Cloud-init configureren.
- Gebruikersnamen, wachtwoorden en SSH instellen.
- Grafische desktopomgevingen installeren.
- Automatische synchronisatie met GitHub.
- Live OpenTofu-logs bekijken.
- Beveiligde communicatie via TLS.
- Automatisch starten van de services via systemd.

De volledige broncode, installatiehandleiding,
herstelhandleiding en screenshots zijn beschikbaar
in een afzonderlijke repository:

**[Network Experience – OpenTofu VM Manager](https://github.com/KevinBakeland/NetworkExperience-OpentofuVM)**

### Ansible – Configuration Management

Ansible wordt gebruikt om bestaande virtuele machines
automatisch te configureren.

Via Ansible-playbooks kunnen configuraties en
software-installaties centraal worden beheerd,
zonder iedere virtuele machine afzonderlijk
handmatig te configureren.

Deze repository bevat playbooks en documentatie
voor onder andere:

- Verbindingen met Ansible-clients controleren.
- Software installeren.
- Network Fundamentals.
- Network Security.
- Networking Services.
- Network Automation.
- Advanced Networking.

### Semaphore – Ansible WebUI

Semaphore biedt een grafische interface voor
het beheren en uitvoeren van Ansible-playbooks.

Hierdoor kunnen configuratietaken via een
webinterface worden uitgevoerd.

De installatie- en configuratiedocumentatie
voor Semaphore bevindt zich in de map
[Ansible/webui](Ansible/webui).

## Beoogde architectuur

```mermaid
flowchart TD
    A[Beheerder] --> B[OpenTofu WebUI]
    B --> C[GitHub]
    C --> D[OpenTofu]
    D --> E[Proxmox]
    E --> F[Virtuele machines]

    A --> G[Semaphore WebUI]
    G --> H[Ansible]
    H -->|SSH| F
```

OpenTofu staat in voor het beheer van de
infrastructuur, terwijl Ansible instaat voor
de configuratie van de besturingssystemen
en software binnen de virtuele machines.

De twee onderdelen zijn afzonderlijk uitgewerkt.
De bovenstaande architectuur beschrijft de
oorspronkelijk beoogde samenwerking; Voor nu is er geen
volledig geïntegreerde automatische workflow.

## Gebruikte technologieën

| Technologie | Doel |
|---|---|
| Proxmox VE | Virtualisatieplatform |
| OpenTofu | Infrastructure as Code |
| Ansible | Configuration Management |
| Semaphore | Grafische interface voor Ansible |
| GitHub | Versiebeheer en automatisering |
| Docker | Containeromgeving voor OpenTofu |
| Python | Backend van de OpenTofu WebUI |
| Flask | Webframework |
| Cloud-init | Initiële VM-configuratie |
| SSH | Beheer op afstand |
| YAML | Ansible-playbooks en configuratie |
| HCL | Infrastructure as Code |
| JSON | VM-configuraties |
| systemd | Automatische uitvoering van services |

## Repositorystructuur

```text
Student_Cloud-/
├── Ansible/
│   ├── Ansible standalone/
│   ├── webui/
│   ├── example-inventory.ini
│   ├── encountered_issues.md
│   └── proxmox-terraform-ansible-documentatie.md
├── playbooks/
│   ├── common/
│   ├── htop.yml
│   └── ping-ansible.yml
├── LICENSE
└── README.md
```

## Installatie en documentatie

### OpenTofu

- [OpenTofu-project](https://github.com/KevinBakeland/NetworkExperience-OpentofuVM)
- [Installatiehandleiding](https://github.com/KevinBakeland/NetworkExperience-OpentofuVM/blob/main/docs/installation.md)
- [Back-up en herstel](https://github.com/KevinBakeland/NetworkExperience-OpentofuVM/blob/main/docs/recovery.md)

### Ansible

- [Ansible-installatie en clients](Ansible/Ansible%20standalone/ansible_control_node_and_clients.md)
- [Ansible Playbooks Guide](Ansible/Ansible%20standalone/ansible_playbooks_guide.md)
- [Voorbeeldinventory](Ansible/example-inventory.ini)
- [Playbooks](playbooks/)
- [Ondervonden problemen](Ansible/encountered_issues.md)

### Semaphore

- [Installatiedocumentatie](Ansible/webui/semaphore_installatie_documentatie.md)
- [Configuratiehandleiding](Ansible/webui/semaphore_setup_stappenplan.md)

## Projectdoelstellingen

- Handmatige configuratie verminderen.
- Infrastructuur reproduceerbaar maken.
- Virtuele machines centraal beheren.
- Software-installaties automatiseren.
- Opensourcetechnologieën gebruiken.
- Kennis opbouwen rond Infrastructure as Code,
  Configuration Management en virtualisatie.

## Projectteam

Ontwikkeld voor Network Experience aan VIVES.

- [Kevin Bakeland](https://github.com/KevinBakeland)
- [Bram De Bevere](https://github.com/BramDeBevere)
- [Miel Villyn](https://github.com/Miel-VIllyn)

## Licentie

Deze repository wordt verspreid onder de MIT-licentie.
Zie [LICENSE](LICENSE) voor meer informatie.
