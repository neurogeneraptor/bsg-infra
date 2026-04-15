# Zabbix 7.0 + Grafana — Monitoring

| | |
|---|---|
| VM | 117 |
| IP | 10.99.99.117 |
| Node | Mriya |
| OS | Debian 12 |
| Zabbix | 7.0 LTS |
| Grafana | 10.x |
| Zabbix UI | http://10.99.99.117:8080 |
| Grafana UI | http://10.99.99.117:3000 |

---

## Monitoring Coverage

| Host | Method | Template |
|---|---|---|
| Mriya (PVE) | Zabbix Agent | Linux by Zabbix agent + Proxmox template |
| Pryvyd (PVE) | Zabbix Agent | Linux by Zabbix agent + Proxmox template |
| Hostomel (PVE) | Zabbix Agent | Linux by Zabbix agent + Proxmox template |
| DC-1 | Zabbix Agent (Windows) | Windows Server by Zabbix agent |
| DC-2 | Zabbix Agent (Windows) | Windows Server by Zabbix agent |
| RDS | Zabbix Agent (Windows) | Windows Server by Zabbix agent |
| PBS | Zabbix Agent | Linux by Zabbix agent |
| PBS-2 | Zabbix Agent | Linux by Zabbix agent |
| FusionPBX | Zabbix Agent | Linux by Zabbix agent |
| Shinobi NVR | Zabbix Agent | Linux by Zabbix agent |
| WireGuard | Zabbix Agent | Linux by Zabbix agent |
| Tailscale | Zabbix Agent | Linux by Zabbix agent |
| Mail (iRedMail) | Zabbix Agent | Linux by Zabbix agent |
| NanoPi R3S | Zabbix Agent (opkg) | Linux by Zabbix agent |
| CSS326 | SNMP v2c | MikroTik SwOS by SNMP |
| D-Link DGS-1024D | ICMP ping | Unmanaged switch — ping only |
| MikroTik cAP ac | SNMP v2c | MikroTik RouterOS by SNMP |
| APC Smart-UPS | SNMP v2c | APC UPS by SNMP |
| Cameras 1–7 | ICMP ping | ICMP ping check |

---

## Alerting

Three channels in priority order:

### 1. Telegram

MediaType: Telegram Bot. Fires on `severity >= Warning`.

```
Bot Token: stored in Zabbix -> Administration -> Media types -> Telegram
Chat ID: admin personal chat
```

### 2. Email

MediaType: Email (SMTP relay via iRedMail).

```
From:    alerts@bsg-plus.ru
SMTP:    10.10.10.119:587 (STARTTLS)
To:      it-admin@bsg-plus.ru (and directors for Critical/Disaster)
```

Levels: `severity >= Warning`.

### 3. Phone Call via FusionPBX

MediaType: Script (`/usr/lib/zabbix/alertscripts/fusionpbx-call.sh`).
Script makes an API call to FusionPBX which initiates an outbound call to the admin mobile (extension 200, Linphone).

Levels: `Disaster` only.

---

## Key Triggers

| Trigger | Severity | Alert Channel |
|---|---|---|
| Host unreachable | High | TG + Email |
| CPU > 90% (5 min) | Warning | TG |
| RAM < 10% free | Warning | TG |
| Disk < 15% free | Average | TG + Email |
| ZFS pool DEGRADED | Disaster | TG + Email + Call |
| UPS on battery | High | TG + Email |
| UPS battery < 30% | Disaster | TG + Email + Call |
| HA VM not running | Disaster | TG + Email + Call |
| Replication failed | High | TG + Email |
| PBS backup job failed | High | TG + Email |

---

## Grafana

Datasource: Zabbix plugin (Alexanderzobnin, official).

Dashboards:
- **Zabbix — full server status** — all hosts, CPU, RAM, Disk, Network
- **UPS Power** — UPS state, load, battery charge

---

## Ansible — Agent Deployment

Zabbix Agent is deployed via Ansible playbook on all Linux VMs:

```bash
cd /root/ansible
ansible-playbook -i inventory.ini zabbix-agent/playbook.yml
```

Windows VMs: agent installed manually (Ansible Windows support not configured).

---

## Planned Enhancements

- Add FusionPBX dashboard (active calls, SIP trunk status)
- Configure auto-discovery for new VMs
- Implement external watchdog for Zabbix itself
