# Ansible Control Node and Managed Clients

## Installation, configuration, and verification guide

**Project:** Three-machine Ansible lab\
**Control node:** `Ansible-PlayBook-1`\
**Managed clients:** `Ansible-PlayBook-2` and `Ansible-PlayBook-3`\
**Inventory aliases:** `client-1` and `client-2`\
**Example network:** `192.168.1.10` (control node), `192.168.1.11`
(client 1), `192.168.1.12` (client 2)\
**Status:** SSH connectivity and remote command execution verified

> **Address note:** The IP addresses above are examples. Replace them
> with the actual addresses assigned to your machines. The successful
> command output confirms the inventory aliases and hostnames, but does
> not reveal the actual IP addresses.

------------------------------------------------------------------------

## 1. Overview

Ansible is an automation and configuration-management tool. It allows an
administrator to manage multiple machines from one central machine.

Ansible uses an agentless architecture for typical Linux administration:

- **Control node:** The machine where Ansible is installed and
  commands or playbooks are run.
- **Managed nodes:** The client machines that Ansible manages.
- **SSH:** The usual transport used by Ansible to connect to Linux
  managed nodes.
- **Python:** Required by most Ansible modules on Linux managed nodes.

Ansible does not normally need to be installed on the managed Linux
clients.

### Lab topology

```text
                 SSH (TCP port 22)
        +--------------------------------+
        |                                |
+----------------------+        +----------------------+
| Ansible-PlayBook-2   |        | Ansible-PlayBook-3   |
| Inventory: client-1  |        | Inventory: client-2  |
| Managed node         |        | Managed node         |
+----------------------+        +----------------------+
        ^                                ^
        |                                |
        +---------------+----------------+
                        |
              +----------------------+
              | Ansible-PlayBook-1   |
              | Control node         |
              | Ansible installed    |
              +----------------------+
```

## 2. Example machine configuration

  Machine              Inventory name         Example IP Role

  -------------------- ---------------- ---------------- --------------

  Ansible-PlayBook-1   ---                `192.168.1.10` Control node
  Ansible-PlayBook-2   `client-1`         `192.168.1.11` Managed node
  Ansible-PlayBook-3   `client-2`         `192.168.1.12` Managed node

All machines should be able to communicate over the network. The control
node must be able to reach each Linux client over SSH (normally TCP port
22).

## 3. Install Ansible on the control node

The following commands are for Ubuntu or Debian-based systems. Package
installation steps may differ on other Linux distributions.

Update the package list:

```bash
sudo apt update
```

Install Ansible:

```bash
sudo apt install ansible -y
```

On Ubuntu, if you specifically need a newer Ansible version than the
distribution repository provides, consult the official Ansible
installation documentation before adding an additional repository.

Verify the installation:

```bash
ansible --version
```

Ansible should print its version and configuration information.

## 4. Prepare each managed client

Run these commands on **each** managed Linux client:

```bash
sudo apt update
sudo apt install openssh-server python3 -y
sudo systemctl enable --now ssh
```

Check that the SSH service is running:

```bash
sudo systemctl status ssh
```

Check the machine's IP address:

```bash
hostname -I
```

Ansible needs network access to SSH on each client. If a firewall is
enabled, allow SSH according to your local firewall policy. For example,
with UFW:

```bash
sudo ufw allow OpenSSH
```

Do not expose SSH to untrusted networks unnecessarily.

## 5. Create an Ansible account on each client

> **Do this step only when security is of top priority**. In the future replace all users by `root`

A dedicated account is commonly used for Ansible administration. On each
client:

```bash
sudo adduser ansible
```

If the account needs to perform administrative tasks, add it to the sudo
group:

```bash
sudo usermod -aG sudo ansible
```

The account name used here must match the `ansible_user` setting in the
inventory.

### Sudo considerations

Ansible can request a sudo password when needed. This is the safer
starting point for a lab:

```bash
ansible all -i inventory.ini -m command -a "whoami" --become --ask-become-pass
```

The short form for `--ask-become-pass` is `-K`.

For production use, follow your organisation's privilege-escalation
policy. If passwordless sudo is configured, restrict it appropriately
and understand the security implications.

## 6. Configure SSH key authentication

