# Tailscale — Admin VPN

| | |
|---|---|
| VM | 128 |
| IP (mgmt) | 10.99.99.116 |
| Node | Pryvyd |
| OS | Debian 12 |
| Advertised subnet | 10.0.0.0/8 |

---

## Purpose

Full infrastructure access for the administrator. Subnet router advertises `10.0.0.0/8` — covers all VLANs: 10.10.10.x, 10.20.20.x, 10.30.30.x, 10.40.40.x, 10.99.99.x.

Used for remote administration without managing individual VPN configs per device.

---

## Tailscale Nodes

| Device | Tailscale IP | Host | Notes |
|---|---|---|---|
| subnet-router (VM 116) | 100.x.x.x | Pryvyd | Advertises 10.0.0.0/8 |
| NanoPi R3S | 100.x.x.x | Router | Direct access |
| Javelin JetKVM | 100.x.x.x | OOB | Accessible even during network issues |
| Admin mobile | 100.x.x.x | Mobile | Administrator exit node |

---

## Subnet Routing Configuration

```bash
# on VM 116
tailscale up --advertise-routes=10.0.0.0/8 --accept-dns=false
```

Subnet route must be approved in Tailscale Admin Console.

---

## Comparison: WireGuard vs Tailscale

| | WireGuard (VM 115) | Tailscale (VM 116) |
|---|---|---|
| Users | Remote staff (3) | Administrator only |
| Access scope | RDS only (10.10.10.110/32) | Full 10.0.0.0/8 |
| Client config | File / QR code | Tailscale app |
| Management | Manual | Tailscale Admin Console |

---

## Planned Enhancements

- Enable Tailscale SSH on VM 116
- Define ACL policies in Tailscale Admin Console in anticipation of additional users
