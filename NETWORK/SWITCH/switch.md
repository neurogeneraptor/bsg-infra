# Switching — L2 Topology

Three switches: CSS326 in the server room (managed, primary), D-Link DGS-1024D in the office (unmanaged, VLAN 10 workstations), plus two dedicated PoE switches for cameras and phones.

---

## CSS326-24G-2S+RM (server room)

| | |
|---|---|
| Model | MikroTik CSS326-24G-2S+RM |
| IP (mgmt) | 10.99.99.2 |
| Firmware | SwOS 2.18 |
| Uplink to router | SFP1 → NanoPi R3S eth1 (SFP trunk, all VLANs) |

### CSS326 Port Map

| Port | Device | VLAN (untagged) | VLAN (tagged) | Notes |
|---|---|---|---|---|
| SFP1 | NanoPi R3S (router) | — | 10,20,30,40,99 | trunk, SFP uplink |
| ether1 | Mriya NIC-A | — | 10,30,40,99 | LACP bond, trunk |
| ether2 | Mriya NIC-B | — | 10,30,40,99 | LACP bond, trunk |
| ether3 | Mriya BMC/IPMI | 99 | — | management untagged |
| ether4 | Pryvyd NIC | — | 10,30,99 | trunk |
| ether5 | Hostomel NIC | — | 10,99 | trunk |
| ether6 | D-Link DGS-1024D (office uplink) | — | 10,30,99 | trunk |
| ether7 | Javelin JetKVM | 99 | — | OOB |
| ether8 | APC Smart-UPS (SNMP) | 99 | — | |
| ether9 | MikroTik cAP ac ether1 | 99 | 10,20 | mgmt untagged + data/guest tagged, single port |
| ether10 | Phone PoE switch (Zyxel GS-108S) uplink | 30 | — | VLAN 30 untagged to unmanaged PoE switch |
| ether11 | Camera PoE switch uplink | 40 | — | VLAN 40 untagged to dedicated PoE switch |
| ether12 | — | — | — | reserved |
| ether13 | IT workstation | 10 | — | VLAN 10 untagged |
| ether14 | Server room printer | 10 | — | VLAN 10 untagged |
| ether15–22 | Office direct connections | 10 | — | VLAN 10 untagged; some active, some reserved |
| ether23–24 | Reserved | — | — | |
| SFP2 | Reserved | — | — | |

**Notes on Mriya LACP:** ether1 and ether2 form an 802.3ad LACP bond on Mriya. Both ports carry trunked VLANs 10, 30, 40, 99. Configured as a bonded bridge in Proxmox (bond0 → vmbr0).

**Notes on cAP ac:** MikroTik RBcAPGi-5acD2nD has a single gigabit ethernet port (ether1). VLAN 99 is untagged (management), VLANs 10 and 20 are tagged. All three VLANs carried on a single trunk to CSS326 ether9.

**Used: 14 active / 24 Cu + 1 SFP. Reserve: 10 Cu ports + 1 SFP.**

---

## D-Link DGS-1024D (office)

| | |
|---|---|
| Model | D-Link DGS-1024D (unmanaged L2 gigabit, 24-port) |
| IP (mgmt) | 10.99.99.3 |
| Uplink to CSS326 | port 1 → CSS326 ether6 |

> D-Link DGS-1024D is an unmanaged switch. It carries VLAN 10 (workstations) only — VLANs are enforced at CSS326 ether6 (trunk 10,30,99). Phones connect via a dedicated PoE switch on CSS326 ether10 (VLAN 30). The D-Link serves workstations only.

### D-Link DGS-1024D Port Map

| Port | Device | VLAN | Location |
|---|---|---|---|
| 1 | ← CSS326 ether6 (uplink) | trunk | server room |
| 2 | Reception PC #1 | 10 | reception |
| 3 | Reception PC #2 | 10 | reception |
| 4 | Director 1 PC | 10 | office 1 |
| 5 | Director 2 PC | 10 | office 2 |
| 6 | Engineer PC #1 | 10 | engineering dept |
| 7 | Engineer PC #2 | 10 | engineering dept |
| 8 | Engineer PC #3 | 10 | engineering dept |
| 9 | Engineer PC #4 | 10 | engineering dept |
| 10 | Engineer PC #5 | 10 | engineering dept |
| 11 | Technician PC #1 | 10 | technical dept |
| 12 | Technician PC #2 | 10 | technical dept |
| 13 | Technician PC #3 | 10 | technical dept |
| 14 | Technician PC #4 | 10 | technical dept |
| 15 | Technician PC #5 | 10 | technical dept |
| 16 | Accounting PC #1 | 10 | accounting |
| 17 | Accounting PC #2 | 10 | accounting |
| 18 | Accounting PC #3 | 10 | accounting |
| 19 | IT workstation (office) | 10 | IT |
| 20 | Accounting printer | 10 | accounting |
| 21–24 | Reserved | — | |

