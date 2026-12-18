# Ansible Playbooks: A Practical Guide

A beginner-friendly guide to designing, writing, running, and maintaining Ansible playbooks.

## 1. What is Ansible?

Ansible is an automation tool used to configure systems, deploy applications, and perform repeatable operational tasks. It connects to managed machines—usually over SSH for Linux hosts—and applies the desired configuration.

An **Ansible playbook** is a YAML file that describes one or more *plays*. Each play maps a group of hosts to a sequence of tasks.

Key concepts:

- **Control node**: The machine from which you run Ansible.
- **Managed node**: A machine Ansible configures.
- **Inventory**: A list of managed hosts and host groups.
- **Play**: A set of tasks applied to selected hosts.
- **Task**: A single unit of work, usually calling an Ansible module.
- **Module**: A reusable unit of work, such as installing a package or managing a service.
- **Handler**: A task that runs when notified by another task, commonly to restart a service after a configuration change.
- **Role**: A reusable, structured collection of tasks, variables, templates, files, and handlers.

## 2. Install Ansible

Install Ansible on your control node using the method recommended for your operating system. For Python-based installations, a virtual environment helps keep dependencies isolated.

Example using `pip`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install ansible
```

On Windows, use WSL or another supported Linux environment for a typical SSH-based workflow.

Verify the installation:

```bash
ansible --version
```

The commands below assume Ansible is installed and available in your shell.

## 3. Create a project

A small project can start with this structure:

```text
ansible-project/
├── ansible.cfg
├── inventory/
│   └── hosts.yml
├── playbooks/
│   └── site.yml
└── group_vars/
    └── webservers.yml
```

As the project grows, you can add `roles/`, `templates/`, and `files/` directories.

### Example `ansible.cfg`

```ini
[defaults]
inventory = ./inventory/hosts.yml
host_key_checking = True
retry_files_enabled = False
interpreter_python = auto_silent
```

Keep host-key checking enabled in normal environments. Do not disable SSH host-key verification merely to avoid fixing trust or connectivity issues.

## 4. Define an inventory

An inventory tells Ansible which machines to manage and how they are grouped.

Example `inventory/hosts.yml`:

```yaml
all:
  children:
    webservers:
      hosts:
        web01.example.com:
        web02.example.com:
    databases:
      hosts:
        db01.example.com:
```

You can define connection variables when needed:

```yaml
all:
  vars:
    ansible_user: automation
  children:
    webservers:
      hosts:
        web01.example.com:
```

For SSH key authentication, configure the key through your SSH agent or an appropriate `ansible_ssh_private_key_file` variable. Protect private keys and never commit them to source control.

Check that Ansible can read the inventory:

```bash
ansible-inventory --list
ansible-inventory --graph
```

Test connectivity:

```bash
ansible all -m ping
```

The `ping` module checks whether Ansible can connect and run Python on the managed host; it is not an ICMP network ping.

## 5. Understand playbook structure

A playbook is a YAML list of plays. Each play typically specifies:

- `name`: A human-readable description.
- `hosts`: The inventory group or host pattern to target.
- `become`: Whether to use privilege escalation, such as `sudo`.
- `vars`: Variables used by the play.
- `tasks`: The ordered list of tasks.

Example `playbooks/site.yml`:

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: true

  tasks:
    - name: Ensure Nginx is installed
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Ensure Nginx is running and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Run the playbook:

```bash
ansible-playbook playbooks/site.yml
```

Ansible reports task results such as `ok`, `changed`, `skipped`, and `failed`.

## 6. Use modules instead of shell commands

Prefer purpose-built Ansible modules because they are usually more reliable and idempotent.

**Prefer:**

```yaml
- name: Ensure a package is installed
  ansible.builtin.package:
    name: curl
    state: present
```

**Avoid when a module exists:**

```yaml
- name: Install curl with a shell command
  ansible.builtin.shell: apt-get install -y curl
```

Use `ansible.builtin.command` or `ansible.builtin.shell` only when no suitable module exists. The `shell` module runs through a shell and should be used only when shell features are required.

## 7. Write idempotent tasks

A task is **idempotent** when running it repeatedly produces the same intended system state without making unnecessary changes.

For example, `state: present` ensures a package is installed. It does not reinstall the package every time the playbook runs.

Prefer declarative tasks that describe the desired state:

```yaml
- name: Ensure the application directory exists
  ansible.builtin.file:
    path: /opt/myapp
    state: directory
    owner: root
    group: root
    mode: "0755"
