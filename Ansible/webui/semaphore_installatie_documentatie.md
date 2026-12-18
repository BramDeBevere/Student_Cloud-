# Semaphore UI -- Installatie- en beheerdocumentatie

**Ansible control node:** `Ansible-PlayBook-1`\
**Managed nodes:** `Ansible-PlayBook-2` (`client-1`) en
`Ansible-PlayBook-3` (`client-2`)\
**Semaphore-configuratie:** `/home/user/semaphore/config.json`\
**Ansible-projectmap:** `/home/user/ansible`\
**Webpoort:** TCP `3000`

> Vervang voorbeeld-IP-adressen en gebruikersnamen door de echte
> waarden. Plaats nooit wachtwoorden, private SSH-sleutels of
> encryptiesleutels in documentatie of Git.

## 1. Doel en werking

Semaphore UI is een webinterface voor het beheren en uitvoeren van
automatisering, waaronder Ansible-playbooks. Semaphore vervangt Ansible
niet: het biedt een grafische interface waarmee taken worden gestart en
waarvan de logs worden bijgehouden.

Mogelijkheden: - projecten en Git-repositories beheren; - inventories en
SSH-credentials beheren; - playbooks via de browser uitvoeren; -
uitvoerlogs en taakgeschiedenis bekijken; - gebruikers toegang geven tot
projecten; - taken plannen.

## 2. Architectuur

``` text
Beheercomputer / browser
        |
        | HTTP(S), TCP 3000
        v
+-----------------------------------+
| Ansible-PlayBook-1                |
| Control node                      |
| Ansible + Semaphore UI + Git     |
| SQLite-database (labconfiguratie) |
+-----------------------------------+
        |
        | SSH, TCP 22
        +---------------------+
        |                     |
        v                     v
+------------------+  +------------------+
| Ansible-PlayBook-2|  | Ansible-PlayBook-3|
| client-1          |  | client-2          |
| SSH + Python 3    |  | SSH + Python 3    |
+------------------+  +------------------+
```

  Machine                Rol
  ---------------------- ----------------------------------
  `Ansible-PlayBook-1`   Control node en Semaphore-server
  `Ansible-PlayBook-2`   Managed node `client-1`
  `Ansible-PlayBook-3`   Managed node `client-2`

Semaphore-taken worden uitgevoerd op de Semaphore-server of een
ingestelde runner. Op die uitvoerende machine moeten Ansible, Git, de
repository en de benodigde credentials beschikbaar zijn.

## 3. Databasekeuze en configuratie

Semaphore ondersteunt SQLite, MySQL en PostgreSQL. Voor een kleine
lokale labomgeving is SQLite eenvoudig. Kies het database-dialect
tijdens de initiële setup. Wisselen van dialect nadat er gegevens zijn
opgeslagen vereist een datamigratie; wijzig niet zomaar alleen de
`dialect`-regel.

Maak de map en start de wizard:

``` bash
mkdir -p /home/user/semaphore
cd /home/user/semaphore
semaphore setup --config ./config.json
```

Kies in de wizard `SQLite` en een databasebestand op een locatie die
schrijfbaar is voor de Linux-gebruiker waarmee Semaphore wordt gestart.
Vul ook het administratoraccount en de overige gevraagde instellingen
in.

Beveilig de configuratie:

``` bash
chmod 600 /home/user/semaphore/config.json
python3 -m json.tool /home/user/semaphore/config.json
```

Voer de setupwizard niet opnieuw uit op een bestaande installatie met
belangrijke data zonder eerst een consistente databaseback-up te maken.

## 4. Semaphore starten en openen

Handmatig starten:

``` bash
cd /home/user/semaphore
semaphore server --config ./config.json
```

Stoppen: `Ctrl+C`.

Open vanaf een toegestane computer:

``` text
http://<IP-ADRES-CONTROL-NODE>:3000
```

Bijvoorbeeld `http://192.168.1.10:3000` als dat het echte IP-adres van
de control node is.

## 5. Firewallbeveiliging

Sta de webinterface alleen toe vanaf de beheercomputer. Voer op de
control node uit:

