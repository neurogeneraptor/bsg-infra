# Shinobi NVR — Video Surveillance

| | |
|---|---|
| VM | 116 |
| IP | 10.40.40.40 |
| Node | Mriya |
| HA | — |
| OS | Debian 12 |
| Stack | Shinobi Pro |
| Disk | 2 TB WD Purple (passthrough via virtio-scsi) |
| Access | http://10.40.40.40:8080 |

---

## Cameras

| Camera | IP | Location | Resolution | Protocol |
|---|---|---|---|---|
| Cam-01 | 10.40.40.11 | Reception — entry left | 1080p | RTSP |
| Cam-02 | 10.40.40.12 | Reception — entry right | 1080p | RTSP |
| Cam-03 | 10.40.40.13 | Corridor | 1080p | RTSP |
| Cam-04 | 10.40.40.14 | Server room | 1080p | RTSP |
| Cam-05 | 10.40.40.15 | Parking — entrance | 1080p | RTSP |
| Cam-06 | 10.40.40.16 | Parking — perimeter | 1080p | RTSP |
| Cam-07 | 10.40.40.17 | Warehouse | 720p | RTSP |

---

## Recording and Retention

All 7 cameras record continuously. Retention estimate:

```
7 cameras x 1.5 Mbit/s x 86400 s / 8 = ~85 GB / day
2048 GB / 85 GB = ~24 days
```

Retention: **~23–24 days** at full disk. Shinobi overwrites oldest recordings on disk fill.

---

## Disk (passthrough)

2 TB WD Purple connected to VM via passthrough (virtio-scsi-passthrough). NVR has direct block device access without ZFS.

> Due to passthrough, VM 116 is **not replicated** and is not in HA.
> On Mriya failure, NVR is unavailable until Mriya is restored or the disk is moved to another host.

---

## VLAN Isolation

Cameras are in VLAN 40. Router firewall: Camera zone → internet only (firmware updates). Cameras have no route to other VLANs. Shinobi (on VLAN 40) pulls RTSP streams directly.

---

## Planned Enhancements

- Configure motion detection alerts for parking cameras
- Add per-camera RTSP availability checks in Zabbix (beyond ICMP)