```

Quote file modes such as `"0644"` and `"0755"` so YAML does not interpret them as numbers.

## 8. Variables and precedence

Variables make playbooks reusable across environments.

Define variables in a play:

```yaml
- name: Configure an application
  hosts: webservers
  vars:
    app_name: myapp
    app_port: 8080

  tasks:
    - name: Display application settings
      ansible.builtin.debug:
        msg: "{{ app_name }} listens on port {{ app_port }}"
```

You can also place group variables in `group_vars/`. For example, `group_vars/webservers.yml`:

```yaml
app_name: myapp
app_port: 8080
```

Override a variable for a one-off run:

```bash
ansible-playbook playbooks/site.yml -e "app_port=8081"
```

Ansible has a detailed variable-precedence system. In general, extra variables passed with `-e` have very high precedence. Avoid defining the same variable in many places; keep ownership and defaults clear.

## 9. Conditionals, loops, and facts

### Conditionals

Use `when` to run a task only when a condition is true:

```yaml
- name: Install Apache on Debian-family systems
  ansible.builtin.apt:
    name: apache2
    state: present
    update_cache: true
  become: true
  when: ansible_facts['os_family'] == "Debian"
```

Facts are system information gathered by Ansible. Fact names depend on the target system. You can inspect them with:

```bash
ansible webservers -m ansible.builtin.setup
```

### Loops

Use `loop` to apply a task to multiple items:

```yaml
- name: Ensure required packages are installed
  ansible.builtin.package:
    name: "{{ item }}"
    state: present
  loop:
    - curl
    - git
    - unzip
  become: true
```

For a package manager that supports installing a list in one operation, passing a list directly to the module may be more efficient.

## 10. Handlers and notifications

Handlers are tasks that run when notified. They normally run once at the end of a play, even if multiple tasks notify the same handler.

```yaml
- name: Configure Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Deploy Nginx configuration
      ansible.builtin.copy:
        src: files/nginx.conf
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: "0644"
      notify: Restart Nginx

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

A handler runs only if a notifying task reports a change. This avoids unnecessary restarts.

## 11. Templates and files

Use `copy` for static files and `template` for files containing Jinja2 variables.

Example task:

```yaml
- name: Deploy application configuration
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/myapp/app.conf
    owner: root
    group: root
    mode: "0640"
  notify: Restart myapp
```

Example template `templates/app.conf.j2`:

```jinja2
[application]
name = {{ app_name }}
port = {{ app_port }}
```

In a role, templates normally live in `roles/<role_name>/templates/`. In a simple playbook project, you can keep them in a project-level `templates/` directory and reference the appropriate path.

## 12. Privilege escalation

Use `become: true` for tasks that require elevated privileges:

```yaml
- name: Install and configure a system package
  hosts: webservers
  become: true
  tasks:
    - name: Install curl
      ansible.builtin.package:
        name: curl
        state: present
```

Enable privilege escalation only where required. Configure the remote user and privilege-escalation method for your environment rather than embedding passwords in playbooks.

If a become password is required, Ansible can prompt for it:

```bash
ansible-playbook playbooks/site.yml --ask-become-pass
```

## 13. Secrets and sensitive data

Do not store passwords, API tokens, private keys, or other secrets in plain text in a repository.

Use **Ansible Vault** to encrypt sensitive variable files:

```bash
ansible-vault create group_vars/all/vault.yml
ansible-vault edit group_vars/all/vault.yml
```

Run a playbook that uses vaulted data:

```bash
ansible-playbook playbooks/site.yml --ask-vault-pass
```

You can also use a protected vault password file or an approved secrets manager in automated environments. Ensure secret files and password sources have appropriate access controls. Avoid printing secrets with `debug`.

## 14. Check, preview, and limit execution

Useful options when running playbooks:

```bash
# Check YAML and playbook structure
ansible-playbook playbooks/site.yml --syntax-check

# Show which hosts would be targeted
ansible-playbook playbooks/site.yml --list-hosts

# Show available tasks
ansible-playbook playbooks/site.yml --list-tasks

# Preview changes where supported
ansible-playbook playbooks/site.yml --check

# Show more execution detail
ansible-playbook playbooks/site.yml -v

# Run against one host
ansible-playbook playbooks/site.yml --limit web01.example.com

# Start at a named task
ansible-playbook playbooks/site.yml --start-at-task "Ensure Nginx is installed"

# Ask before applying changes
ansible-playbook playbooks/site.yml --step
```

