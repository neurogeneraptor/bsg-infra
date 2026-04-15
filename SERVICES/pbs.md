# Proxmox Backup Server — Backup Infrastructure

Two PBS instances: primary on Mriya (VM 113), secondary on Hostomel (VM 133). Eliminates single point of failure: if Mriya is unavailable, data is available on Hostomel.

---

## PBS (VM 113) — Primary

| | |
|---|---|
| VM | 113 |
| IP | 10.99.99.114 |
| Node | Mriya |
| OS | Proxmox Backup Server 3.x |
| Disk | 1 TB (SATA, allocated from Mriya rpool) |
| Access | https://10.99.99.114:8007 |

## PBS-2 (VM 133) — Secondary

| | |
|---|---|
| VM | 133 |
| IP | 10.99.99.120 |
| Node | Hostomel |
| OS | Proxmox Backup Server 3.x |
| Disk | 2 TB WD Red HDD (passthrough via virtio-scsi) |
| Access | https://10.99.99.120:8007 |

---

## Backup Jobs

| Job | Schedule | VMs | Target | Retention |
|---|---|---|---|---|
| Critical-daily | Daily 02:00 | DC-1 (100), DC-2 (101) | PBS + PBS-2 | 7 days |
| Standard-weekly | Sun 04:00 | RDS (110), FusionPBX (114), Shinobi (116), Zabbix (117) | PBS | 4 weeks |
| Infra-monthly | 1st of month 03:00 | WireGuard (115), Tailscale (128), Mail (119) | PBS-2 | 3 months |
| DC1-offsite | Daily 04:00 | DC-1 (100) | PBS-2 (Hostomel) | 2 points |

> DC-1 and DC-2 are backed up to both PBS instances. DC1-offsite provides an independent, Mriya-decoupled copy of DC-1 on Hostomel: if Mriya fails and its PBS is inaccessible, DC-1 can be restored from PBS-2.
>
> Capacity note: DC-1 VM disk is 60 GB. With 2 retention points, DC1-offsite occupies ~120–160 GB on the 2 TB WD Red — well within capacity.

---

## Alerting

Zabbix monitors PBS job status via Zabbix Agent on VM 113 and VM 133.
On job failure → High severity alert → Telegram + Email.

---

## Restore Procedures

**Restore VM from PBS (GUI):**
```
PVE -> Backup -> select backup -> Restore
```

**Restore VM from PBS (CLI):**
```bash
qmrestore pbs:backup/<vmid>/<datetime> <new-vmid>
```

**File-level restore (mount snapshot):**
```bash
proxmox-backup-client mount <snapshot-id> /mnt/restore
```

---

## Planned Enhancements

- Document full bare-metal DC restore procedure (including AD tombstone considerations)
- Configure low-disk-space alerts on PBS instances (<20% free)
