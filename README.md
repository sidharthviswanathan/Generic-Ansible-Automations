# Generic-Ansible-Automations -  Setup

## Creating Ansible User

Create a new ansible user with appropriate RBAC, here we gave sudo access.

**In main server:**

```bash
useradd -m -s /bin/bash awxuser
usermod -aG google-sudoers awxuser
```

## Downloading Ansible

**A.** Creating python based Virtual environment and installing ansible

**B.** Systemwide installation

## Running the Ansible Playbook

```bash
ansible-playbook playbookname.yml --ask-vault-pass
```

Asks for vault password since the file is encrypted
