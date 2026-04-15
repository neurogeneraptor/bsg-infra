# BSG-Plus Infrastructure — IT Documentation

Infrastructure documentation for BSG-Plus (Business Service Group Plus), St. Petersburg. Urban infrastructure services company. Covers network, server cluster, services, telephony, backup, and recovery procedures.

---

## Infrastructure Overview

| Category | Details |
|---|---|
| Hypervisor | Proxmox VE 8.x, 3-node cluster "Nebo" |
| Physical servers | 3 × Intel Xeon (Mriya 256 GB / Pryvyd 64 GB / Hostomel 32 GB) |
| Total vCPU | 56 (32 + 16 + 8) |
| Total RAM | 352 GB ECC DDR4 |
| Storage | ZFS (mirror on Mriya, single on Pryvyd/Hostomel) |
| VMs | 11 running VMs across all nodes |
| Network | MikroTik CSS326 (server room) + D-Link DGS-1024D (office), 5 VLANs |
| Router | FriendlyElec NanoPi R3S, OpenWrt 24.10 |
| Wi-Fi | MikroTik cAP ac (RBcAPGi-5acD2nD), 802.11ac dual-band, gigabit uplink |
| Workstations | ~18 Windows workstations, 8 IP phones (Cisco SPA303) |
| Cameras | 7 × IP cameras, Shinobi NVR, ~24-day retention |
| Backup | 2 × Proxmox Backup Server (Mriya + Hostomel) |
| Monitoring | Zabbix 7.0 LTS + Grafana 10.x |
| VPN (staff) | WireGuard, 3 remote users → RDS |
| VPN (admin) | Tailscale subnet router, full 10.0.0.0/8 |

---

## Network Topology

```
Internet (203.0.113.10/27)
    |
[FriendlyElec NanoPi R3S "Aorta"]  OpenWrt 24.10
    | trunk (VLANs 10,20,30,40,99)  SFP
    |
[MikroTik CSS326-24G-2S+RM]  server room  10.99.99.2
    |-- SFP1    : NanoPi R3S uplink (trunk all VLANs)
    |-- ether1  : Mriya NIC-A (LACP bond, trunk 10,30,40,99)
    |-- ether2  : Mriya NIC-B (LACP bond, trunk 10,30,40,99)
    |-- ether3  : Mriya BMC/IPMI (VLAN 99 untagged)
    |-- ether4  : Pryvyd NIC (trunk 10,30,99)
    |-- ether5  : Hostomel NIC (trunk 10,99)
    |-- ether6  : D-Link DGS-1024D uplink (trunk 10,30,99)
    |-- ether7  : Javelin JetKVM (VLAN 99)
    |-- ether8  : APC Smart-UPS SNMP (VLAN 99)
    |-- ether9  : MikroTik cAP ac (VLAN 99 untagged + 10,20 tagged)
    |-- ether10 : Phone PoE switch — Zyxel GS-108S (VLAN 30 untagged)
    |-- ether11 : Camera PoE switch (VLAN 40 untagged)
    |-- ether13 : IT workstation (VLAN 10)
    |-- ether14 : Server room printer (VLAN 10)
    |-- ether15-22: Office direct (VLAN 10)
    |-- ether23-24: Reserved
    |
[D-Link DGS-1024D]  office  10.99.99.3  (unmanaged, VLAN 10 only)
    |-- port1   : uplink to CSS326 ether6
    |-- port2-19: workstations (VLAN 10)
    |-- port20  : accounting printer
    |-- port21-24: reserved
```

---

## VLAN Map

| VLAN | Subnet | Purpose |
|---|---|---|
| 10 | 10.10.10.0/24 | Windows: servers, workstations, printers |
| 20 | 10.20.20.0/24 | Guest Wi-Fi (isolated) |
| 30 | 10.30.30.0/24 | VoIP / telephony |
| 40 | 10.40.40.0/24 | IP cameras / NVR |
| 99 | 10.99.99.0/24 | Management: PVE, monitoring, OOB |

---

## Services

