# **Practical guide to Ansible and Golden Images in a School Lab Environment**

This guide explains how to use **Ansible for automating the installation, configuration, maintenance and deployment of computers in a school computer lab**.

It includes practical examples, configuration files and suggested workflows for managing multiple classroom computers consistently.

The examples focus primarily on Linux-based lab computers, but the same principles can also be applied to Windows environments.

![How to Set Up an Ansible Home Lab - by TRÄW🤟 - sysxplore](https://images.openai.com/static-rsc-4/LHSUEWIrxGA2Yy1GDl0NqG91clR22pBw-XuPb7fu4QDDU2p9xVrNAR3WfRn4xJSY7WTBfdeZpa8jHAEQC3wTaG2XFHTXNhiD1yMlb5saMbRmBy0eXHbft0il0Th7_thvrHwktai0HeEXyjKfetIvECjm3DVEAt3MDSCUUIXQ-N0?purpose=inline)

![Střední škola informatiky, elektrotechniky a řemesel Rožnov pod Radhoštěm – Stredniskoly.cz](https://images.openai.com/static-rsc-4/wgqZU2zB29pEmIHW8JoKRMk6wpmviovIJ7zuOpZMVkce_FlsNMC54oA7jYh8MS7vRu0zzjLQw0g4x9McwbKwPilw3m-NFNG6KH_N14aYMqh_QzLOMRrwthbkJ-F4RuTEDCdXnaSgk2dHOlOjDdjX0ewDJLcVtuqDWriecqWMBFU?purpose=inline)

![Windows Server 2003 - How to wind down safely and avoid data loss](https://images.openai.com/static-rsc-4/9h2MT-oSPJP0cI5HNQ5FSFqFk6nLQvy6lZL9wZ75qeq_j7MH8J3Vi2vf84EPTGX0q2wihs-_Xm8GGHhko--a7foeeDb7QEAVoZNFsYc3HXN_jntH8CG2AW5zs8ydPNEOsaEIToF1IsC8N_z3jKpBP6_tQYg8sSBX0ZdEsRaPIKA?purpose=inline)

## **1. What is Ansible?**

**Ansible** is an open-source automation tool that allows system administrators to manage multiple computers from a central machine.

Instead of manually installing software and configuring every computer individually, you write instructions once and let Ansible execute them across multiple machines.

For example, imagine a school has:

- 1 teacher computer.
- 25 student computers.
- 1 server.
- 3 computer classrooms.

Without automation, installing applications or changing configurations means visiting each computer individually.

With Ansible, you can execute one command to:

- Install Firefox, LibreOffice and Visual Studio Code.
- Configure network settings.
- Create student accounts.
- Apply security policies.
- Install updates.
- Configure printers.
- Remove unwanted applications.
- Ensure all computers have the same configuration.

### **How Ansible works**

![Why Devops Is Important in 2022 | Simplilearn](https://images.openai.com/static-rsc-4/oYF2inUpu0LpAUgpbFfpogHKpMAvb9DXreuZENPhQ8zRp1_ke3XYouQr89ENKCUhGaOfJAb_Hnlns6Mpiv1GpkDyGMieOPTXhRh3uA3YABqiPFjXa8XNeL2UFxceDRb0GuKzWXM1bQvd9nrk-WcLrmvfNudWL1GjQ5klduZ4Vg4?purpose=inline)

Ansible uses a central machine called the **control node** to communicate with other computers called **managed nodes**.

| Component     | Purpose                                            |
| ------------- | -------------------------------------------------- |
| Control node  | Computer running Ansible.                          |
| Managed nodes | Computers Ansible configures.                      |
| Inventory     | List of computers Ansible manages.                 |
| Playbook      | Instructions describing what Ansible should do.    |
| Module        | Individual operation, such as installing software. |
| Role          | Reusable collection of tasks, templates and files. |

Ansible generally connects to Linux computers using SSH. It does not normally require an agent to be installed on every managed computer.

## **2. What are Golden Images?**

A **Golden Image** is a preconfigured operating system image that serves as a standard template for other computers.

Instead of installing an operating system and configuring every computer individually, you prepare one computer, configure it correctly, and capture its disk as an image.

That image can then be deployed to multiple computers.

![Windows Server 2003 - How to wind down safely and avoid data loss](https://images.openai.com/static-rsc-4/9h2MT-oSPJP0cI5HNQ5FSFqFk6nLQvy6lZL9wZ75qeq_j7MH8J3Vi2vf84EPTGX0q2wihs-_Xm8GGHhko--a7foeeDb7QEAVoZNFsYc3HXN_jntH8CG2AW5zs8ydPNEOsaEIToF1IsC8N_z3jKpBP6_tQYg8sSBX0ZdEsRaPIKA?purpose=inline)

### **Example: A school computer lab**

Imagine a school has 30 computers.

You want every computer to have:

- Ubuntu Linux.
- Firefox.
- LibreOffice.
- VLC.
- Visual Studio Code.
- A standard student account.
- The same desktop configuration.
- The same security settings.

You could manually configure one computer, create a Golden Image and deploy it to all 30 computers.

However, there is an important distinction:

**Golden Images and Ansible solve different problems.**

| Golden Image                               | Ansible                                        |
| ------------------------------------------ | ---------------------------------------------- |
| Provides the initial operating system.     | Configures and maintains the operating system. |
| Deploys a standard starting point.         | Applies software and configuration changes.    |
| Useful for reinstalling computers quickly. | Useful for maintaining consistency over time.  |
| Usually created periodically.              | Can be executed whenever necessary.            |

The most effective approach is to combine both technologies.

## **3. Combining Ansible with Golden Images**

The recommended approach for a school is to separate the process into three stages.

1. **Stage 1 – Build the Golden Image**

   Install the operating system, basic drivers, updates and essential configuration on one reference computer.

2. **Stage 2 – Deploy the Golden Image**

   Use imaging software such as Clonezilla or FOG Project to deploy the image to the classroom computers.

3. **Stage 3 – Configure with Ansible**

   Ansible connects to all deployed computers and installs the required applications, creates configurations and applies school policies.

This approach has an important advantage: you do not need to recreate the Golden Image every time you want to install a new application.

For example, if the school decides to install VLC on all computers, you simply update your Ansible playbook and execute it.

### **Suggested infrastructure**

A small school could use the following infrastructure:

| Device             | Role                          |
| ------------------ | ----------------------------- |
| Ubuntu Server      | Ansible control node          |
| FOG Server         | Imaging and deployment server |
| Teacher PC         | Teacher workstation           |
| Student PC 01–25   | Managed computers             |
| NAS or file server | Store images and backups      |

The Ansible server and FOG server can run on the same physical server or separate virtual machines.

## **4. Installing Ansible**

For this example, we use Ubuntu Server as the Ansible control node.

### **Step 1: Update Ubuntu**

Open a terminal and execute:

```
sudo apt update
sudo apt upgrade -y
```

### **Step 2: Install Ansible**

Ansible can be installed using the operating system packages:

```
sudo apt install ansible -y
```

Verify the installation:

```
ansible --version
```

You should see information about your installed Ansible version.

### **Step 3: Install SSH**

SSH allows Ansible to communicate with Linux computers.

```
sudo apt install openssh-client -y
```

On the managed computers, make sure the SSH server is installed and running:

```
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
```

### **Step 4: Create an SSH key**

On the Ansible control node:

```
ssh-keygen -t ed25519
```

Copy the public key to a managed computer:

```
ssh-copy-id administrator@192.168.10.101
```

After configuring SSH, you should be able to connect without entering the password every time.

Use a dedicated automation account with appropriately restricted sudo permissions rather than sharing a personal administrator account.

## **5. Creating your first Ansible project**

It is useful to organize your Ansible files into folders.

Create a project directory:

```
mkdir -p ~/school-ansible
cd ~/school-ansible
```

Create the following structure:

```
school-ansible/
│
├── ansible.cfg
│
├── inventory/
│   └── hosts.ini
│
├── playbooks/
│   ├── base.yml
│   ├── student-lab.yml
│   ├── teacher-lab.yml
│   └── maintenance.yml
│
├── group_vars/
│   └── all.yml
│
└── roles/
    ├── common/
    ├── student/
    └── teacher/
```

Explanation:

- `ansible.cfg`: General Ansible configuration.
- `inventory/`: Contains the list of computers.
- `playbooks/`: Contains automation instructions.
- `group_vars/`: Contains shared configuration variables.
- `roles/`: Contains reusable configurations for different computer types.

### **Step 1: Configure Ansible**

Create `ansible.cfg`:

```
[defaults]
inventory = inventory/hosts.ini
remote_user = administrator
host_key_checking = True
retry_files_enabled = False
```

### **Step 2: Create an inventory**

The inventory tells Ansible which computers it needs to manage.

Create `inventory/hosts.ini`:

```
[student_pcs]
student01 ansible_host=192.168.10.101
student02 ansible_host=192.168.10.102
student03 ansible_host=192.168.10.103
student04 ansible_host=192.168.10.104

[teacher_pcs]
teacher01 ansible_host=192.168.10.110

[all:vars]
ansible_user=administrator
ansible_become=true
```

You can add as many computers as you need.

The inventory also allows you to manage different groups separately.

For example:

```
ansible student_pcs -m ping
```

This tests the connection to all student computers.

To test the teacher computer:

```
ansible teacher_pcs -m ping
```

If everything works correctly, Ansible should return a successful response for each computer.

## **6. Your first Ansible playbook**

A playbook is a YAML file containing instructions that Ansible executes on managed computers.

Let's create a simple playbook that updates the operating system and installs some basic applications.

Create `playbooks/base.yml`:

```
---
- name: Configure basic school computers
  hosts: all
  become: true

  tasks:

    - name: Update package repository
      ansible.builtin.apt:
        update_cache: true

    - name: Upgrade installed packages
      ansible.builtin.apt:
        upgrade: dist

    - name: Install basic applications
      ansible.builtin.apt:
        name:
          - firefox
          - libreoffice
          - vlc
          - gimp
        state: present
```

Execute the playbook:

```
ansible-playbook playbooks/base.yml
```

Ansible will connect to every computer in the inventory and perform the requested operations.

One of the biggest advantages is that Ansible is designed to be idempotent.

This means that running the same playbook multiple times should not reinstall applications unnecessarily or continually change an already-correct configuration.

# **7. Practical school lab examples**

The following examples demonstrate how Ansible can be used in a real school environment.

## **Example 1: Automatically install software on all student computers**

Imagine that the IT department wants every student computer to have the following software:

- Firefox.
- LibreOffice.
- VLC.
- GIMP.
- Audacity.
- Visual Studio Code.

Instead of installing each application manually, create a playbook.

File: `playbooks/student-lab.yml`

```
---
- name: Configure student computers
  hosts: student_pcs
  become: true

  tasks:

    - name: Install student applications
      ansible.builtin.apt:
        name:
          - firefox
          - libreoffice
          - vlc
          - gimp
          - audacity
          - code
        state: present
        update_cache: true
```

Run:

```
ansible-playbook playbooks/student-lab.yml
```

Result

&#x20;Every student computer receives the same software configuration.

Note: Visual Studio Code's `code` package requires its repository to be configured first. You can also install it from an approved internal software repository.

## **Example 2: Different software for different classrooms**

Not every classroom needs the same applications.

For example:

| Classroom   | Required software                  |
| ----------- | ---------------------------------- |
| General IT  | Firefox, LibreOffice, VLC          |
| Programming | VS Code, Git, Python 3             |
| Graphics    | GIMP, Inkscape, Krita              |
| Teacher     | All required teaching applications |

You can create different inventory groups:

```
[general_lab]
pc01 ansible_host=192.168.10.101
pc02 ansible_host=192.168.10.102

[programming_lab]
pc03 ansible_host=192.168.10.103
pc04 ansible_host=192.168.10.104

[graphics_lab]
pc05 ansible_host=192.168.10.105
pc06 ansible_host=192.168.10.106
```

Now create a programming playbook.

File: `playbooks/programming-lab.yml`

```
---
- name: Configure programming classroom
  hosts: programming_lab
  become: true

  tasks:

    - name: Install programming tools
      ansible.builtin.apt:
        name:
          - git
          - python3
          - python3-pip
          - build-essential
        state: present
        update_cache: true
```

Execute:

```
ansible-playbook playbooks/programming-lab.yml
```

Only the computers in the programming classroom will be configured.

This is especially useful when a school has multiple departments with different software requirements.

## **Example 3: Automatically create a standard student account**

A school might want every computer to have a local account for classroom activities.

Create `playbooks/student-account.yml`:

```
---
- name: Configure student account
  hosts: student_pcs
  become: true

  tasks:

    - name: Create student account
      ansible.builtin.user:
        name: student
        comment: Student account
        shell: /bin/bash
        create_home: true
        state: present
```

Run:

```
ansible-playbook playbooks/student-account.yml
```

This creates the same local account on every student computer.

**Security recommendation:** Do not give the student account administrator or sudo privileges. Use separate individual accounts if students need personal files, accountability or access controls.

## **Example 4: Remove unwanted applications**

Sometimes computers accumulate unnecessary applications over time.

You can use Ansible to remove unwanted software.

File: `playbooks/cleanup.yml`

```
---
- name: Clean student computers
  hosts: student_pcs
  become: true

  tasks:

    - name: Remove unwanted applications
      ansible.builtin.apt:
        name:
          - transmission
          - thunderbird
        state: absent

    - name: Remove unused packages
      ansible.builtin.apt:
        autoremove: true
```

Run:

```
ansible-playbook playbooks/cleanup.yml
```

This can help maintain a consistent software environment.

Only include applications that the school has explicitly decided to remove.

## **Example 5: Keep all student computers updated**

Operating system updates are important for security and stability.

Instead of updating every computer individually, use a maintenance playbook.

File: `playbooks/maintenance.yml`

```
---
- name: Maintain student computers
  hosts: student_pcs
  become: true

  tasks:

    - name: Update package lists
      ansible.builtin.apt:
        update_cache: true

    - name: Install available updates
      ansible.builtin.apt:
        upgrade: safe
```

Run:

```
ansible-playbook playbooks/maintenance.yml
```

You can execute this playbook periodically, for example during school holidays or after classroom hours.

Test updates on a small group of computers before deploying them to the entire school.

# **8. Using Ansible to manage Golden Images**

This is where Ansible becomes particularly useful for school IT departments.

Imagine you have created an Ubuntu Golden Image and deployed it to 25 computers.

After deployment, all computers have the same basic operating system.

However, you might want to configure them differently depending on their classroom or purpose.

Ansible can handle this automatically.

## **Example: Golden Image deployment workflow**

![Bulk OS Installation using PXE Boot and FOG Project](https://images.openai.com/static-rsc-4/-tppcywlyKBMAuSRnwNZFFDhA90aSXN67UCPLriFaY6PiCDGXGS3My3LPQ1lpnzO4PzVZvtJelH4bGgZoXwN3uQl3pGRSQr10JCRez_Vx1h02QbWS79XI5yYRcsmmLl5AJoi1DNBw7fdgkxT8Np0QY6BMM9sZN9AlT3xs8LfVSE?purpose=inline)

A practical workflow looks like this:

**Step 1 – Prepare the reference computer**

Install Ubuntu on one computer.

Configure:

- Operating system updates.
- Network configuration.
- Basic drivers.
- SSH server.
- Essential system utilities.

Do not put personal user accounts, passwords or machine-specific credentials into the image.

**Step 2 – Prepare the Golden Image**

Clean the reference installation and remove machine-specific information.

For Linux images, pay particular attention to:

- `/etc/machine-id`
- SSH host keys.
- DHCP leases and other network-specific state.
- Cloud-init instance state, if used.

Regenerate unique machine identities and SSH host keys on each deployed computer before enabling automated management. Otherwise, computers may share identities or cause SSH host-key conflicts.

**Step 3 – Capture the image**

Use imaging software such as:

- FOG Project.
- Clonezilla.
- Clonezilla SE.

Store the Golden Image on a central server.

**Step 4 – Deploy to classroom computers**

Use PXE network boot or another supported deployment method to install the image on the student computers.

**Step 5 – Run Ansible**

Once the computers have unique identities, valid IP addresses and SSH access, Ansible can connect to them and finish their configuration.

For example:

```
ansible-playbook playbooks/base.yml
```

**Step 6 – Apply classroom-specific configurations**

Install additional software or apply specific settings depending on the classroom.

```
ansible-playbook playbooks/programming-lab.yml
```

## **Example: Automatically configure newly deployed computers**

You can create a playbook that prepares a newly deployed computer.

File: `playbooks/first-boot.yml`

```
---
- name: Configure newly deployed computers
  hosts: student_pcs
  become: true

  tasks:

    - name: Ensure SSH service is running
      ansible.builtin.service:
        name: ssh
        state: started
        enabled: true

    - name: Install basic utilities
      ansible.builtin.apt:
        name:
          - curl
          - wget
          - git
          - htop
          - unzip
        state: present
        update_cache: true

    - name: Create classroom directory
      ansible.builtin.file:
        path: /opt/school
        state: directory
        owner: root
        group: root
        mode: '0755'

    - name: Create welcome information
      ansible.builtin.copy:
        dest: /opt/school/README.txt
        content: |
          Welcome to the school computer lab.

          This computer is managed by the IT department.
          Please contact your teacher if you experience problems.
        owner: root
        group: root
        mode: '0644'
```

Run:

```
ansible-playbook playbooks/first-boot.yml
```

This is a simple example of post-deployment configuration.

For a more advanced environment, you can also use dynamic inventory or a provisioning process that automatically adds newly deployed computers to Ansible.

## **Example: Automatically assign computers to classrooms**

Suppose your school has three classrooms.

You can create separate inventory groups:

```
[room_101]
pc101 ansible_host=192.168.10.101
pc102 ansible_host=192.168.10.102

[room_102]
pc201 ansible_host=192.168.20.101
pc202 ansible_host=192.168.20.102

[room_103]
pc301 ansible_host=192.168.30.101
pc302 ansible_host=192.168.30.102
```

You can then execute configurations for an individual classroom.

For room 101:

```
ansible-playbook playbooks/student-lab.yml \
  --limit room_101
```

For room 102:

```
ansible-playbook playbooks/student-lab.yml \
  --limit room_102
```

This is particularly useful when different classrooms have different requirements.

# **9. Advanced example: Managing configurations using variables**

When managing many computers, it is better to avoid writing separate playbooks for every classroom.

Ansible supports variables that allow you to reuse the same playbook with different configurations.

For example, create `group_vars/all.yml`:

```
---
school_name: Example School

common_packages:
  - firefox
  - libreoffice
  - vlc

student_packages:
  - gimp
  - audacity

programming_packages:
  - git
  - python3
  - build-essential
```

You can also define separate variables for each group.

For example:

`group_vars/programming_lab.yml`

```
---
additional_packages:
  - git
  - python3
  - build-essential
```

`group_vars/graphics_lab.yml`

```
---
additional_packages:
  - gimp
  - inkscape
  - krita
```

Now create a reusable playbook:

File: `playbooks/classroom.yml`

```
---
- name: Configure classroom computers
  hosts: student_pcs
  become: true

  tasks:

    - name: Install common applications
      ansible.builtin.apt:
        name: "{{ common_packages }}"
        state: present
        update_cache: true

    - name: Install classroom-specific applications
      ansible.builtin.apt:
        name: "{{ additional_packages }}"
        state: present
      when: additional_packages is defined
```

You can now configure different classrooms without rewriting the playbook.

This makes your Ansible environment easier to maintain as the school grows.

# **10. Using Ansible with Windows Golden Images**

Many schools use Windows instead of Linux, especially in classrooms where Microsoft Office, Visual Studio or Windows-specific educational applications are required.

Ansible can also manage Windows computers.

However, Windows requires a different connection configuration from Linux.

Ansible typically uses:

- WinRM (Windows Remote Management).
- PSRP (PowerShell Remoting).
- SSH, when configured.

Windows computers need remote management configured before Ansible can manage them.&#x20;

Ansible Community Documentation+2

![Digital learning | Srisuvit School](https://images.openai.com/static-rsc-4/GCaBtTHTt9e6ACiueoF-UaYa6GtzHwjPzGnVjEi-VYmE4U5VrxeoZ2662bbQFv3QLbik_g_KDzhivEiIAdwGYZ5pQ7qeiV9ADkFCnasHwlNeaM1dVV_nTfgELx-6aP5SSbJlVDLPC4B0ZEbxBIJ5Dsvfyu1eazcOlObpFIMx9TA?purpose=inline)

### **Example: Install applications on Windows student computers**

First, configure Windows remote management and authentication securely.

For this example, assume the Windows inventory is already configured and uses a working WinRM connection.

Example inventory:

```
[windows_students]
winpc01 ansible_host=192.168.10.201
winpc02 ansible_host=192.168.10.202

[windows_students:vars]
ansible_connection=winrm
ansible_winrm_transport=ntlm
ansible_port=5986
ansible_winrm_server_cert_validation=validate
```

Use a trusted HTTPS certificate and store credentials securely, for example with Ansible Vault. The example assumes that the required certificate trust and authentication are already configured.

Create `playbooks/windows-students.yml`:

```
---
- name: Configure Windows student computers
  hosts: windows_students

  tasks:

    - name: Install Firefox
      chocolatey.chocolatey.win_chocolatey:
        name: firefox
        state: present

    - name: Install VLC
      chocolatey.chocolatey.win_chocolatey:
        name: vlc
        state: present

    - name: Install 7zip
      chocolatey.chocolatey.win_chocolatey:
        name: 7zip
        state: present
```

The Chocolatey Ansible collection must be installed first:

```
ansible-galaxy collection install chocolatey.chocolatey
```

Run:

```
ansible-playbook playbooks/windows-students.yml
```

This example assumes the Chocolatey package source is approved by the school. In a production environment, an internal software repository is preferable.

For Windows Golden Images, you can use Sysprep to generalize the reference installation before capturing it. Each deployed computer must receive its own identity and be joined to the appropriate domain or management infrastructure.

See the official [Ansible Windows documentation](https://docs.ansible.com/projects/ansible/latest/os_guide/intro_windows.html?utm_source=chatgpt.com).&#x20;

Ansible Community Documentation+1

# **11. Recommended daily workflow for a school IT administrator**

Once everything is configured, Ansible can become part of the normal IT maintenance process.

Here is an example of how a school could organize its IT activities.

| Activity                 | Ansible task                      |
| ------------------------ | --------------------------------- |
| New computer deployment  | Configure newly imaged computers  |
| Software installation    | Install classroom applications    |
| Security maintenance     | Apply security configurations     |
| Operating system updates | Update Linux packages             |
| Classroom changes        | Apply classroom-specific software |
| Software removal         | Remove unwanted applications      |
| Troubleshooting          | Collect system information        |
| Holiday maintenance      | Update and prepare all computers  |

### **Useful Ansible commands**

| Command                                                   | Purpose                        |
| --------------------------------------------------------- | ------------------------------ |
| `ansible all -m ping`                                     | Test connectivity              |
| `ansible-inventory --list`                                | Display inventory              |
| `ansible-playbook playbooks/base.yml`                     | Run a playbook                 |
| `ansible-playbook playbooks/base.yml --check`             | Simulate supported changes     |
| `ansible-playbook playbooks/base.yml --limit student_pcs` | Target selected computers      |
| `ansible-playbook playbooks/base.yml --list-tasks`        | Show planned tasks             |
| `ansible-playbook playbooks/base.yml -v`                  | Display additional information |

For potentially disruptive changes, use check mode where supported, test on a small group first, and keep a rollback or reimaging plan.

## **12. Best practices for a school environment**

When deploying Ansible in a school, I recommend following these practices.

**1. Keep one standard Golden Image per operating system or hardware family.**

Avoid creating dozens of different images. Use Ansible to handle differences between classrooms.

**2. Separate student and teacher computers.**

Student computers should have more restrictive permissions, while teacher computers may need additional administrative or educational tools.

**3. Use groups and variables.**

This makes it easier to maintain a large number of computers without creating separate playbooks for everything.

**4. Store your configuration files in Git.**

Git allows you to track changes, restore previous configurations and collaborate with other IT administrators.

**5. Test changes before deploying them everywhere.**

Start with one or two computers, then deploy to an entire classroom.

**6. Protect passwords and credentials.**

Never store passwords directly in playbooks or inventory files. Use Ansible Vault or another secure secrets-management system.

**7. Do not rely exclusively on Golden Images.**

An image can become outdated. Use Ansible regularly to keep computers up to date.

**8. Keep student data separate from the operating system image.**

Avoid storing personal student files in Golden Images. Use network storage or managed user profiles instead.

# **13. Automating the entire process**

Once you have established the infrastructure, you can combine everything into one deployment procedure.

For example:

**New computer deployment procedure**

1. Computer boots from the network using PXE.
2. FOG deploys the appropriate Golden Image.
3. Computer receives a unique hostname and IP address.
4. Computer starts SSH and becomes reachable.
5. Ansible discovers or receives the new computer in its inventory.
6. Ansible installs the required classroom software.
7. Ansible applies the correct configuration and security settings.
8. IT administrator verifies the deployment.

**Final result**

Ready for students

A fully configured computer without manually installing every application.

### **Example of a deployment script**

You can create a simple shell script to run multiple playbooks in sequence.

File: `deploy-classroom.sh`

```
#!/bin/bash

set -e

echo "Starting classroom deployment..."

echo "Step 1: Configure basic systems"
ansible-playbook playbooks/base.yml

echo "Step 2: Configure student computers"
ansible-playbook playbooks/student-lab.yml

echo "Step 3: Apply classroom configuration"
ansible-playbook playbooks/classroom.yml

echo "Deployment completed!"
```

Make the script executable:

```
chmod +x deploy-classroom.sh
```

Execute:

```
./deploy-classroom.sh
```

For a production deployment, make sure each playbook targets the correct inventory group and that the deployment script does not apply student-specific settings to teacher computers.

# **14. Suggested implementation plan**

I would recommend introducing Ansible gradually rather than automating the entire school immediately.

| Phase   | Implementation                              |
| ------- | ------------------------------------------- |
| Phase 1 | Install Ansible on an Ubuntu Server.        |
| Phase 2 | Configure SSH and manage 2 test computers.  |
| Phase 3 | Create a standard Linux Golden Image.       |
| Phase 4 | Deploy the image to one classroom.          |
| Phase 5 | Create playbooks for software installation. |
| Phase 6 | Separate configurations by classroom.       |
| Phase 7 | Automate maintenance and updates.           |
| Phase 8 | Expand to all classrooms.                   |

## **Conclusion**

Ansible and Golden Images complement each other very well in a school environment.

Golden Images allow the IT department to deploy computers quickly, while Ansible provides a flexible way to manage and maintain those computers afterwards.

The biggest advantage is that the school no longer needs to manually configure every computer whenever software or settings change.

Instead, the IT department maintains a central collection of playbooks and executes them whenever necessary.

For a school with 20, 50 or even 200 computers, this can save considerable time and make the IT environment much easier to maintain.

## **15. Useful documentation and resources**

These are useful resources for learning more and implementing the examples.

- [Ansible – Getting Started](https://docs.ansible.com/projects/ansible/latest/getting_started/?utm_source=chatgpt.com) – Introduction to Ansible.
- [Ansible – Playbook Guide](https://docs.ansible.com/projects/ansible/latest/playbook_guide/?utm_source=chatgpt.com) – Creating and managing playbooks.
- [Ansible – Inventory Guide](https://docs.ansible.com/projects/ansible/latest/inventory_guide/?utm_source=chatgpt.com) – Managing groups of computers.
- [Ansible – Windows Management](https://docs.ansible.com/projects/ansible/latest/os_guide/intro_windows.html?utm_source=chatgpt.com) – Managing Windows computers.
- [FOG Project](https://fogproject.org/?utm_source=chatgpt.com) – Network imaging and deployment.
- [Clonezilla](https://clonezilla.org/?utm_source=chatgpt.com) – Disk imaging and cloning.
- [HashiCorp Packer](https://www.packer.io/?utm_source=chatgpt.com) – Automating the creation of machine images.

**End of guide.**