Check mode is a simulation, not a guarantee. Some modules and tasks cannot fully predict changes in check mode. Review the playbook and test it in a safe environment before production use.

## 15. Organize larger projects with roles

Roles provide a standard structure for reusable automation.

A role might look like this:

```text
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── templates/
    ├── files/
    └── vars/
        └── main.yml
```

Create a role skeleton:

```bash
ansible-galaxy role init nginx
```

Example `roles/nginx/tasks/main.yml`:

```yaml
---
- name: Ensure Nginx is installed
  ansible.builtin.package:
    name: nginx
    state: present

- name: Ensure Nginx is enabled and running
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

Use the role in a playbook:

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: true
  roles:
    - nginx
```

Put user-overridable defaults in `defaults/main.yml`. Use role variables in `vars/main.yml` only when the values should be harder for users to override.

## 16. Linting and quality checks

Use `ansible-lint` to catch common issues and encourage consistent practices.

Install it in your development environment:

```bash
python -m pip install ansible-lint
```

Run it against your project:

```bash
ansible-lint
```

Also consider:

- Keeping playbooks and inventories in version control.
- Reviewing changes before merging.
- Testing against disposable virtual machines or containers where appropriate.
- Pinning tested collection versions in a `requirements.yml` file.
- Documenting required variables and supported operating systems.
- Using a CI pipeline to run syntax checks and linting.

## 17. Common troubleshooting

### Ansible cannot connect to a host

Check DNS, network access, SSH service availability, username, key permissions, and SSH configuration.

```bash
ansible webservers -m ping -vvvv
```

### Permission denied

Confirm the remote user can connect and that privilege escalation is configured correctly. Try `--ask-become-pass` if a become password is expected.

### A module cannot be found

Use a fully qualified collection name such as `ansible.builtin.copy`. For modules from other collections, install the required collection and declare it in your project dependencies.

### YAML syntax errors

YAML indentation matters. Use spaces, not tabs, and keep indentation consistent. Run:

```bash
ansible-playbook playbooks/site.yml --syntax-check
```

### A task reports changed every run

Review whether the task is idempotent. Shell commands may always report a change unless you provide suitable `changed_when` logic or replace them with a purpose-built module.

## 18. Recommended workflow

1. Define the intended end state before writing tasks.
2. Create or update the inventory and confirm connectivity.
3. Write small, clearly named tasks using Ansible modules.
4. Keep configuration in variables and templates rather than duplicating values.
5. Use handlers for actions that should happen only after a change.
6. Protect secrets with Ansible Vault or an approved secrets manager.
7. Run syntax checks and linting.
8. Test with check mode and, more importantly, in a disposable or staging environment.
9. Review the target hosts and changes before production execution.
10. Commit the playbook, inventory structure, and dependency definitions to version control—never commit unencrypted secrets.

## 19. Complete minimal example

This example installs Nginx, deploys a small index page, and starts the service.

Project files:

```text
ansible-project/
├── inventory/
│   └── hosts.yml
├── files/
│   └── index.html
└── site.yml
```

`inventory/hosts.yml`:

```yaml
all:
  children:
    webservers:
      hosts:
        web01.example.com:
```

`files/index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Managed by Ansible</title>
  </head>
  <body>
    <h1>Hello from Ansible</h1>
  </body>
</html>
```

`site.yml`:

```yaml
---
- name: Set up a basic web server
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Publish the index page
      ansible.builtin.copy:
        src: files/index.html
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: "0644"

    - name: Ensure Nginx is enabled and running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Check and run it:

```bash
ansible-playbook -i inventory/hosts.yml site.yml --syntax-check
ansible-playbook -i inventory/hosts.yml site.yml --limit web01.example.com --check
ansible-playbook -i inventory/hosts.yml site.yml --limit web01.example.com
```

The example assumes a Linux distribution where the Nginx package serves content from `/var/www/html`. Paths and package names can differ by operating system.

## 20. Further reading

- Ansible documentation: https://docs.ansible.com/
- Ansible playbooks: https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html
- Ansible inventory: https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html
- Ansible modules: https://docs.ansible.com/ansible/latest/collections/index_module.html
- Ansible roles: https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html
- Ansible Vault: https://docs.ansible.com/ansible/latest/vault_guide/index.html
- Ansible Lint: https://ansible.readthedocs.io/projects/lint/

---

*This guide uses examples from the built-in `ansible.builtin` collection. Check the documentation for your installed Ansible version and the operating systems you manage before using examples in production.*
