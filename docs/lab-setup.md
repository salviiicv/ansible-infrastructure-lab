# Laboratory Setup

## 1. Virtual Machines

The laboratory consists of three independent Debian 13
virtual machines running on VirtualBox.

| Host | RAM | vCPU | Disk |
|------|-----|------|------|
| asir-lab | 4096 MB | 2 | 40 GB |
| web01 | 2048 MB | 1 | 20 GB |
| db01 | 2048 MB | 1 | 20 GB |

Managed servers use a minimal Debian installation with
OpenSSH Server and standard system utilities.

## 2. Network Configuration

Each virtual machine uses two network adapters:

- Adapter 1: NAT.
- Adapter 2: Internal Network.

Internal network name: `ansible-lab`.

| Host | Internal IP Address |
|------|---------------------|
| asir-lab | 10.77.77.10/24 |
| web01 | 10.77.77.20/24 |
| db01 | 10.77.77.30/24 |

Identify available network interfaces:

```bash
ip -br a
```

On systems using ifupdown, create the following file:

```text
/etc/network/interfaces.d/ansible-lab
```

Example configuration for web01:

```text
auto enp0s8
iface enp0s8 inet static
	address 10.77.77.20/24
```

Adjust the interface name and IP address for each machine.

Activate the interface:

```bash
sudo ifup enp0s8
```

The internal interface does not require a default gateway.
Internet connectivity remains available through NAT.

## 3. Hostname Resolution

Add the following entries to `/etc/hosts` on the controller:

```text
10.77.77.20	web01.lab.internal	web01
10.77.77.30	db01.lab.internal	db01
```

Verify connection:

```bash
ping -c 3 web01
ping -c 3 db01
```

## 4. Remote Administration

The controller can be accessed from Windows using a
VirtualBox NAT port forwarding rule.

| Parameter | Value |
|-----------|-------|
| Protocol | TCP |
| Host IP | 127.0.0.1 |
| Host Port | 2222 |
| Guest Port | 22 |

Connect to the controller:

```powershell
ssh -p 2222 salvador@127.0.0.1
```

Access managed servers through the controller:

```powershell
ssh -J salvador@127.0.0.1:2222 salvador@10.77.77.20
```

Managed servers do not require individual NAT port
forwarding rules.

Verify SSH host key fingerprints before accepting
new connections.

## 5. Automation User

On each managed server, create a dedicated automation
account with password authentication disabled:

```bash
sudo adduser --disabled-password --gecos "Ansible Automation" ansible
```

Generate a dedicated SSH key on the controller:

```bash
ssh-keygen -t ed25519 -a 64 \
	-f ~/.ssh/ansible_lab_ed25519 \
	-C "ansible-infrastructure-lab"
```

Protect the private key with a passphrase.

Transfer only the public key to the managed servers:

```bash
scp ~/.ssh/ansible_lab_ed25519.pub salvador@10.77.77.20:~/
scp ~/.ssh/ansible_lab_ed25519.pub salvador@10.77.77.30:~/
```

On each managed server:

```bash
sudo install -d -m 700 -o ansible -g ansible /home/ansible/.ssh

sudo install -m 600 -o ansible -g ansible \
	~/ansible_lab_ed25519.pub \
	/home/ansible/.ssh/authorized_keys

rm ~/ansible_lab_ed25519.pub
```

Restrict the authorized key to the controller address
by adding the following options before the public key
on the same line:

```text
from="10.77.77.10",restrict,pty
```

## 6. Privilege Escalation

Create a dedicated sudoers configuration on each
managed server:

```bash
sudo visudo -f /etc/sudoers.d/90-ansible
```

Add:

```text
ansible ALL=(root) NOPASSWD: ALL
```

On databse servers, Ansible must also be allowed to
execute tasks as the PostgreSQL system account.

Use the following sudoers configuration on db01 instead:

```text
ansible ALL=(root,postgres) NOPASSWD: ALL
```

The web servers retains the original root-only RunAs
configuration.

