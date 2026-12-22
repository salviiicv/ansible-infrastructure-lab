# Ansible Infrastructure Lab

![Version](https://img.shields.io/badge/version-0.4.0-blue)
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
- Reusable Ansible roles.
- Role defaults and group-specific variables.
- Dynamic configuration through Jinja2 templates.
- Automated service deployment and verification.

### Web Server

- Automated Nginx deployment.
- Private network interface binding.
- Jinja2-generated infrastructure website.
- HTTP health endpoint.
- Configuration validation and controlled service reload.
- Automated HTTP and service verification.

### Database Server

- Automated PostgreSQL 17 deployment.
- Local database connectivity.
- Centralized database configuration.
- Automated database and table creation.
- Inventory synchronization through parameterized SQL.
- Idempotent record updates.
- Database configuration and service verification.

### Security

- Dedicated automation and administrative SSH keys.
- SSH host key verification.
- Controlled administrative privileges.
- Restricted SSH authentication and source addresses.
- Disabled root and password-based SSH access.
- Automated nftables firewall configuration.
- Server-specific network access policies.
- Automatic Debian security updates.
- Nginx security headers and request limits.
- Local-only PostgreSQL access.
- Configuration validation and automated security verification.

## Architecture

| Host | Role | IP Address |
|------|------|------------|
| asir-lab | Ansible Controller | 10.77.77.10 |
| web01 | Web Server | 10.77.77.20 |
| db01 | Database Server | 10.77.77.30 |
| common | all | Common system configuration |
| nginx | webservers | Web server deployment |
| postgresql | dbservers | Database server deployment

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
- community.postgresql collection (5.1.3).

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

Before the first complete deployment, follow the
[Laboratory Setup Guide](docs/lab-setup.md).

Create recovery snapshots, configure administrative
SSH keys and verify key-based access to both servers
before applying security restrictions.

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

### Service Deployment

Deploy the web server independently:

```bash
ansible-playbook playbooks/configure_web.yml
```

Deploy the database server independently:

```bash
ansible-playbook playbooks/configure_database.yml
```

### Service Verification

```bash
ansible-playbook playbooks/verify_web.yml
ansible-playbook playbooks/verify_database.yml
```

For browser access and database inspection, see the
[Laboratory Setup Guide](docs/lab-setup.md).

### Security Hardening

Apply security policies independently:

```bash
ansible-playbook playbooks/harden.yml
```

Individual security components can be deployed using tags:

```bash
ansible-playbook playbooks/harden.yml --tags ssh
ansible-playbook playbooks/harden.yml --tags firewall
ansible-playbook playbooks/harden.yml --tags updates
```

During the initial deployment, apply SSH and firewall
policies one server at a time and verify connectivity
before continuing.

Verify the implemented security controls:

```bash
ansible-playbook playbooks/verify_hardening.yml
```

All verification tasks are designed to inspect the
infrastructure without modifying its configuration.

## Configuration

The project uses the following configuration files:

| File | Purpose |
|------|---------|
| ansible.cfg | Global Ansible configuration |
| inventories/lab/hosts.yml | Server inventory |
| inventories/lab/group_vars/all.yml | Shared host variables |
| requirements.yml | Ansible collection dependencies |
| inventories/lab/group_vars/webservers.yml | Web server variables |
| inventories/lab/group_vars/dbservers.yml | Database server variables |
| roles/ | Reusable configuration roles |

### Common Variables

| Parameter | Default | Description |
|-----------|---------|-------------|
| lab_supported_distribution | Debian | Supported distribution |
| lab_supported_major_version | 13 | Supported major version |
| lab_timezone | Europe/Madrid | System timezone |
| lab_apt_cache_valid_time | 3600 | APT cache validity in seconds |
| lab_common_packages | Package list | Required system packages |

### Security Variables

| Parameter | Default | Description |
|-----------|---------|-------------|
| hardening_controller_ip | 10.77.77.10 | Authorized control node address |
| hardening_ssh_port | 22 | SSH listening port |
| hardening_ssh_max_auth_tries | 4 | Maximum authentication attempts |
| hardening_ssh_login_grace_time | 30 | Login grace period in seconds |
| hardening_ssh_allowed_users | salvador, ansible | Authorized SSH users |
| hardening_firewall_nat_interface | enp0s3 | NAT network interface |
| hardening_firewall_lab_interface | enp0s8 | Internal network interface |
| hardening_firewall_allow_http | false | Allow HTTP from control node |
| hardening_firewall_http_port | 80 | Allowed HTTP port |
| hardening_apt_update_interval_days | 1 | Package list refresh interval |
| hardening_unattended_upgrade_interval_days | 1 | Security update interval |

The default security variables are defined in
`roles/hardening/defaults/main.yml`.

HTTP access in enabled specifically for the web server
through `inventories/lab/group_vars/webservers.yml`.

Review network addresses, interface names and authorized
users before applying security policies in another environment.

## Project Structure

```text
ansible-infrastructure-lab/
├── docs/
│   └── lab-setup.md
├── inventories/
│   └── lab/
│       ├── group_vars/
│       │   ├── all.yml
│       │   ├── dbservers.yml
│       │   └── webservers.yml
│       └── hosts.yml
├── playbooks/
│   ├── bootstrap.yml
│   ├── check_connectivity.yml
│   ├── configure_database.yml
│   ├── configure_web.yml
│   ├── harden.yml
│   ├── site.yml
│   ├── verify.yml
│   ├── verify_baseline.yml
│   ├── verify_database.yml
│   ├── verify_hardening.yml
│   └── verify_web.yml
├── roles/
│   ├── common/
│   │   ├── defaults/
│   │   │   └── main.yml
│   │   ├── handlers/
│   │   │   └── main.yml
│   │   └── tasks/
│   │       └── main.yml
│   ├── hardening/
│   │   ├── defaults/
│   │   │   └── main.yml
│   │   ├── handlers/
│   │   │   └── main.yml
│   │   ├── tasks/
│   │   │   ├── firewall.yml
│   │   │   ├── main.yml
│   │   │   ├── ssh.yml
│   │   │   ├── updates.yml
│   │   │   ├── verify.yml
│   │   │   ├── verify_firewall.yml
│   │   │   ├── verify_ssh.yml
│   │   │   └── verify_updates.yml
│   │   └── templates/
│   │       ├── nftables.conf.j2
│   │       ├── sshd.conf.j2
│   │       └── unattended-upgrades.conf.j2
│   ├── nginx/
│   │   ├── defaults/
│   │   │   └── main.yml
│   │   ├── files/
│   │   │   └── style.css
│   │   ├── handlers/
│   │   │   └── main.yml
│   │   ├── tasks/
│   │   │   ├── main.yml
│   │   │   └── verify_security.yml
│   │   └── templates/
│   │       ├── index.html.j2
│   │       └── site.conf.j2
│   └── postgresql/
│       ├── defaults/
│       │   └── main.yml
│       ├── handlers/
│       │   └── main.yml
│       ├── tasks/
│       │   └── main.yml
│       └── templates/
│           └── lab.conf.j2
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
privileges through passwordless sudo and must be
treated as a root-equivalent account.

Private SSH keys and unencrypted credentials must never
be included in the repository.

SSH access to managed servers is restricted to authorized
users and the Ansible control node.

The nftables firewall manages a dedicated filtering table.
Firewall verification is limited to this managed table.

Automatic updates are restricted to Debian security origins.
System reboots and other package updates require manual
administration.

Nginx listens on the private network interface using HTTP.
HTTPS is not currently configured.

PostgreSQL is restricted to local connectivity.

Recovery snapshots and console access are recommended
before applying security policies.

Remote database authentication and additional server
hardening will be implemented in later development phases.

## Roadmap

- [x] Virtualized infrastructure.
- [x] Private network configuration.
- [x] SSH authentication.
- [x] Ansible inventory and configuration.
- [x] Connectivity verification.
- [x] Infrastructure configuration playbooks.
- [x] Baseline configuration verification.
- [x] Reusable Ansible roles.
- [x] Automated Nginx deployment.
- [x] Automated PostgreSQL deployment.
- [x] Jinja2 configuration templates.
- [x] Database inventory synchronization.
- [x] Service-specific verification playbooks.
- [x] SSH security hardening.
- [x] nftables firewall management.
- [x] Automated security verification.
- [x] Infrastructure deployment idempotence verification.
- [ ] Encrypted secrets management.
- [ ] Restricted remote database authentication.
- [ ] Automated regression testing.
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
