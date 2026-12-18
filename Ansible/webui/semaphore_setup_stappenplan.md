# Semaphore UI – Setup-stappenplan

Dit bestand beschrijft de praktische installatie en configuratie van Semaphore op de bestaande Ansible control node.

## 1. Omgeving

| Onderdeel            | Waarde                               |
| -------------------- | ------------------------------------ |
| Control node         | `Ansible-PlayBook-1`                 |
| Client 1             | `Ansible-PlayBook-2` (`client-1`)    |
| Client 2             | `Ansible-PlayBook-3` (`client-2`)    |
| Linux-gebruiker      | `[user]`                             |
| Ansible-map          | `/home/[user]/ansible`               |
| Ansible-playbook-map | `/home/[user]/ansible/playbooks`     |
| Semaphore-map        | `/home/[user]/semaphore`             |
| Configuratie         | `/home/[user]/semaphore/config.json` |
| Webpoort             | TCP `3000`                           |
| Database voor lab    | SQLite                               |

Vervang voorbeeld-IP-adressen door de echte adressen.

## 2. Controleer benodigdheden

Voer uit op de control node:

```bash
ansible --version
ansible-playbook --version
git --version
semaphore version
```

Als Git ontbreekt:

```bash
sudo apt update
sudo apt install git -y
```

## 3. Installeer Semaphore indien nodig

Controleer de actuele release en download het passende Ubuntu/Debian AMD64-pakket vanaf:

https://github.com/semaphoreui/semaphore/releases

Voorbeeld (vervang de placeholder door de officiële downloadlink en juiste bestandsnaam):

```bash
wget <OFFICIELE-DEB-DOWNLOADLINK>
sudo apt install ./semaphore_<VERSIE>_linux_amd64.deb
```

Je kan ook dit doen:

```bash
wget <OFFICIELE-DEB-DOWNLOADLINK>
sudo apt install ./semaphore_*_linux_amd64.deb
```

**Als Semaphore al geïnstalleerd is, sla deze stap over.**

## 4. Maak configuratiemap en back-up

```bash
mkdir -p /home/$USER/semaphore
cd /home/$USER/semaphore

if [ -f config.json ]; then
  cp -a config.json "config.json.backup.$(date +%Y%m%d-%H%M%S)"
fi
```

Als er al Semaphore-data bestaat, maak ook eerst een consistente databaseback-up. Voer setup niet opnieuw uit op een bestaande installatie zonder back-up.

## 5. Start de setupwizard en kies SQLite

```bash
cd /home/$USER/semaphore
semaphore setup --config ./config.json
```

Kies tijdens de wizard:

- Database: `SQLite`
- Databasebestand: bijvoorbeeld `/home/[user]/semaphore/semaphore.sqlite`, of de door de wizard voorgestelde schrijfbare locatie
- Administratorlogin: [eigen beheerlogin]
- Administratorwachtwoord: [uniek en sterk]
- Overige naam/e-mailgegevens: [eigen waarden]
- Webpoort: `3000` indien hiernaar gevraagd
- Playbookpad: `/home/[user]/ansible/playbooks` indien hiernaar gevraagd

De vragen kunnen per Semaphore-versie verschillen. Kies SQLite expliciet.

Beveilig en valideer de configuratie:

```bash
chmod 600 /home/$USER/semaphore/config.json
python3 -m json.tool /home/$USER/semaphore/config.json
```

## 6. Start en test Semaphore

```bash
cd /home/$USER/semaphore
semaphore server --config ./config.json
```

Laat dit proces draaien tijdens de test. Controleer in een tweede terminal:

```bash
ss -lntp | grep 3000
```

Open in de browser:

```text
http://<IP-ADRES-ANSIBLE-CONTROL-NODE>:3000
```

Meld je aan met het administratoraccount uit de setupwizard.

**Stop de handmatige server met `Ctrl+C` wanneer nodig.**

## 7. Beperk toegang met UFW

Op de Semaphore-server, met het IP-adres van de beheercomputer:

```bash
sudo ufw allow from <IP-BEHEERCOMPUTER> to any port 3000 proto tcp
sudo ufw status numbered
```

Gebruik geen algemene `ufw allow 3000`-regel als alleen één beheercomputer toegang mag krijgen.

Op beide managed nodes moet SSH vanaf de control node zijn toegestaan:

```bash
sudo ufw allow from <IP-ANSIBLE-CONTROL-NODE> to any port 22 proto tcp
```

Test eerst een nieuwe verbinding voordat je bestaande, ruimere regels verwijdert. Houd een bestaande SSH-sessie open.

## 8. Controleer de Ansible-inventory

Op de control node:

```bash
cd /home/$USER/ansible
```

Voorbeeld `inventory.ini`:

```ini
[linux_clients]
client-1 ansible_host=<IP-CLIENT-1>
client-2 ansible_host=<IP-CLIENT-2>

[linux_clients:vars]
ansible_user=ansible
```

Test de verbinding:

```bash
ansible all -i inventory.ini -m ping
ansible all -i inventory.ini -m command -a "hostname"
```

Ga pas verder wanneer beide clients succesvol reageren.

## 9. Maak een test-playbook

```bash
cd /home/$USER/ansible/playbooks
nano semaphore-test.yml
```

Inhoud:

```yaml
---
- name: Test Semaphore en Ansible-clients
  hosts: [naam van de ansible hosts groep]
  gather_facts: true

  tasks:
    - name: Test Ansible-connectiviteit
      ansible.builtin.ping:

    - name: Toon hostnaam
      ansible.builtin.debug:
        msg: "Verbonden met {{ inventory_hostname }} ({{ ansible_hostname }})"
```