On the control node, create an SSH key if one does not already exist:

```bash
ssh-keygen -t ed25519
```

Accept the default key location when appropriate. A key passphrase is
recommended; an SSH agent can be used to avoid repeatedly entering it.

Copy the public key to each client:

```bash
ssh-copy-id ansible@192.168.1.11
ssh-copy-id ansible@192.168.1.12
```

**In the case that the user ansible wasn't created, use root**
```bash
ssh-copy-id root@192.168.1.11
ssh-copy-id root@192.168.1.12
```

> Replace the example IP addresses with the actual client addresses.

Test each connection:

```bash
ssh ansible@192.168.1.11
ssh ansible@192.168.1.12
```

or

```bash
ssh root@192.168.1.11
ssh root@192.168.1.12
```

Log out of the client shell with:

```bash
exit
```

The SSH key must be installed for the same remote user configured in the
Ansible inventory.

## 7. Create the Ansible project directory

On the control node:

```bash
mkdir -p ~/ansible
cd ~/ansible
```

The lab project directory will contain the inventory and playbooks. For
example:

```text
~/ansible/
├── inventory.ini
└── install_apache.yml
```

## 8. Configure the inventory

Create the inventory file:

```bash
nano ~/ansible/inventory.ini
```

Add the managed clients:

```ini
[linux_clients]
client-1 ansible_host=192.168.1.11
client-2 ansible_host=192.168.1.12

[linux_clients:vars]
ansible_user=ansible
ansible_ssh_private_key_file=[PATH-TO-PRIVATE-KEY]
```

or

```ini
[linux_clients]
client-1 ansible_host=192.168.1.11
client-2 ansible_host=192.168.1.12

[linux_clients:vars]
ansible_user=root
ansible_ssh_private_key_file=[PATH-TO-PRIVATE-KEY]
```

Save the file. Replace the example IP addresses and account name if your
environment differs.

The inventory aliases (`client-1` and `client-2`) are labels used by
Ansible. They do not have to be the same as the machines' actual
hostnames.

Check the inventory:

```bash
ansible-inventory -i inventory.ini --list
```

## 9. Verify connectivity with the Ansible ping module

From the project directory on the control node, run:

```bash
ansible all -i inventory.ini -m ping
```

Expected result (the exact output may vary):

```text
client-1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}

client-2 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

The Ansible `ping` module is not an ICMP network ping. It checks that
Ansible can connect to the managed node and run its module successfully.

### Result from this lab

Both managed clients returned:

- `SUCCESS`
- `changed: false`
- `ping: pong`
- Python interpreter: `/usr/bin/python3`

This confirms that Ansible connectivity and module execution are working
for both clients.

## 10. Verify remote command execution

Run a command on every managed node:

```bash
ansible all -i inventory.ini -m command -a "hostname"
```

### Actual result from this lab

```text
client-2 | CHANGED | rc=0 >>
Ansible-PlayBook-3

client-1 | CHANGED | rc=0 >>
Ansible-PlayBook-2
```

This confirms that the inventory aliases resolve to the expected
machines and that Ansible can execute commands remotely.

The word `CHANGED` is normal for the `command` module. It does not
necessarily mean that a system configuration was changed; it indicates
that the module reports a change because it ran a command.

## 11. Useful Ansible commands

Run these commands from the control node in the project directory.

  ---------------------------------------------------------------------------------------------

  Command                                                   Purpose

  --------------------------------------------------------- -----------------------------------

  `ansible --version`                                       Display the installed Ansible
                                                            version

  `ansible-inventory -i inventory.ini --list`               Display parsed inventory

  `ansible all -i inventory.ini -m ping`                    Test Ansible connectivity

  `ansible all -i inventory.ini -m command -a "hostname"`   Display each client's hostname

  `ansible all -i inventory.ini -m command -a "uptime"`     Display system uptime

  `ansible all -i inventory.ini -m command -a "df -h"`      Display disk usage

  `ansible all -i inventory.ini -m setup`                   Gather system facts

  `ansible-playbook -i inventory.ini playbook.yml`          Run a playbook
  
---------------------------------------------------------------------------------------------

## 12. Test administrative privileges

To run a command with privilege escalation:

```bash
ansible all -i inventory.ini -m command -a "whoami" --become --ask-become-pass
```

Enter the sudo password when prompted.

If privilege escalation succeeds, the output should show:

```text
root
```

If it fails, check that:

1. The configured remote user exists on each client.
2. The remote user has the required sudo permissions.
3. The correct become password is being supplied, if required.
4. The SSH connection itself still works without privilege escalation.

## 13. Example playbook: install Apache

A playbook describes tasks that Ansible should execute on selected
managed nodes.

Create the playbook:

```bash
nano install_apache.yml
```

Add:

```yaml
---
- name: Install Apache on Linux clients
  hosts: linux_clients
  become: true

  tasks:
    - name: Update package repository
      ansible.builtin.apt:
        update_cache: true

    - name: Install Apache
      ansible.builtin.apt:
        name: apache2
        state: present

    - name: Ensure Apache is running and enabled
      ansible.builtin.service:
        name: apache2
        state: started
        enabled: true
