# MikroTik cAP ac — Access Point

| | |
|---|---|
| Model | MikroTik cAP ac (RBcAPGi-5acD2nD) |
| IP (mgmt) | 10.99.99.4 |
| OS | RouterOS 7.x |
| Wi-Fi | 802.11ac (Wi-Fi 5) dual-band: 2.4 GHz + 5 GHz |
| Uplink | CSS326 ether9 — gigabit ethernet, trunk VLAN 10,20,99 |

---

## Wi-Fi Networks

| SSID | VLAN | Band | Security | Purpose |
|---|---|---|---|---|
| `BSG-Office` | 10 | 2.4 + 5 GHz | WPA2-PSK | Corporate Wi-Fi |
| `BSG-Guest` | 20 | 2.4 GHz | WPA2-PSK | Guest (isolated) |

- BSG-Office: access to VLAN 10, domain resources, internet
- BSG-Guest: internet only, fully isolated from all internal VLANs

---

## Disaster Plan — Backup Router

On NanoPi R3S failure, MikroTik cAP ac acts as a temporary router.

**Procedure (manual, ~5 minutes):**

1. Physically move the WAN cable (from ISP) from eth0 on NanoPi to ether1 on MikroTik cAP ac.
2. Load the disaster config on MikroTik:
   ```
   /system backup load name=disasterplan
   ```
3. MikroTik brings up a bridge and spoofs WAN MAC to `3E:82:37:F5:6F:DA` — the ISP issues an IP to the known MAC.
4. Internet restored. DHCP and firewall run in simplified mode.

**Limitations in disaster mode:**
- VLAN segmentation is partially simplified (cameras and phones may share a segment)
- Port forwarding (RDP, mail) must be reconfigured manually

The `disasterplan.backup` file is updated on every configuration change.

> This is a manual procedure — no automatic failover.

---

## Monitoring

Monitored via SNMP v2c from VLAN 99.

Checks: uptime, CPU, memory, interface RX/TX, associated client count.

---

## Planned Enhancements

- Add second AP for redundancy and improved coverage in the technical department
- Keep `disasterplan.backup` synchronized after each RouterOS configuration change