Apply the required ownership and permissions:

```bash
sudo chown root:root /etc/sudoers.d/90-ansible
sudo chmod 440 /etc/sudoers.d/90-ansible
sudo visudo -c
```

Passwordless sudo grants root-equivalent privileges
to the automation account.

This configuration is intended exclusively for the
controlled laboratory environment.

## 7. Infrastructure Validation

Start the SSH agent on the controller:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/ansible_lab_ed25519
```

From the project directory, verify the inventory:

```bash
ansible-inventory --graph
```

Verify SSH and Python connectivity:

```bash
ansible all -m ansible.builtin.ping
```

Execute the connectivity validation playbook:

```bash
ansible-playbook playbooks/check_connectivity.yml
```

Both managed servers should complete all checks
without unreachable hosts, failures or changes.

Private keys, passphrases and unencrypted credentials
must never be published.

## 8. Automated Baseline Configuration

Install the required Ansible collections on the controller:

```bash
ansible-galaxy collection install -r requirements.yml
```

The baseline configuration includes common system packages,
timezone management, Cron and time synchronization services.

Adjust the configuration variables in:

```text
inventories/lab/group_vars/all.yml
```

Apply the configuration:

```bash
ansible-playbook playbooks/bootstrap.yml
```

Verify the resulting infrastructure:

```bash
ansible-playbook playbooks/verify_baseline.yml
```

Run the configuration playbook again to validate idempotence.
With no configuration changes required and a valid APT cache,
both servers should report zero changes.

The validation playbook checks the expected configuration
without performing automatic remediation.

## 9. Service Deployment

The infrastructure uses reusable Ansible roles to
configure Nginx and PostgreSQL services.

Deploy the services:

```bash
ansible-playbook playbooks/configure_web.yml
ansible-playbook playbooks/configure_database.yml
```

Verify the deployed services:

```bash
ansible-playbook playbooks/verify_web.yml
ansible-playbook playbooks/verify_database.yml
```

### Web Access

Access the website from the Windows host through an
SSH tunnel:

```powershell
ssh -N -L 127.0.0.1:8081:10.77.77.20:80 -p 2222 salvador@127.0.0.1
```

Open `http://localhost:8081` in a web browser.

Nginx listens on the private network interface.

### Database Access

PostgreSQL initially accepts connections only through
local interfaces and Unix sockets.

From db01, inspect the synchronized inventory:

```bash
sudo -u postgres psql -d infrastructure_lab \
	-c "SELECT * FROM public.managed_servers ORDER BY hostname;"
```

The database synchronization process inserts missing
records and updates existing records when required.

Removing a host from the Ansible inventory does not automatically delete its database record.

## 10. Security Hardening

The infrastructure includes automated security hardening
for managed Debian servers.

Before applying security policies:

- Create VirtualBox snapshots of both managed servers.
- Verify Ansible connectivity and privilege escalation.
- Configure administrative SSH key authentication.
- Keep VirtualBox console access available for recovery.

Security policies are applied only to managed servers.
The Ansible control node is not modified.

### Administrative SSH Access

Generate a dedicated administrative SSH key on Windows
if it does not already exist:

```powershell
ssh-keygen -t ed25519 -a 64 -f "$env:USERPROFILE\.ssh\asir_lab_admin_ed25519" -C "asir-lab-admin"
```

Protect the private key with a passphrase.

Before disabling password authentication, copy the public
key to both managed servers through the control node:

```powershell
scp -J salvador@127.0.0.1:2222 "$env:USERPROFILE\.ssh\asir_lab_admin_ed25519.pub" salvador@10.77.77.20:~/

scp -J salvador@127.0.0.1:2222 "$env:USERPROFILE\.ssh\asir_lab_admin_ed25519.pub" salvador@10.77.77.30:~/
```

