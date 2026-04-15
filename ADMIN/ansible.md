# Ansible — Automation

Ansible is used for mass deployment of Zabbix Agent across all Linux VMs.

---

## Inventory

File: `Ansible/zabbix-agent/inventory.ini`

```ini
[linux_vms]
pbs          ansible_host=10.99.99.114  ansible_user=root
nvr          ansible_host=10.40.40.40   ansible_user=root
wireguard    ansible_host=10.10.10.115  ansible_user=user  ansible_become=true
tailscale    ansible_host=10.99.99.116  ansible_user=root
zabbix       ansible_host=10.99.99.117  ansible_user=root
fusionpbx    ansible_host=10.30.30.30   ansible_user=root
mail         ansible_host=10.10.10.119  ansible_user=root
pbs2         ansible_host=10.99.99.120  ansible_user=root
```

Credentials are managed via Ansible Vault. Vault-encrypted variables are stored alongside the inventory. To run playbooks, provide the vault password:

```bash
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass
# or using a vault password file:
ansible-playbook -i inventory.ini playbook.yml --vault-password-file ~/.vault_pass
```

---

## Playbook — Zabbix Agent

```bash
cd /root/ansible
ansible-playbook -i zabbix-agent/inventory.ini zabbix-agent/playbook.yml
```

What the playbook does:
- Installs `zabbix-agent` from the official Zabbix repository
- Writes `/etc/zabbix/zabbix_agentd.conf` (Server, ServerActive, Hostname)
- Enables and starts the service: `systemctl enable --now zabbix-agent`

---

## Not Managed by Ansible

- **OpenWrt (NanoPi R3S)** — opkg package manager, standard Ansible modules not supported. Agent configured manually.
- **Windows VMs (DC-1, DC-2, RDS)** — Windows Ansible connectivity not configured. Agent installed manually via RDP.
- **Proxmox nodes** — Zabbix Agent installed manually (`apt`) on the hypervisor OS to avoid overlap with VM management.

---

## Planned Enhancements

- Expand Ansible to configure UFW firewall rules on Linux VMs
- Add OS patching playbook (`apt update && apt upgrade`)
- Migrate all inventory credentials to Ansible Vault (in progress)
