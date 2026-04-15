# Windows Server — AD, RDS, File Shares

---

## Domain Controllers

| VM | VMID | IP | Node | Role |
|---|---|---|---|---|
| DC-1 | 100 | 10.10.10.10 | Mriya | PDC Emulator, FSMO, DNS primary, DHCP primary |
| DC-2 | 101 | 10.10.10.11 | Hostomel | AD replica, DNS secondary |

**Domain:** `bsgp.local`
**OS:** Windows Server 2025 Standard

### FSMO Roles (all on DC-1)

- Schema Master
- Domain Naming Master
- PDC Emulator
- RID Master
- Infrastructure Master

### DNS

Zones: `bsgp.local` (forward), `10.10.10.in-addr.arpa` (reverse).
All Windows machines use 10.10.10.10 as primary DNS, 10.10.10.11 as secondary.
Router forwards DNS queries from clients to DC-1 (Traffic Rule Allow-DNS).

### DHCP

Scope VLAN 10: `10.10.10.50 – 10.10.10.200`, gateway `10.10.10.1`, DNS: DC-1, DC-2.
Static reservations: DC-1, DC-2, RDS, Mail, WireGuard (all servers).

---

## RDS — Remote Desktop Services

| | |
|---|---|
| VM | 110 |
| IP | 10.10.10.110 |
| OS | Windows Server 2025 Standard |
| Node | Mriya |
| HA | yes |
| RAM | 48 GB |
| vCPU | 8 |

### Purpose

Primary access method for remote staff. Three remote users connect via WireGuard VPN to 10.10.10.110:3389.

Also used for tasks requiring a Windows environment: AutoCAD drawings, 1C accounting (when local session needed).

### Licensing

Windows Server 2025 Standard (includes 2 built-in RDS sessions). Additional: 3 × RDS CAL User licenses.

### External Access

```
WireGuard VPN -> 10.10.10.115 -> 10.10.10.110:3389
Or: WAN 203.0.113.10:11993 -> 10.10.10.110:3389 (Port Forward on router)
```

WireGuard configs are provisioned by the administrator (QR code via `qrencode`).

### RDS Users

| Role | AD Login | Location | Connection |
|---|---|---|---|
| remote-01 | remote-01 | Yerevan (remote) | WireGuard + RDP |
| remote-02 | remote-02 | St. Petersburg (hybrid) | WireGuard + RDP |
| remote-03 | remote-03 | St. Petersburg (hybrid) | WireGuard + RDP |

---

## File Shares (RDS / DC-1)

Shares hosted on RDS server (10.10.10.110), accessible via `\\rds\`:

| Share | Path | Access | Purpose |
|---|---|---|---|
| `\\rds\General` | D:\Shares\General | All employees | Common documents, templates |
| `\\rds\Engineering` | D:\Shares\Engineering | Engineering dept | Projects, drawings, acts |
| `\\rds\Accounting` | D:\Shares\Accounting | Accounting + directors | Contracts, financials |
| `\\rds\Management` | D:\Shares\Management | Directors only | Confidential |
| `\\rds\IT` | D:\Shares\IT | IT admin only | Documentation, tools |

Permissions managed via AD Security Groups.

---

## AD — Organizational Units

```
bsgp.local
+-- OU=BSGPlus
    +-- OU=Users
    |   +-- OU=Directors
    |   +-- OU=Engineering
    |   +-- OU=Technicians
    |   +-- OU=Accounting
    |   +-- OU=IT
    |   `-- OU=Remote
    +-- OU=Computers
    |   +-- OU=Workstations
    |   `-- OU=Servers
    `-- OU=ServiceAccounts
```

---

## GPO

| GPO | Linked to | Purpose |
|---|---|---|
| Default-Workstations | OU=Workstations | Baseline security policies, USB storage disabled |
| Drive-Map-Engineering | OU=Engineering | Network drive mapping |
| Drive-Map-Accounting | OU=Accounting | Accounting share mapping |
| Wallpaper-Corporate | OU=BSGPlus | Corporate wallpaper with IT contact info |
| Password-Policy | Domain | Min 8 chars, 90-day rotation |

---

## Planned Enhancements

- Deploy LAPS for local account management on workstations
- Verify SYSVOL replication health between DC-1 and DC-2
- Evaluate dedicated File Server VM as share volume grows
