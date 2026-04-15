# INDEX — BSG-Plus Infrastructure

Full infrastructure map: IPs, statuses, links to all documentation.

---

## Network

| Device | IP | VLAN | Documentation |
|---|---|---|---|
| NanoPi R3S (router "Aorta") | 203.0.113.10 (WAN) / 10.99.99.1 (mgmt) | — | [router.md](NETWORK/ROUTER/router.md) |
| MikroTik CSS326-24G-2S+RM (server switch) | 10.99.99.2 | 99 | [switch.md](NETWORK/SWITCH/switch.md) |
| D-Link DGS-1024D (office switch) | 10.99.99.3 | 99 | [switch.md](NETWORK/SWITCH/switch.md) |
| MikroTik cAP ac RBcAPGi-5acD2nD (AP) | 10.99.99.4 | 99 | [ap.md](NETWORK/AP/ap.md) |

### VLAN Table

| VLAN | Subnet | Purpose |
|---|---|---|
| 10 | 10.10.10.0/24 | Windows: servers, workstations, printers |
| 20 | 10.20.20.0/24 | Guest Wi-Fi (isolated) |
| 30 | 10.30.30.0/24 | VoIP / telephony |
| 40 | 10.40.40.0/24 | IP cameras / NVR |
| 99 | 10.99.99.0/24 | Management: PVE, monitoring, OOB |

---

## Proxmox Cluster "Nebo"

| Node | IP (mgmt) | RAM | vCPU | Role | Documentation |
|---|---|---|---|---|---|
| Mriya | 10.99.99.111 | 256 GB | 32 | Primary, all production VMs | [mriya.md](PROXMOX/nodes/mriya.md) |
| Pryvyd | 10.99.99.112 | 64 GB | 16 | HA master, replication target | [pryvyd.md](PROXMOX/nodes/pryvyd.md) |
| Hostomel | 10.99.99.113 | 32 GB | 8 | DC-2, PBS-2 secondary | [hostomel.md](PROXMOX/nodes/hostomel.md) |

### Node Storage

| Node | Pool | Type | Disks | Usable |
|---|---|---|---|---|
| Mriya | rpool | ZFS mirror | 2 × 8 TB SATA + NVMe L2ARC/ZIL | ~7.2 TB |
| Pryvyd | rpool | ZFS single | 1 × 8 TB SATA | ~7.3 TB |
| Hostomel | rpool | ZFS mirror | 2 × 240 GB MSI Spatium S270 2.5" SATA SSD | ~220 GB |

---

## VMs / Services

### Windows

| VM | VMID | Node | IP | Description | Status |
|---|---|---|---|---|---|
| DC-1 | 100 | Mriya | 10.10.10.10 | AD, DNS, DHCP, SYSVOL — PDC | HA |
| DC-2 | 101 | Hostomel | 10.10.10.11 | AD replica, secondary DNS | active |
| RDS | 110 | Mriya | 10.10.10.110 | RemoteApp, file server | HA |

### Linux / Infrastructure

| VM | VMID | Node | IP | Description | Status | Documentation |
|---|---|---|---|---|---|---|
| PBS | 113 | Mriya | 10.99.99.114 | Proxmox Backup Server (primary) | active | [pbs.md](SERVICES/pbs.md) |
| Shinobi NVR | 116 | Mriya | 10.40.40.40 | IP video surveillance, 2 TB | active | [nvr.md](SERVICES/nvr.md) |
| WireGuard | 115 | Mriya | 10.10.10.115 | Staff VPN | HA | [wireguard.md](SERVICES/wireguard.md) |
| Tailscale | 128 | Pryvyd | 10.99.99.116 | Admin subnet router | active | [tailscale.md](SERVICES/tailscale.md) |
| Zabbix+Grafana | 117 | Mriya | 10.99.99.117 | Monitoring + dashboards | active | [zabbix.md](SERVICES/zabbix.md) |
| FusionPBX | 114 | Mriya | 10.30.30.30 | IP PBX, Telphin SIP trunk | HA | [fusionpbx.md](SERVICES/fusionpbx.md) |
| Mail (iRedMail) | 119 | Mriya | 10.10.10.119 | Corporate mail @bsg-plus.ru | active | [mail.md](SERVICES/mail.md) |
| PBS-2 | 133 | Hostomel | 10.99.99.120 | Proxmox Backup Server (secondary), 2 TB | active | [pbs.md](SERVICES/pbs.md) |

---

## Network Nodes (Windows, VLAN 10)

| Host | IP | Description |
|---|---|---|
| DC-1 | 10.10.10.10 | Domain Controller 1 (PDC) |
| DC-2 | 10.10.10.11 | Domain Controller 2 (replica) |
| RDS | 10.10.10.110 | Remote Desktop / file server |
| Mail | 10.10.10.119 | Mail server (SMTP/IMAP) |
| WireGuard | 10.10.10.115 | VPN concentrator |

---

## Telephony (VLAN 30)

