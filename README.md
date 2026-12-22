# shannon-modemd

Minimal userspace daemon for the Samsung Galaxy S24 (Exynos 2400 / `s5153ap`) running mainline Linux (`exynos_cp_rproc` + `exynos_shannon`).

It handles:
- Auto-starting `remoteproc1` if offline.
- Reassembling and answering RFS (`0xf5` `/dev/wwan0mipc0`) requests against a private copy of the device's `nv_data.bin` at `/var/lib/shannon-modemd/nv_data.bin` (`chmod 600`; the real `efs` partition is never touched).
- Parsing SIPC5 IPC frames on `/dev/wwan0at0` (`0xeb`) and exposing `org.freedesktop.ModemManager1` (`ObjectManager`, `Modem`, `Modem3gpp`, `Voice`, `Messaging`, `Signal`, `Sim`) on the system D-Bus for Penumbra.

## Install (on device)

```sh
sudo mkdir -p /var/lib/shannon-modemd /etc/dbus-1/system.d
sudo chmod 700 /var/lib/shannon-modemd
sudo cp /lib/firmware/samsung/exynos2400/e1s/nv_data.bin /var/lib/shannon-modemd/nv_data.bin
sudo chmod 600 /var/lib/shannon-modemd/nv_data.bin
sudo install -m 755 shannon-modemd /usr/local/sbin/shannon-modemd
sudo install -m 644 dbus/org.freedesktop.ModemManager1.conf /etc/dbus-1/system.d/
sudo install -m 644 systemd/shannon-modemd.service /etc/systemd/system/
sudo systemctl reload dbus
sudo systemctl daemon-reload
sudo systemctl enable --now shannon-modemd
```

## Notes

- Never commit `nv_data.bin` or any device-specific EFS/IMEI data to this repository.
- Requires `python3`, `dbus-python`, and `PyGObject` (`gi.repository.GLib`).
