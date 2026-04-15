# WireGuard VPN — Remote Staff Access

| | |
|---|---|
| VM | 115 |
| IP (office VLAN 10) | 10.10.10.115 |
| Node | Mriya |
| HA | yes |
| OS | Debian 12 |
| Port | 51820/UDP |

---

## Purpose

VPN concentrator for three remote employees. Provides access only to RDS (10.10.10.110:3389) via `AllowedIPs = 10.10.10.110/32`.

Other infrastructure resources are intentionally unreachable via this VPN — isolation is by design.

---

## Clients

| Peer | Role | AllowedIPs |
|---|---|---|
| vpn-remote-01 | Remote employee (Yerevan) | 10.10.10.110/32 |
| vpn-remote-02 | Remote employee (hybrid, St. Petersburg) | 10.10.10.110/32 |
| vpn-remote-03 | Remote employee (hybrid, St. Petersburg) | 10.10.10.110/32 |

Client configs are kept by the administrator and issued via QR code (`qrencode`).

---

## Server Config (wg0)

```ini
[Interface]
Address    = 10.8.0.1/24
ListenPort = 51820
PrivateKey = [PRIVATE_KEY]

[Peer]
# vpn-remote-01
PublicKey    = [PUBLIC_KEY]
AllowedIPs   = 10.8.0.10/32

[Peer]
# vpn-remote-02
PublicKey    = [PUBLIC_KEY]
AllowedIPs   = 10.8.0.11/32

[Peer]
# vpn-remote-03
PublicKey    = [PUBLIC_KEY]
AllowedIPs   = 10.8.0.12/32
```

PostUp/PreDown: `iptables` rules — forward only to 10.10.10.110.

---

## Port Forward on Router

WAN 203.0.113.10:51820/UDP → 10.10.10.115:51820 (configured on NanoPi R3S).

---

## Adding a New Client

```bash
# on the server
wg genkey | tee client.key | wg pubkey > client.pub

# add [Peer] block to wg0.conf
wg addconf wg0 <(echo "[Peer]
PublicKey = $(cat client.pub)
AllowedIPs = 10.8.0.X/32")

# generate QR code for client config
qrencode -t ansiutf8 < client.conf
```

---

## Planned Enhancements

- Extend AllowedIPs for specific users to include file share access
- Add Zabbix monitoring for connected peers (`wg show` output parsing)