``` bash
sudo ufw allow from <IP-BEHEERCOMPUTER> to any port 3000 proto tcp
sudo ufw status numbered
```

Verwijder een eventuele algemene poort-3000-regel pas nadat je de
beperkte regel hebt gecontroleerd. Gebruik `sudo ufw status numbered` en
verwijder daarna het juiste regelnummer met
`sudo ufw delete <REGELNUMMER>`.

Op beide clients moet SSH vanaf de control node zijn toegestaan:

``` bash
sudo ufw allow from <IP-CONTROL-NODE> to any port 22 proto tcp
```

Test een nieuwe SSH-verbinding voordat je oude, ruimere regels
verwijdert. Houd een bestaande sessie open om te voorkomen dat je jezelf
buitensluit.

Poort 3000 gebruikt standaard HTTP. Beperk de toegang tot een vertrouwd
netwerk. Gebruik een reverse proxy met HTTPS/TLS als de interface breder
bereikbaar moet zijn.

## 6. Semaphore-project

1.  Meld je aan met het administratoraccount.
2.  Maak een project, bijvoorbeeld `Ansible Infrastructure`.
3.  Open het project.
4.  Voeg repository, inventory, SSH-credentials en task templates toe.

Een project groepeert automatisering, toegangsrechten, resources en
taakgeschiedenis.

## 7. Repository en playbooks

Semaphore gebruikt repositories om playbooks en bijbehorende bestanden
beschikbaar te maken. Een Git-remote is aanbevolen voor een
reproduceerbare workflow.

Voorbeeld projectstructuur:

``` text
ansible/
├── inventory.ini
├── semaphore-test.yml
└── install_apache.yml
```

Voorbeeld test-playbook:

``` yaml
---
- name: Test verbinding met de Ansible-clients
  hosts: all
  gather_facts: true

  tasks:
    - name: Test Ansible-connectiviteit
      ansible.builtin.ping:

    - name: Toon de hostnaam
      ansible.builtin.debug:
        msg: "Verbonden met {{ inventory_hostname }} ({{ ansible_hostname }})"
```

Commit en push playbooks en inventory naar de Git-branch die Semaphore
gebruikt. Voeg geen geheimen of private keys toe aan Git.

## 8. Inventory instellen

Voorbeeld `inventory.ini`:

``` ini
[linux_clients]
client-1 ansible_host=<IP-CLIENT-1>
client-2 ansible_host=<IP-CLIENT-2>

[linux_clients:vars]
ansible_user=ansible
```

In Semaphore: 1. Open **Inventory** en kies **New Inventory**. 2. Kies
een Ansible-inventory van het type **File**. 3. Geef de inventory een
naam, bijvoorbeeld `Linux Clients`. 4. Vul `inventory.ini` in als pad,
relatief aan de gekoppelde repository indien van toepassing. 5. Koppel
de juiste SSH-gebruikerscredential. 6. Sla op.

## 9. SSH-credentials toevoegen

1.  Open **Key Store** en kies **New Key**.
2.  Geef de credential een naam, bijvoorbeeld `Ansible SSH`.
3.  Kies **SSH Key**.
4.  Vul de remote gebruikersnaam in, bijvoorbeeld `ansible`.
5.  Plak de private key inclusief de `BEGIN`- en `END`-regels.
6.  Vul indien nodig de passphrase in en sla op.
7.  Koppel deze credential aan de inventory.

De bijbehorende publieke sleutel moet op de clients in
`~/.ssh/authorized_keys` van de remote gebruiker staan. Deel de private
key niet en commit hem nooit naar Git.

## 10. Task template aanmaken

1.  Open **Task Templates**.
2.  Kies **New Template** → **Ansible Playbook**.
3.  Naam: `Test Linux Clients`.
4.  Selecteer de gekoppelde repository.
5.  Playbookpad: `semaphore-test.yml`.
6.  Inventory: `Linux Clients`.
7.  Sla de template op.
8.  Klik op **Run** en bekijk de taaklogs.

## 11. Gebruikers beheren