**Used: 20 / 24. Reserve: 4 ports.**

---

## Dedicated PoE Switches

### Phone PoE Switch — Zyxel GS-116A (16-port, VLAN 30)

Unmanaged PoE switch. Uplinks to CSS326 ether10 (VLAN 30 untagged). All ports carry VLAN 30 transparently.

| Port | Device | Extension |
|---|---|---|
| 1 | ← CSS326 ether10 (uplink) | — |
| 2 | Cisco SPA303 — Reception | 100 |
| 3 | Cisco SPA303 — Director 1 | 101 |
| 4 | Cisco SPA303 — Director 2 | 102 |
| 5 | Cisco SPA303 — Engineering #1 | 103 |
| 6 | Cisco SPA303 — Engineering #2 | 104 |
| 7 | Cisco SPA303 — Technical dept | 105 |
| 8 | Cisco SPA303 — Accounting | 106 |
| 9 | Cisco SPA303 — Meeting room | 107 |
| 10–16 | Reserved | — |

### Camera PoE Switch (16-port, VLAN 40)

Dedicated PoE switch for IP cameras. Uplinks to CSS326 ether11 (VLAN 40 untagged). All ports carry VLAN 40 transparently.

| Port | Device | IP | Location |
|---|---|---|---|
| 1 | ← CSS326 ether11 (uplink) | — | |
| 2 | Cam-01 | 10.40.40.11 | Reception — entry left |
| 3 | Cam-02 | 10.40.40.12 | Reception — entry right |
| 4 | Cam-03 | 10.40.40.13 | Corridor |
| 5 | Cam-04 | 10.40.40.14 | Server room |
| 6 | Cam-05 | 10.40.40.15 | Parking — entrance |
| 7 | Cam-06 | 10.40.40.16 | Parking — perimeter |
| 8 | Cam-07 | 10.40.40.17 | Warehouse |
| 9–16 | Reserved | — | |

---

## Summary

| Switch | Location | Total Ports | Used | Reserve |
|---|---|---|---|---|
| CSS326 | Server room | 24 Cu + 2 SFP | 14 Cu + 1 SFP | 10 Cu + 1 SFP |
| D-Link DGS-1024D | Office | 24 | 20 | 4 |
| Zyxel GS-108S | Server room / patch panel | 8 | 8 | 0 |
| Camera PoE switch | Server room | 16 | 8 | 8 |

---

## Topology (ASCII)

```
Internet
   |
NanoPi R3S "Aorta"  (OpenWrt 24.10)
   | SFP
   |
CSS326-24G-2S+RM  (server room, 10.99.99.2)
   |-- SFP1    -- NanoPi R3S (trunk all VLANs)
   |-- ether1  -- Mriya NIC-A (LACP bond, trunk 10,30,40,99)
   |-- ether2  -- Mriya NIC-B (LACP bond, trunk 10,30,40,99)
   |-- ether3  -- Mriya BMC/IPMI (VLAN 99 untagged)
   |-- ether4  -- Pryvyd NIC (trunk 10,30,99)
   |-- ether5  -- Hostomel NIC (trunk 10,99)
   |-- ether6  -- D-Link DGS-1024D (office, trunk 10,30,99)
   |               |-- port2-19 -- workstations (VLAN 10)
   |               `-- port20   -- accounting printer
   |-- ether7  -- Javelin JetKVM (VLAN 99)
   |-- ether8  -- APC Smart-UPS SNMP (VLAN 99)
   |-- ether9  -- MikroTik cAP ac (trunk 10,20; VLAN 99 untagged)
   |-- ether10 -- Phone PoE switch Zyxel GS-108S (VLAN 30 untagged)
   |               |-- port2-8  -- Cisco SPA303 phones (ext. 100-106)
   |-- ether11 -- Camera PoE switch (VLAN 40 untagged)
   |               |-- port2-8  -- Cameras 1-7 (10.40.40.11-17)
   |-- ether13 -- IT workstation (VLAN 10)
   |-- ether14 -- Server room printer (VLAN 10)
   `-- ether15-22 -- Office direct (VLAN 10, some active, some reserved)
```

---

## Planned Enhancements

- Add second CSS326 or managed switch if office expands beyond 24 workstations
- Document physical patch panel layout (room → patch panel → CSS326 port)
- Consider managed PoE switch for cameras to enable per-port VLAN enforcement
