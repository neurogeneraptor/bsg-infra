# Node: Pryvyd — 10.99.99.112

| | |
|---|---|
| Hostname | pryvyd |
| IP (mgmt) | 10.99.99.112 |
| Role | HA master, ZFS replication target, Tailscale subnet router host |
| CPU | Intel Xeon E3-1270 v6, 4c/8t (16 vCPU with HT) |
| RAM | 64 GB DDR4 ECC |
| Storage | ZFS single: 1 × 8 TB SATA |
| OS | Proxmox VE 8.x |
| Switch | [CSS326 ether4](../../NETWORK/SWITCH/switch.md) |

---

## VMs on this Node

| VMID | Name | IP | RAM | vCPU | Notes |
|---|---|---|---|---|---|
| 128 | Tailscale subnet router | 10.99.99.116 | 1 GB | 1 | Always on Pryvyd |

Remaining slots are replication targets from Mriya. On Mriya failover, VMs 100, 110, 115, 118 start here.

---

## ZFS Storage

```
NAME    STATE     READ WRITE CKSUM
rpool   ONLINE       0     0     0
  sda   ONLINE       0     0     0   # 8 TB SATA (single vdev)
```

> No mirror. Disk failure = data loss on Pryvyd.
> Production VM data is protected by: ZFS replication from Mriya + PBS backups.

---

## HA Master

Pryvyd is the cluster HA master. On quorum loss (Mriya unavailable), it decides to restart VMs.

```bash
# HA status
ha-manager status

# Forced failover (if needed)
ha-manager migrate <vmid> pryvyd
```

---

## Tailscale (VM 128)

Subnet router: advertises `10.0.0.0/8` into the Tailscale network. Provides the administrator full access to infrastructure without per-device VPN configuration.

VM 128 is a lightweight Debian instance. Always runs on Pryvyd (not replicated — trivial to recreate).

See [tailscale.md](../../SERVICES/tailscale.md) for full configuration details.

---

## BMC / OOB

Javelin JetKVM (10.99.99.99) is connected to Pryvyd by default. To remotely manage Mriya or Hostomel, physically move the KVM cable.