Maak voor elke beheerder of operator een eigen account. Gebruik de
webinterface of bekijk de beschikbare CLI-opties:

``` bash
semaphore users --help
semaphore users add --help
```

Voorbeeld gewone gebruiker:

``` bash
semaphore users add \
  --login operator \
  --name "Ansible Operator" \
  --email operator@example.com \
  --password '<TIJDELIJK-STERK-WACHTWOORD>'
```

Voorbeeld tweede administrator:

``` bash
semaphore users add \
  --admin \
  --login admin2 \
  --name "Tweede Administrator" \
  --email admin2@example.com \
  --password '<TIJDELIJK-STERK-WACHTWOORD>'
```

Let op: een wachtwoord in een terminalcommando kan in shell history of
procesinformatie terechtkomen. Gebruik geen echt wachtwoord in een
gedeelde terminal. Een account aanmaken geeft niet automatisch toegang
tot elk project: voeg de gebruiker ook toe aan het gewenste projectteam
en ken alleen de benodigde rechten toe.

Voor het wijzigen van een gebruiker:

``` bash
semaphore users change-by-login --help
semaphore users change-by-email --help
```

Gebruik de help-output van de geïnstalleerde versie om de juiste flags
te controleren.

## 12. Back-ups

Maak regelmatig een consistente back-up van: - de SQLite-database; -
`config.json`; - de Ansible Git-repository; - eventuele service- en
aanvullende configuratiebestanden.

Stop Semaphore of gebruik een consistente SQLite-back-upmethode voordat
je de database kopieert. Behandel configuratie en back-ups als
vertrouwelijke gegevens: ze kunnen encryptiesleutels en andere gevoelige
informatie bevatten.

## 13. Probleemoplossing

### `dial tcp 0.0.0.0:3306: connection refused`

De configuratie probeert MySQL te bereiken op poort 3306, maar daar
luistert geen database. Voor deze labopstelling: voer
`semaphore setup --config ./config.json` uit en kies SQLite. Wijzig een
bestaande database niet zonder back-up en migratieplan.

### Webinterface niet bereikbaar

``` bash
sudo ufw status
ss -lntp | grep 3000
```

Controleer of Semaphore actief is, of het IP-adres klopt en of de
beheercomputer is toegestaan door de firewall.

### Taak kan niet worden uitgevoerd

``` bash
ansible --version
ansible-playbook --version
git --version
```

Controleer daarna repository-URL/branch, inventory-pad, hostadressen,
SSH-key, remote gebruikersnaam en sudo/become-instellingen.

### SSH werkt in terminal maar niet vanuit Semaphore

De interactieve SSH-agent of sleutel van je terminal wordt niet
automatisch door Semaphore gebruikt. Voeg de juiste private key toe aan
de Semaphore Key Store en koppel die aan de inventory.

## 14. Status van deze labomgeving

Gebaseerd op de eerder getoonde testresultaten:

  -----------------------------------------------------------------------
  Onderdeel                           Status
  ----------------------------------- -----------------------------------
  Ansible control node                Aanwezig
  `Ansible-PlayBook-1`                

  `client-1` / `Ansible-PlayBook-2`   Ansible ping en hostname geslaagd

  `client-2` / `Ansible-PlayBook-3`   Ansible ping en hostname geslaagd

  Semaphore-start                     Eerder MySQL-verbindingsfout gemeld

  SQLite-configuratie                 Nog te bevestigen na setupwizard

  Webinterface                        Nog te testen na succesvolle start

  Playbook uitvoeren via Semaphore    Nog te testen
  -----------------------------------------------------------------------

## 15. Officiële documentatie

-   Semaphore Getting Started:
    https://semaphoreui.com/docs/getting-started
-   Semaphore Admin Guide: https://semaphoreui.com/docs/admin-guide
-   Configuratiebestand:
    https://semaphoreui.com/docs/admin-guide/configuration/config-file
-   CLI: https://semaphoreui.com/docs/admin-guide/cli
-   Configuratieopties:
    https://semaphoreui.com/docs/reference/configuration
-   Ansible: https://docs.ansible.com/

------------------------------------------------------------------------

**Einde document**
