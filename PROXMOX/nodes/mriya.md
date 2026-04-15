# Node: Mriya — 10.99.99.111

| | |
|---|---|
| Hostname | mriya |
| IP (mgmt) | 10.99.99.111 |
| Role | Primary node. All production VMs. |
| CPU | 2× Intel Xeon E5-2667 v4, 8c/16t per socket — 32 vCPU total |
| RAM | 256 GB DDR4 ECC |
| Storage | ZFS mirror: 2 × 8 TB SATA + NVMe L2ARC/ZIL cache |
| OS | Proxmox VE 8.x |
| Switch | [CSS326 ether3](../../NETWORK/SWITCH/switch.md) |

---

## VMs on this Node

| VMID | Name | IP | RAM | vCPU | HA |
|---|---|---|---|---|---|
| 100 | DC-1 | 10.10.10.10 | 6 GB | 2 | yes |
| 110 | RDS | 10.10.10.110 | 48 GB | 8 | yes |
| 113 | PBS | 10.99.99.114 | 4 GB | 2 | — |
| 116 | Shinobi NVR | 10.40.40.40 | 8 GB | 4 | — |
| 115 | WireGuard | 10.10.10.115 | 1 GB | 1 | yes |
| 117 | Zabbix+Grafana | 10.99.99.117 | 8 GB | 4 | — |
| 114 | FusionPBX | 10.30.30.30 | 4 GB | 2 | yes |
| 119 | Mail (iRedMail) | 10.10.10.119 | 4 GB | 2 | — |

**Total RAM allocated:** ~83 GB of 256 GB. Reserve for RDS sessions and peaks.

---

## ZFS Storage

```
NAME              STATE     READ WRITE CKSUM
rpool             ONLINE       0     0     0
  mirror-0        ONLINE       0     0     0
    sda           ONLINE       0     0     0   # 8 TB SATA
    sdb           ONLINE       0     0     0   # 8 TB SATA
  nvme0n1p4       -                            # L2ARC/ZIL cache
```

Pool usable capacity: ~7.2 TB (after mirror and overhead).

---

## Replication

Mriya → Pryvyd, every 15 minutes, VMs: 100, 110, 115, 114.
Configured via Proxmox GUI: Datacenter → Replication.

---

## Network

Two physical NICs (eth0, eth1) bonded via LACP (802.3ad), bond uplinks to CSS326 ether1+ether2. Bond configured as a VLAN-aware Linux bridge `vmbr0`.

```
auto bond0
iface bond0 inet manual
    bond-slaves eth0 eth1
    bond-miimon 100
    bond-mode 802.3ad
    bond-xmit-hash-policy layer2+3

auto vmbr0
iface vmbr0 inet manual
    bridge-ports bond0
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 2-4094
```

Mgmt IP assigned on VLAN 99: `vmbr0.99` → 10.99.99.111/24.

---

## BMC / IPMI

Onboard IPMI present but inaccessible over L2 due to lack of VLAN tagging on the BMC interface. OOB access via **Javelin JetKVM** (10.99.99.99). To use JetKVM with Mriya, physically move the cable from Pryvyd.

---

## Planned Enhancements

- Evaluate SAS-HBA addition for storage expansion
- Review L2ARC hit rate under production load (`zpool iostat -v`)