Test rechtstreeks:

```bash
ansible-playbook -i inventory.ini semaphore-test.yml
```

## 10. Commit en push naar Git

Semaphore gebruikt een repository om playbooks en bestanden op te halen. Een Git-remote is aanbevolen.

```bash
cd /home/$USER/ansible
git init -b main
git add inventory.ini semaphore-test.yml
git config --global user.name "Ansible Administrator"
git config --global user.email "admin@example.com"
git commit -m "Initial Ansible lab playbooks"
```

Voeg de URL van jouw Git-repository toe en push:

```bash
git remote add origin <GIT-REPOSITORY-URL>
git push -u origin main
```

Gebruik een private repository indien nodig. Commit nooit wachtwoorden, private SSH-sleutels of databasebestanden.

> Het is aangeraden om voor github een ssh key te maken en deze toe te voegen aan Semaphore.

```bash
cd ~/ansible/
ssh-keygen -t ed25519 -C "semaphore-github" -f semaphore_github
```

## 11. Configureer Semaphore via de browser

Meld je aan en maak een project:

- Projectnaam: `Ansible Infrastructure`

### Repository

1. Open **Repositories** → **New Repository**.
2. Vul de Git-repository-URL in.
3. Branch: `main`.
4. Selecteer de juiste Git-credential als de repository privé is.
5. Sla op.

### SSH Key Store

1. Open **Key Store** → **New Key**.
2. Naam: `Ansible SSH`.
3. Type: **SSH Key**.
4. Gebruikersnaam: `ansible`.
5. Plak de private SSH-key die overeenkomt met de publieke key op de clients.
6. Vul eventueel de passphrase in en sla op.

### Inventory

1. Open **Inventory** → **New Inventory**.
2. Kies een Ansible-inventory van het type **File** (de ansible inventory kan ook in de webui worden meegegeven, maar het is gemakkelijker voor de inventory in github te houden voor in het geval het opnieuw moet worden opgezet).
3. Naam: `Linux Clients`.
4. Pad: `inventory.ini` (relatief aan de repository als die daar staat).
5. Koppel `Ansible SSH` als [User] Credentials.
6. Sla op.

### Task Template

1. Open **Task Templates** → **New Template** → **Ansible Playbook**.
2. Naam: `Test Linux Clients`.
3. Repository: de gekoppelde repository.
4. Playbook: `semaphore-test.yml`.
5. Inventory: `Linux Clients`.
6. Sla op.

## 12. Voer de eerste taak uit

1. Open `Test Linux Clients`.
2. Klik op **Run**.
3. Bekijk de taaklogs.
4. Controleer dat `client-1` en `client-2` succesvol reageren.

Verwacht resultaat: de ping-taak slaagt voor beide clients en de debug-taak toont de hostnamen `Ansible-PlayBook-2` en `Ansible-PlayBook-3`.

## 13. Voeg een gebruiker toe (optioneel)

Bekijk de CLI-opties:

```bash
semaphore [user]s --help
semaphore [user]s add --help
```

Voorbeeld gewone gebruiker:

```bash
semaphore [user]s add \
  --login operator \
  --name "Ansible Operator" \
  --email operator@example.com \
  --password '<TIJDELIJK-STERK-WACHTWOORD>'
```

Voorbeeld administrator:

```bash
semaphore [user]s add \
  --admin \
  --login admin2 \
  --name "Tweede Administrator" \
  --email admin2@example.com \
  --password '<TIJDELIJK-STERK-WACHTWOORD>'
```

Een wachtwoord in een commandoregel kan in shell history of procesinformatie terechtkomen. Gebruik geen echt wachtwoord in gedeelde terminals. Na het aanmaken moet je de gebruiker ook aan het gewenste projectteam toevoegen en passende projectrechten geven.

## 14. Optioneel: automatisch starten via systemd

Doe dit pas nadat de handmatige start werkt. Controleer eerst:

```bash
command -v semaphore
```

Maak de service:

```bash
sudo nano /etc/systemd/system/semaphore.service
```

Voorbeeld; pas `ExecStart` aan als `command -v semaphore` een ander pad toont:

```ini
[Unit]
Description=Semaphore UI
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
[User]=[user]
Group=[user]
WorkingDirectory=/home/[user]/semaphore
ExecStart=/usr/bin/semaphore server --config=/home/[user]/semaphore/config.json
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-[user].target
```

Activeer:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now semaphore
sudo systemctl status semaphore
```

Logs bekijken:

```bash
sudo journalctl -u semaphore -f
```

## 15. Eindcontrole

- [ ] Semaphore start zonder databasefout.
- [ ] Webinterface bereikbaar vanaf de toegestane beheercomputer.
- [ ] Firewall beperkt toegang tot TCP 3000.
- [ ] Beide clients reageren op Ansible ping.
- [ ] Git-repository is gekoppeld en bereikbaar.
- [ ] SSH-key is opgeslagen in Semaphore Key Store.
- [ ] Inventory bevat de juiste clientadressen.
- [ ] Test-playbook slaagt op beide clients.
- [ ] Gebruikers hebben alleen de benodigde projectrechten.
- [ ] Database en configuratie hebben een beveiligde back-up.
- [ ] (Optioneel) Semaphore start automatisch na reboot.

## 16. Officiële documentatie

- https://semaphoreui.com/docs/getting-started
- https://semaphoreui.com/docs/admin-guide/configuration/config-file
- https://semaphoreui.com/docs/admin-guide/cli
- https://semaphoreui.com/docs/reference/configuration
- https://docs.ansible.com/

---

**Einde setup-stappenplan**