```

Run it:

```bash
ansible-playbook -i inventory.ini install_apache.yml --ask-become-pass
```

This example is for Debian/Ubuntu clients. It uses Ansible's `apt`
module, so it is not suitable unchanged for Rocky Linux, AlmaLinux, or
other distributions using different package managers.

The playbook updates the package cache, installs Apache, and ensures the
service is running and enabled at boot.

## 14. Troubleshooting

### Ansible reports `UNREACHABLE`

Check the following:

- The client is powered on and connected to the network.
- The IP address in `inventory.ini` is correct.
- SSH is running on the client.
- TCP port 22 is reachable from the control node.
- The configured SSH user exists.
- SSH key authentication works when tested manually.

### Ansible reports `Permission denied (publickey)`

Check that:

- The public key was copied to the correct client account.
- The inventory's `ansible_user` is correct.
- The control node is using the expected private key.
- The client's SSH permissions and authorized keys are correct.

You can specify a private key in the inventory if necessary:

```ini
[linux_clients:vars]
ansible_user=ansible
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

or

```ini
[linux_clients:vars]
ansible_user=root
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

### Ansible reports a sudo or become error

Check the user's sudo permissions on the client. Try running the remote
command manually over SSH and verify that sudo works for that account.

Use `-K` or `--ask-become-pass` when the account requires a sudo
password.

### Ansible cannot find Python

Install Python 3 on the managed client:

```bash
sudo apt update
sudo apt install python3 -y
```

Most standard Linux Ansible modules require Python on the managed node.

## 15. Current lab status

Based on the command output captured during setup:

  Check                         Client 1               Client 2

  ----------------------------- ---------------------- ----------------------

  Ansible ping                  Successful             Successful
  Python interpreter detected   Yes                    Yes
  Remote hostname command       Successful             Successful
  Reported hostname             `Ansible-PlayBook-2`   `Ansible-PlayBook-3`

**Verified:** The control node `Ansible-PlayBook-1` can contact both
managed clients and execute a remote command on each.

**Not yet verified by the captured output:** sudo/become access, package
deployment, Apache installation, and playbook execution. Run the
relevant tests above before marking those items complete.

## 16. Recommended next steps

1. Verify privilege escalation on both clients.
2. Run a simple read-only playbook against the `linux_clients` group.
3. Test package installation with the Apache example, if desired.
4. Add more managed nodes to `inventory.ini` as the lab grows.
5. Keep inventory and playbooks under version control.
6. Use least-privilege accounts, SSH keys, and appropriate network
   restrictions.

## 17. quick install

```bash
mkdir ansible
cd ansible
ssh-keygen -t ed255219 -f ./ansible-ssh-key -N ""
apt install ansible -y
ansible --version
mkdir playbooks
echo "[clients]\nclient ansible_host=\n\n[clients:vars]\nansible_user=root\nansible_ssh_private_key_file=./ansible-ssh-key" > inventory.ini
```

## 18. Official documentation

- Ansible documentation: <https://docs.ansible.com/>
- Installing Ansible:
  <https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html>
- Building an inventory:
  <https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html>
- Working with command-line tools:
  <https://docs.ansible.com/ansible/latest/command_guide/command_line_tools.html>
- Ansible playbooks:
  <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html>

------------------------------------------------------------------------

**End of document**
