# Router "Aorta" — FriendlyElec NanoPi R3S

| | |
|---|---|
| Model | FriendlyElec NanoPi R3S |
| Platform | Rockchip RK3328 / armv8 |
| OS | OpenWrt 24.10.5 r29087-d9c5716d1d |
| WAN MAC | 3E:82:37:F5:6F:DA (eth0) |
| LAN MAC | 3E:82:37:F5:6F:DB (eth1 / br-lan) |
| WAN IP | 203.0.113.10/27 (ISP-assigned, statically bound by MAC) |
| LAN / mgmt IP | 10.99.99.1 |
| Switch | [CSS326 ether1](../SWITCH/switch.md) |

---

## Interfaces / VLAN Map

| Interface | Device | VLAN | Subnet | Gateway | Purpose |
|---|---|---|---|---|---|
| win | br-lan.10 | 10 | 10.10.10.0/24 | 10.10.10.1 | Office (Windows, RDP) |
| silly | br-lan.20 | 20 | 10.20.20.0/24 | 10.20.20.1 | Guest Wi-Fi (quarantine) |
| call | br-lan.30 | 30 | 10.30.30.0/24 | 10.30.30.1 | VoIP / telephony |
| camera | br-lan.40 | 40 | 10.40.40.0/24 | 10.40.40.1 | Cameras (Shinobi) |
| mgmt | br-lan.99 | 99 | 10.99.99.0/24 | 10.99.99.1 | Management (PVE, Zabbix, OOB) |
| wan | eth0 | — | 203.0.113.10/27 | 203.0.113.1 | WAN (ISP "Aorta") |

> Interface `silly` — OpenWrt internal name for the Quarantine zone (VLAN 20 / Guest Wi-Fi).

---

## Firewall Zones

Global defaults: Input=**reject**, Output=**accept**, Forward=**reject**. SYN-flood protection enabled.

| Zone | Forwards to | Input | Masquerade | Notes |
|---|---|---|---|---|
| wan | — | reject | yes | Internet |
| Management | wan, Office | accept | — | Full access, input=accept |
| Office | wan | reject | — | Internet only |
| Camera | wan | reject | — | Internet only |
| Phones | wan | reject | — | Internet only |
| Quarantine | wan | reject | — | Internet only, isolated from all internal zones |

> Management is the only zone with `input=accept`. All other zones block access to the router itself.

---

## Port Forwards

| Name | WAN Port | Destination | Internal Address | Port |
|---|---|---|---|---|
| RDP-Farm-Forward | 11993 | RDS RemoteApp | 10.10.10.110 | 3389 |
| Zabbix | 443 | Zabbix/Caddy | 10.99.99.117 | 443 |
| Mail-SMTP | 25 | iRedMail (SMTP) | 10.10.10.119 | 25 |
| Mail-IMAPS | 993 | iRedMail (IMAP TLS) | 10.10.10.119 | 993 |
| Mail-SMTPS | 587 | iRedMail (submission) | 10.10.10.119 | 587 |
| WireGuard | 51820/UDP | WireGuard VPN | 10.10.10.115 | 51820 |

---

## Traffic Rules (custom)

| Rule | From | To | Port | Action |
|---|---|---|---|---|
| Allow-SSH | WAN | router | 50022 | Accept |
| Allow-DNS | Office, Camera, Phones, Quarantine | router | 53 | Accept |
| Allow-DHCP-Client | Office, Camera, Phones, Quarantine | router | 67 | Accept |

> SSH from WAN on non-standard port 50022.
> Port 443 on WAN is forwarded to Zabbix, so direct router access on 443 is disabled.

---

## Zabbix Agent

Installed via opkg. Config `/etc/zabbix_agentd.conf`:

```
Server=10.99.99.117
ListenIP=10.99.99.1
ServerActive=10.99.99.117
Hostname=NanoPi-R3S
```

> OpenWrt is not managed by Ansible — agent configured manually.

---

## Disaster Plan — Backup Router

On NanoPi R3S failure, internet is restored via MikroTik cAP ac.

**Procedure (manual, ~5 minutes):**

1. Move the WAN cable (from ISP) from eth0 on NanoPi into ether1 on MikroTik cAP ac.
2. On MikroTik, load config `disasterplan.backup`:
   ```
   /system backup load name=disasterplan
   ```
3. MikroTik brings up bridge, spoofs WAN MAC to `3E:82:37:F5:6F:DA` — ISP assigns IP to the known MAC.
4. Internet restored. DHCP and firewall operate in simplified mode.

**Limitations in disaster mode:**
- VLAN segmentation is partially simplified (cameras and phones may share a segment)
- Port forwarding (RDP, mail) must be reconfigured manually

Pre-loaded `disasterplan.backup` is updated on every RouterOS configuration change. See [ap.md](../AP/ap.md).

---

## Planned Enhancements

- Evaluate dedicated secondary public IP for mail port forwards
- Extend inter-VLAN firewall rule documentation as rules are added
