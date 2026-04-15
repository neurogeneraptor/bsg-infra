# Proxmox Cluster "Nebo"

Three physical servers in a Proxmox VE 8 cluster. All workloads run as VMs. Storage is local ZFS per node; replication via ZFS send/receive between nodes.

---

## Nodes

| Node | IP (mgmt) | RAM | vCPU | Role |
|---|---|---|---|---|
| [Mriya](nodes/mriya.md) | 10.99.99.111 | 256 GB | 32 | Primary, all production VMs |
| [Pryvyd](nodes/pryvyd.md) | 10.99.99.112 | 64 GB | 16 | HA master, replication target |
| [Hostomel](nodes/hostomel.md) | 10.99.99.113 | 32 GB | 8 | DC-2, PBS-2 secondary |

Version: **Proxmox VE 8.x**, Linux kernel 6.x.

---

## VM Placement

| VM | VMID | Node | RAM | vCPU | Disk | IP | HA |
|---|---|---|---|---|---|---|---|
| DC-1 | 100 | Mriya | 6 GB | 2 | 60 GB | 10.10.10.10 | yes |
| DC-2 | 101 | Hostomel | 6 GB | 2 | 60 GB (rpool) | 10.10.10.11 | — |
| RDS | 110 | Mriya | 48 GB | 8 | 120 GB | 10.10.10.110 | yes |
| PBS | 113 | Mriya | 4 GB | 2 | 1 TB | 10.99.99.114 | — |
| Shinobi NVR | 116 | Mriya | 8 GB | 4 | 2 TB WD Purple (passthrough) | 10.40.40.40 | — |
| WireGuard | 115 | Mriya | 1 GB | 1 | 16 GB | 10.10.10.115 | yes |
| Tailscale | 128 | Pryvyd | 1 GB | 1 | 16 GB | 10.99.99.116 | — |
| Zabbix+Grafana | 117 | Mriya | 8 GB | 4 | 100 GB | 10.99.99.117 | — |
| FusionPBX | 114 | Mriya | 4 GB | 2 | 40 GB | 10.30.30.30 | yes |
| Mail (iRedMail) | 119 | Mriya | 4 GB | 2 | 80 GB | 10.10.10.119 | — |
| PBS-2 | 133 | Hostomel | 4 GB | 2 | 2 TB WD Red (passthrough) | 10.99.99.120 | — |

---

## HA — High Availability

HA Manager handles critical VMs. On Mriya failure, VMs migrate to Pryvyd (from replicated snapshots).

**HA Groups:**

| Group | VMs | Policy |
|---|---|---|
| critical | DC-1 (100), WireGuard (115), FusionPBX (114) | Restart on Pryvyd on Mriya failure |
| standard | RDS (110) | Restart, up to 1–2 min delay acceptable |

**VMs outside HA:** PBS (113), NVR (116), Zabbix (117), Mail (119), Tailscale (128), PBS-2 (133).
Reason: either non-critical, or have passthrough disks (NVR, PBS-2) which cannot be replicated.

---

## Replication (ZFS)

Replication runs from Mriya to Pryvyd every **15 minutes** via ZFS send/receive over VLAN 99.

| Source | Target | Schedule | VMs |
|---|---|---|---|
| Mriya | Pryvyd | every 15 min | 100, 110, 115, 114 |

VMs not replicated: PBS (passthrough indirect), NVR (passthrough disk), infrastructure utilities. These are covered by PBS backups.

---

## Storage

| Node | Pool | Type | Disks | Notes |
|---|---|---|---|---|
| Mriya | `rpool` | ZFS mirror | 2 × 8 TB SATA + NVMe L2ARC/ZIL | Mirror — single disk loss non-fatal |
| Pryvyd | `rpool` | ZFS single | 1 × 8 TB SATA | Single vdev — disk loss = data loss. Covered by ZFS replication from Mriya + PBS |
| Hostomel | `rpool` | ZFS mirror | 2 × 240 GB MSI Spatium S270 2.5" SATA SSD | Mirror — single disk loss non-fatal. Hosts OS + DC-2 VM |

> Hostomel rpool is SSD-only (2×240 GB mirror). DC-2 VM (60 GB) resides on rpool.
> PBS-2 storage is a separate 2 TB WD Red HDD passed through to VM 133 — not part of rpool.

---

## Failure Scenarios

### Mriya unavailable

1. HA Manager (on Pryvyd) detects loss of quorum.
2. After ~60 sec, starts DC-1 (VM 100), WireGuard (VM 115), FusionPBX (VM 114) from the latest replica on Pryvyd.
3. RDS (VM 110) starts if replica is current (within 15 min).
4. PBS, NVR, Zabbix, Mail do not restart automatically.

**Result:** internet, telephony, VPN, and AD are functional. RDS with brief delay. Monitoring and mail unavailable until Mriya is restored.

### Pryvyd unavailable

Mriya continues operating. HA Manager loses its master but does not touch running VMs.
Replication pauses until Pryvyd recovers.

### Hostomel unavailable

DC-2 and PBS-2 become unavailable. DC-1 continues to serve the domain. PBS-2 jobs fail with alerts in Zabbix.

### Router unavailable

Internet access lost. Internal infrastructure continues to operate. Disaster plan: [router.md](../NETWORK/ROUTER/router.md).

---

## Operations

**Update PVE:**
```bash
apt update && apt dist-upgrade
# before upgrading: verify VMs are replicated and HA is healthy
```

**Check replication status:**
```bash
pvesm replication status
# or via GUI: Datacenter -> Replication
```

**Migrate VM to Pryvyd:**
```bash
qm migrate <vmid> pryvyd --online
```

**Check HA status:**
```bash
ha-manager status
```

---

## Access

- Web UI: https://10.99.99.111:8006 (Mriya), https://10.99.99.112:8006 (Pryvyd), https://10.99.99.113:8006 (Hostomel)
- SSH: `ssh root@10.99.99.111` (and similarly for other nodes)
- Via Tailscale: all nodes reachable by same IPs without additional VPN config
