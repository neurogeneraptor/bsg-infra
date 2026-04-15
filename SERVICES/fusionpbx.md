# FusionPBX — IP PBX

| | |
|---|---|
| VM | 114 |
| IP | 10.30.30.30 |
| Node | Mriya |
| HA | yes |
| OS | Debian 12 |
| Stack | FusionPBX + FreeSWITCH |

---

## SIP Trunk

**Provider:** Telphin (telphin.ru), St. Petersburg
**DID:** +7 (812) XXXXXXX
**Registration:** SIP, username/password authentication
**Codecs:** G.711u, G.711a, G.729
**Routing:** all inbound → reception (ext. 100) with timeout → IVR → operators

Trunk configured in FusionPBX: Accounts → Gateways.

---

## Extensions

| Extension | Purpose | Device | Device IP |
|---|---|---|---|
| 100 | Reception | Cisco SPA303 | 10.30.30.100 |
| 101 | Director's office 1 | Cisco SPA303 | 10.30.30.101 |
| 102 | Director's office 2 | Cisco SPA303 | 10.30.30.102 |
| 103 | Engineering dept #1 | Cisco SPA303 | 10.30.30.103 |
| 104 | Engineering dept #2 | Cisco SPA303 | 10.30.30.104 |
| 105 | Technical dept | Cisco SPA303 | 10.30.30.105 |
| 106 | Accounting | Cisco SPA303 | 10.30.30.106 |
| 107 | Meeting room | Cisco SPA303 | 10.30.30.107 |
| 200 | IT admin (Linphone, mobile) | Linphone (iOS/Android) | — |

> Extension 200 — Linphone client on the administrator's mobile. Used for Zabbix Disaster-level alert calls.

---

## Call Routing

**Inbound from trunk:**
```
Mon-Fri 09:00-18:00  ->  Reception (100)  ->  [no answer 15s]  ->  IVR
                     ->  IVR: "1" = engineering, "2" = director, "3" = accounting
After hours          ->  Voicemail
```

**Outbound:**
- Internal extensions → SIP direct
- External (city/mobile) → via Telphin trunk

---

## Alert Integration (Zabbix → FusionPBX)

On **Disaster** severity trigger, Zabbix calls a script that uses the FusionPBX AGI interface to initiate an outbound call to extension 200 (Linphone). The alert text is read via TTS.

Script: `/etc/freeswitch/scripts/zabbix-alert-call.lua`

---

## Cisco SPA303 Provisioning

Phones receive config via TFTP provisioning from FusionPBX. On first connection to VLAN 30, the phone requests its config by MAC address.

TFTP server is built into FusionPBX. Config files: `/var/lib/tftpboot/spa{mac}.cfg`.

---

## Admin Access

```
https://10.30.30.30/
```

---

## Planned Enhancements

- Configure call recording (CDR + audio) with defined storage location
- Verify G.729 codec behavior under load (>3 concurrent calls on Telphin trunk)
- Keep FusionPBX updated to latest stable release
