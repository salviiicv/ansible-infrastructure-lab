# Ansible Infrastructure Lab

![Version](https://img.shields.io/badge/version-0.2.0-blue)
![Language](https://img.shields.io/badge/language-YAML-green)
![Platform](https://img.shields.io/badge/platform-Linux-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

A centralized Linux infrastructure automation project
developed with Ansible.

## Overview

Ansible Infrastructure Lab provides a practical environment
for managing multiple Linux servers through centralized
configuration, automation and security management.

The project focuses on maintainability, reproducibility,
infrastructure automation and security-conscious design.

## Features

### Infrastructure

- Multi-server virtualized laboratory.
- Dedicated Ansible control node.
- Private network communication.
- Static IP address configuration.
- Local hostname resolution.

### Automation

- YAML-based inventory.
- Host group organization.
- Centralized Ansible configuration.
- Automated connectivity verification.
- Administrative privilege validation.
- Operating system compatibility validation.
- Automated system package management.
- Centralized timezone configuration.
- System service management.
- Event-driven service handlers.
- Selective task execution through tags.
- Check mode and idempotent execution.
- Independent infrastructure verification.

### Security

- Dedicated automation accounts.
- SSH public key authentication.
- Passphrase-protected private keys.
- SSH host key verification.
- Restricted SSH key usage.

## Architecture

| Host | Role | IP Address |
|------|------|------------|
| asir-lab | Ansible Controller | 10.77.77.10 |
| web01 | Web Server | 10.77.77.20 |
| db01 | Database Server | 10.77.77.30 |

All nodes communicate through an internal VirtualBox
network while retaining NAT connectivity for package updates.

## Requirements

- Linux control node.
- Ansible Core.
- Python 3.
- OpenSSH client and server.
- Git.
- VirtualBox or an equivalent virtualization platform.
- Two managed Linux servers.
- community.general collection (14.1.0).

The laboratory was developed using Debian 13,
Ansible Core 2.19.11 and Python 3.13.5.

## Installation

Install the required packages on the control node:

```bash
sudo apt update
sudo apt install -y ansible-core git openssh-client
```

Clone the repository:

```bash
git clone https://github.com/salviiicv/ansible-infrastructure-lab.git
cd ansible-infrastructure-lab
```

Install the required Ansible collections:

```bash
ansible-galaxy collection install -r requirements.yml
```

Prepare the managed servers, network configuration
and SSH authentication by following the
[Laboratory Setup Guide](docs/lab-setup.md).

Load the dedicated SSH key:

```bash
eval "$(ssh agent -s)"
ssh-add ~/.ssh/ansible_lab_ed25519
```

## Usage

Display the inventory:

```bash
ansible-inventory --graph
```

Verify connectivity:

```bash
ansible all -m ansible.builtin.ping
```

Validate administrative access:

```bash
ansible-playbook playbooks/check_connectivity.yml
```

Apply the complete infrastructure configuration:

```bash
ansible-playbook playbooks/site.yml
```

Verify the infrastructure without modifying its configuration:

```bash
ansible-playbook playbooks/verify.yml
```

Preview configuration changes:

```bash
ansible-playbook playbooks/site.yml --check --diff
```

Configure a specific server:

```bash
ansible-playbook playbooks/site.yml --limit web01
```

Execute only service management tasks after the initial setup:

```bash
ansible-playbook playbooks/site.yml --tags services
```

## Configuration

The project uses the following configuration files:

| File | Purpose |
|------|---------|
| ansible.cfg | Global Ansible configuration |
| inventories/lab/hosts.yml | Server inventory |
| inventories/lab/group_vars/all.yml | Shared host variables |
| requirements.yml | Ansible collection dependencies |

### Common Variables

| Parameter | Default | Description |
|-----------|---------|-------------|
| lab_supported_distribution | Debian | Supported distribution |
| lab_supported_major_version | 13 | Supported major version |
| lab_timezone | Europe/Madrid | System timezone |
| lab_apt_cache_valid_time | 3600 | APT cache validity in seconds |
| lab_common_packages | Package list | Required system packages |

## Project Structure

```text
ansible-infrastructure-lab/
├── docs/
│   └── lab-setup.md
├── inventories/
│   └── lab/
│       ├── group_vars/
│       │   └── all.yml
│       └── hosts.yml
├── playbooks/
│   ├── bootstrap.yml
│   ├── check_connectivity.yml
│   ├── site.yml
│   ├── verify.yml
│   └── verify_baseline.yml
├── .gitignore
├── ansible.cfg
├── LICENSE
├── README.md
└── requirements.yml
```

## Security and Limitations

This project is designed for an isolated laboratory
environment rather than production deployments.

The dedicated automation account has administrative
privileges through passwordless sudo.

Private SSH keys and unencrypted credentials must never
be included in the repository.

## Roadmap

- [x] Virtualized infrastructure.
- [x] Private network configuration.
- [x] SSH authentication.
- [x] Ansible inventory and configuration.
- [x] Connectivity verification.
- [x] Infrastructure configuration playbooks.
- [x] Baseline configuration verification.
- [ ] Reusable Ansible roles.
- [ ] Server hardening.
- [ ] Secrets management.
- [ ] Automated testing and idempotence validation.
- [ ] Continuous integration.
- [ ] Technical documentation.

## Author

**Salvador Caro**

Developed by salviiicv.

Systems and Network Administration (ASIR) student.

Interested in Linux system administration, infrastructure,
automation and DevOps.

Developed as a practical portfolio project to demonstrate
infrastructure automation and system administration skills.

## License

This project is distributed under the MIT License.

See the [LICENSE](LICENSE) file for more information.
