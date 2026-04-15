# Node: Hostomel — 10.99.99.113

| | |
|---|---|
| Hostname | hostomel |
| IP (mgmt) | 10.99.99.113 |
| Role | DC-2 (AD replica), PBS-2 (secondary backup) |
| CPU | Intel Xeon E3-1230 v3, 4c/8t |
| RAM | 32 GB DDR4 ECC |
| Storage | ZFS mirror: 2 × 240 GB MSI Spatium S270 2.5" SATA SSD (rpool) + 2 TB WD Red HDD (PBS-2 passthrough) |
| OS | Proxmox VE 8.x |
| Switch | [CSS326 ether5](../../NETWORK/SWITCH/switch.md) |

---

## VMs on this Node

| VMID | Name | IP | RAM | vCPU | Notes |
|---|---|---|---|---|---|
| 101 | DC-2 | 10.10.10.11 | 6 GB | 2 | AD replica, secondary DNS — disk on rpool |
| 133 | PBS-2 | 10.99.99.120 | 4 GB | 2 | Proxmox Backup Server, 2 TB WD Red passthrough |

---

## ZFS Storage (rpool)

```
NAME              STATE     READ WRITE CKSUM
rpool             ONLINE       0     0     0
  mirror-0        ONLINE       0     0     0
    sda           ONLINE       0     0     0   # 240 GB MSI Spatium S270 SSD
    sdb           ONLINE       0     0     0   # 240 GB MSI Spatium S270 SSD
```

OS + DC-2 VM disk reside on rpool (SSD mirror). Pool usable capacity: ~220 GB.
DC-2 uses a 60 GB virtual disk on rpool — fits comfortably.

---

## PBS-2 (VM 133)

Secondary PBS on a 2 TB WD Red HDD connected via passthrough (virtio-scsi).

Purpose: independent copy of critical VMs on a separate physical host. If PBS on Mriya is unavailable (Mriya failure), data is available on Hostomel.

| | |
|---|---|
| VM | 133 |
| IP | 10.99.99.120 |
| OS | Proxmox Backup Server 3.x |
| Storage disk | 2 TB WD Red HDD (passthrough, not part of rpool) |
| Access | https://10.99.99.120:8007 |

Backup jobs targeting PBS-2:
- **Critical-daily**: DC-1 (100), DC-2 (101) — daily 02:00, retention 7 days
- **Infra-monthly**: WireGuard (115), Tailscale (128), Mail (119) — 1st of month 03:00, retention 3 months
- **DC1-offsite**: DC-1 (100) — daily 04:00, retention 2 points (independent of PBS on Mriya)

The DC1-offsite job provides an independent copy of DC-1 on Hostomel: if Mriya fails and PBS on Mriya is inaccessible, DC-1 can be restored from PBS-2.

---

## BMC / IPMI

Onboard BMC present but inaccessible over L2 — no VLAN tagging support on the BMC interface. OOB access via JetKVM: default connection is to Pryvyd; for Hostomel, move the KVM cable manually.

---

## Failure Resilience

Hostomel is outside HA Manager — insufficient RAM for production VM failover.
On Hostomel failure: DC-2 becomes unavailable, PBS-2 jobs fail with Zabbix alert.
DC-1 continues to serve the domain independently until Hostomel is restored.

---

## Planned Enhancements

- Evaluate RAM upgrade to 64 GB for potential HA inclusion
- Verify DNS failover behavior when DC-2 is unreachable