| Service | Stack | Access |
|---|---|---|
| Active Directory | Windows Server 2025, domain `bsgp.local` | VLAN 10 |
| RDP / RemoteApp | Windows Server 2025, 3x RDS CAL | WireGuard VPN → 10.10.10.110:3389 |
| IP Telephony | FusionPBX (Debian), 8 × Cisco SPA303, Telphin SIP trunk | VLAN 30 |
| Video Surveillance | Shinobi NVR (Debian), 7 cameras, 2 TB WD Purple | http://10.40.40.40:8080 |
| Monitoring | Zabbix 7.0 + Grafana 10.x | http://10.99.99.117:8080 |
| Backup | Proxmox Backup Server × 2 | https://10.99.99.114:8007 / https://10.99.99.120:8007 |
| VPN (staff) | WireGuard, VM 115, port 51820/UDP | 3 remote clients → RDS |
| VPN (admin) | Tailscale, subnet 10.0.0.0/8 | Full infrastructure access |
| Corporate mail | iRedMail (Debian), `@bsg-plus.ru` | SMTP/IMAP, SOGo webmail |
| OOB | Javelin JetKVM | http://10.99.99.99 / Tailscale |

---

## Technology Stack

- **Hypervisor:** Proxmox VE 8.x (Linux 6.x kernel)
- **Storage:** ZFS (mirror + L2ARC/ZIL on Mriya, single vdev on Pryvyd/Hostomel)
- **HA/Replication:** Proxmox HA Manager + ZFS send/receive (15-min intervals)
- **Backup:** Proxmox Backup Server 3.x (dual instance, offsite-class separation)
- **Network OS:** OpenWrt 24.10 (router), MikroTik RouterOS 7.x (AP), SwOS 2.18 (switch)
- **Directory:** Windows Server 2025, Active Directory, DNS/DHCP
- **Telephony:** FusionPBX + FreeSWITCH, Cisco SPA303, Telphin SIP trunk
- **Monitoring:** Zabbix 7.0 LTS, Grafana 10.x, SNMP v2c, Zabbix Agent
- **Automation:** Ansible (Zabbix agent deployment, Ansible Vault for credentials)
- **VPN:** WireGuard (staff), Tailscale (admin subnet router)
- **Mail:** iRedMail 1.7 (Postfix + Dovecot + SOGo + ClamAV + SpamAssassin)
- **Video:** Shinobi Pro NVR, RTSP/1080p cameras

---

## Navigation

| Document | Description |
|---|---|
| [INDEX.md](INDEX.md) | Full IP map, VM inventory, all cross-references |
| [PROXMOX/cluster.md](PROXMOX/cluster.md) | Cluster config, HA, replication, failure scenarios |
| [PROXMOX/nodes/mriya.md](PROXMOX/nodes/mriya.md) | Primary node — all production VMs |
| [PROXMOX/nodes/pryvyd.md](PROXMOX/nodes/pryvyd.md) | HA master, replication target |
| [PROXMOX/nodes/hostomel.md](PROXMOX/nodes/hostomel.md) | DC-2, PBS-2 secondary backup |
| [NETWORK/ROUTER/router.md](NETWORK/ROUTER/router.md) | Router, VLANs, firewall, port forwards |
| [NETWORK/SWITCH/switch.md](NETWORK/SWITCH/switch.md) | L2 topology, port map |
| [NETWORK/AP/ap.md](NETWORK/AP/ap.md) | Wi-Fi AP, disaster bridge procedure |
| [SERVICES/windows-server.md](SERVICES/windows-server.md) | AD, DNS, DHCP, GPO, file shares |
| [SERVICES/pbs.md](SERVICES/pbs.md) | Backup jobs, retention, restore procedures |
| [SERVICES/zabbix.md](SERVICES/zabbix.md) | Monitoring coverage, alerting, dashboards |
| [SERVICES/fusionpbx.md](SERVICES/fusionpbx.md) | IP PBX, SIP trunk, dial plan |
| [SERVICES/mail.md](SERVICES/mail.md) | Corporate mail, iRedMail, DNS records |
| [SERVICES/wireguard.md](SERVICES/wireguard.md) | Staff VPN |
| [SERVICES/tailscale.md](SERVICES/tailscale.md) | Admin VPN, subnet router |
| [SERVICES/nvr.md](SERVICES/nvr.md) | Video surveillance, cameras, retention |
| [ADMIN/ansible.md](ADMIN/ansible.md) | Ansible automation, Zabbix agent deployment |

---

*April 2026. BSG-Plus IT Department.*