On each managed server, authorize the administrative key:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
grep -qxF -- "$(cat ~/asir_lab_admin_ed25519.pub)" ~/.ssh_authorized_key || cat ~/asir_lab_admin_ed25519.pub >> ~/.ssh/authorized_keys
```

Verify administrative key authentication before proceeding.

Connect to the web server from Windows:

```powershell
ssh -J salvador@127.0.0.1:2222 -i "$env:USERPROFILE\.ssh\asir_lab_admin_ed25519" -o IdentitiesOnly=yes salvador@10.77.77.20
```

Connect to the database server:

```powershell
ssh -J salvador@127.0.0.1:2222 -i "$env:USERPROFILE\.ssh\asir_lab_admin_ed25519" -o IdentitiesOnly
=yes salvador@10.77.77.30
```

Never publish private SSH keys in the repository.

### SSH Hardening

Apply SSH security settings one server at a time:

```bash
ansible-playbook playbooks/harden.yml --limit web01 --tags ssh
```

Verify new administrative and Ansible SSH sessions
before continuing with the database server:

```bash
ansible-playbook playbooks/harden.yml --limit db01 --tags ssh
```

The SSH policy includes:

- Public key authentication.
- Disabled password and keyboard-interactive authentication.
- Disabled root login.
- User and source address restrictions.
- Disabled SSH forwarding on managed servers.
- Configuration validation and rollback on validation failure.

The control node retains its SSH forwarding capabilities
to support administrative access through the jump host

### Firewall Configuration

Deploy the nftables firewall one server at a time:

```bash
ansible-playbook playbooks/harden.yml --limit web01 --tags firewall
ansible-playbook playbooks/harden.yml --limit db01 --tags firewall
```

Verify connectivity after each deployment:

| Traffic | Policy |
|---------|--------|
| Loopback | Allow |
| Established and related connections | Allow |
| ICMP and ICMPv6 | Allow |
| DHCP traffic on NAT interface | Allow |
| SSH from control node | Allow |
| HTTP from control node to web01 | Allow |
| Other incoming connections | Drop |
| Forwarded connections | Drop |
| Outgoing connections | Allow |

The managed firewall table is named `infrastructure_lab`.

Inspect the active firewall:

```bash
sudo nft list table inet infrastructure_lab
```

PostgreSQL remains restricted to its local interfaces.

### Automatic Security Updates

Configure unattended security updates:

```bash
ansible-playbook playbooks/harden.yml --tags updates
```

Security updates are restricted to Debian security origins.
Automatic system reboots are disabled.

Other package updates and required system reboots must
be managed manually.

### Web Server Hardening

Deploy the hardened Nginx configuration:

```bash
ansible-playbook playbooks/configure_web.yml
```

The configuration includes HTTP security headers,
server version suppression, request size limits
and connection timeouts.

HTTP remains restricted to the private laboratory network
and is not intended for public deployment.

### Security Verification

Verify all implemented security controls:

```bash
ansible-playbook playbooks/verify_hardening.yml
```

Individual security components can be verified using tags:

```bash
ansible-playbook playbooks/verify_hardening.yml --tags ssh
ansible-playbook playbooks/verify_hardening.yml --tags firewall
ansible-playbook playbooks/verify_hardening.yml --tags updates
ansible-playbook playbooks/verify_hardening.yml --tags http
```

Run the complete infrastructure deployment and verification:

```bash
ansible-playbook playbooks/site.yml
ansible-playbook playbooks/verify.yml
```

Repeated deployments should produce no configuration
changes when the infrastructure is already compliant.

### Recovery and Troubleshooting

If administrative connectivity is lost, use the
VirtualBox console to inspect the affected server.

Validate the SSH configuration:

```bash
sudo sshd -t
```

Validate the firewall configuration without applying it:

```bash
sudo nft -c -f /etc/nftables.conf
```

Review the configuration and correct any errors before
reloading the affected service.

The deployment does not provide automatic recovery
from every possible connectivity failure.

If necessary, restore the pre-hardening VirtualBox
snapshot of the affected server.

The snapshots provide a recovery mechanism for this
isolated laboratory environment.