| Device | IP | Extension | Location |
|---|---|---|---|
| FusionPBX | 10.30.30.30 | — | PBX |
| Cisco SPA303 #1 | 10.30.30.100 | 100 | Reception |
| Cisco SPA303 #2 | 10.30.30.101 | 101 | Director's office 1 |
| Cisco SPA303 #3 | 10.30.30.102 | 102 | Director's office 2 |
| Cisco SPA303 #4 | 10.30.30.103 | 103 | Engineering dept #1 |
| Cisco SPA303 #5 | 10.30.30.104 | 104 | Engineering dept #2 |
| Cisco SPA303 #6 | 10.30.30.105 | 105 | Technical dept |
| Cisco SPA303 #7 | 10.30.30.106 | 106 | Accounting |
| Cisco SPA303 #8 | 10.30.30.107 | 107 | Meeting room |

SIP trunk: **Telphin**, St. Petersburg. DID: +7 (812) XXXXXXX.

---

## Cameras (VLAN 40)

| Camera | IP | Location | Resolution |
|---|---|---|---|
| Cam-01 | 10.40.40.11 | Reception — entry left | 1080p |
| Cam-02 | 10.40.40.12 | Reception — entry right | 1080p |
| Cam-03 | 10.40.40.13 | Corridor | 1080p |
| Cam-04 | 10.40.40.14 | Server room | 1080p |
| Cam-05 | 10.40.40.15 | Parking — entrance | 1080p |
| Cam-06 | 10.40.40.16 | Parking — perimeter | 1080p |
| Cam-07 | 10.40.40.17 | Warehouse | 720p |
| Shinobi NVR | 10.40.40.40 | VM on Mriya, 2 TB ≈ 24-day retention | — |

---

## Management (VLAN 99)

| Host | IP | Description |
|---|---|---|
| Router (mgmt) | 10.99.99.1 | NanoPi R3S |
| CSS326 | 10.99.99.2 | Server room switch |
| D-Link DGS-1024D | 10.99.99.3 | Office switch |
| MikroTik cAP ac | 10.99.99.4 | Wi-Fi AP |
| APC Smart-UPS | 10.99.99.5 | SNMP UPS monitoring |
| Mriya (PVE) | 10.99.99.111 | Proxmox node |
| Pryvyd (PVE) | 10.99.99.112 | Proxmox node |
| Hostomel (PVE) | 10.99.99.113 | Proxmox node |
| PBS (Mriya) | 10.99.99.114 | Proxmox Backup Server (VM 113) |
| PBS-2 (Hostomel) | 10.99.99.120 | PBS secondary (VM 133) |
| Zabbix+Grafana | 10.99.99.117 | Monitoring |
| Javelin JetKVM | 10.99.99.99 | OOB — connected to Pryvyd by default |

---

## OOB / Out-of-Band

| Device | IP | Method | Notes |
|---|---|---|---|
| Javelin JetKVM | 10.99.99.99 / Tailscale | KVM-over-IP | Default target: Pryvyd. For Hostomel — move cable manually. |
| Mriya BMC (IPMI) | — | L2, inaccessible | No VLAN tagging on BMC interface. JetKVM is primary OOB. |
| Hostomel BMC (IPMI) | — | L2, inaccessible | Same limitation. JetKVM fallback. |

---

## Tailscale Nodes

| Device | Tailscale IP | Host | Notes |
|---|---|---|---|
| Subnet router (VM 128) | 100.x.x.x | Pryvyd | Advertises 10.0.0.0/8 |
| NanoPi R3S | 100.x.x.x | Router | Direct access |
| Javelin JetKVM | 100.x.x.x | OOB | Available even during network issues |
| Admin mobile | 100.x.x.x | Mobile | Admin exit node |

Subnet: `10.0.0.0/8` — full infrastructure access via Tailscale.

---

## Backup Jobs Summary

| Job | Schedule | Source VMs | Target | Retention |
|---|---|---|---|---|
| Critical-daily | Daily 02:00 | DC-1 (100), DC-2 (101) | PBS + PBS-2 | 7 days |
| Standard-weekly | Sun 04:00 | RDS (110), FusionPBX (114), Shinobi (116), Zabbix (117) | PBS | 4 weeks |
| Infra-monthly | 1st of month 03:00 | WireGuard (115), Tailscale (128), Mail (119) | PBS-2 | 3 months |
| DC1-offsite | Daily 04:00 | DC-1 (100) | PBS-2 (Hostomel) | 2 points |

---

## Monitoring Coverage

| Host | Method | Status |
|---|---|---|
| All Linux VMs | Zabbix Agent | active |
| DC-1, DC-2, RDS | Zabbix Agent (Windows) | active |
| NanoPi R3S | Zabbix Agent (opkg) | active |
| CSS326 | SNMP v2c | active |
| D-Link DGS-1024D | ICMP ping | active |
| MikroTik cAP ac | SNMP v2c | active |
| APC Smart-UPS | SNMP v2c | active |
| Cameras 1–7 | ICMP ping | active |

Alerting: Telegram → Email → Phone call (FusionPBX, Disaster severity only).

---

## Planned Enhancements

- Deploy LAPS for local account management on workstations
- Add second AP for coverage redundancy in technical department
- Configure Ansible Vault for all inventory credentials
- Expand Zabbix with FusionPBX dashboard (active calls, SIP trunk status)
- Implement Ansible playbook for OS patching across Linux VMs

---

*April 2026.*
