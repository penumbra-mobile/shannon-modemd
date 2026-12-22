# shannon-modemd

Userspace daemon for Samsung Exynos / Shannon modems running Linux, exposing `org.freedesktop.ModemManager1` (`ObjectManager`, `Modem`, `Modem3gpp`, `Voice`, `Messaging`, `Signal`, `Sim`) on the system D-Bus for Penumbra (and any ModemManager-compatible shell such as Phosh or Plasma Mobile).

## Supported devices / profiles

| Device | SoC / Modem | Profile | Default devices & framing | Notes |
| --- | --- | --- | --- | --- |
| Galaxy S24 (`e1s`) | Exynos 2400 / `s5153ap` | `s5153ap` | `/dev/wwan0at0`, `/dev/wwan0mipc0`, `sipc5` (`exynos_cp_rproc` + `exynos_shannon`) | JSON IPC 4.1 responses on `NET`/`DISP`/`GPRS` GET; binary 142 B / 241 B `0d/01`, `0d/04` `SET` (`0x03`) |
| Galaxy S21 (`o1s`/`t2s`/`p3s`) | Exynos 2100 / `s5123` | `s5123` | `/dev/wwan0at0` (`sipc5`) or `/dev/umts_ipc0`/`1` + `/dev/umts_rfs0` (`raw`) | Binary IPC 4.1 codec + explicit `radio-on` sequence (`01/09`, `05/0d`, `01/07`), `07/01` icon bars, `0d/34` data-enable |

Profile, device paths, framing (`sipc5` vs `raw`), and `remoteproc` path are auto-detected from `/proc/device-tree/compatible`, `/dev/*`, and `/sys/class/remoteproc/remoteproc*`.

## Features

- Auto-starts the modem `remoteproc` node if it is `offline` (can be disabled with `--rproc none`).
- Answers RFS (`0xf5` over SIPC5 or raw stream) NV read/write requests against a private copy of `nv_data.bin` (`chmod 600`; the real `efs` partition is never modified) plus read-only EFS `FileService` (`--efs-root`) for files such as `FLL.bin`.
- Dual IPC 4.1 codec: handles both JSON (`s5153ap`) and binary (`s5123`) formats on `08/03`, `08/05`, `0a/01`, `07/06`/`07/01`, and `0d/09`.
- Tracks `cs` and `ps` registration domains separately so an unregistered sibling domain does not overwrite a registered domain.
- Uses `SET` (`0x03`) for GPRS PDP commands (`0d/07` on `s5153ap`, `0d/34` on `s5123`, plus `0d/01` and `0d/04`).

## CLI options

```text
--profile {auto,s5153ap,s5123}  Modem generation profile (default: auto)
--model MODEL                   Override ModemManager Model string
--ipc-dev PATH                  IPC char device (default: auto)
--rfs-dev PATH                  RFS char device or 'none' (default: auto)
--framing {auto,sipc5,raw}      IPC/RFS framing mode (default: auto)
--rproc PATH                    remoteproc state path or 'none' (default: auto)
--nv-path PATH                  Private nv_data.bin copy path
--efs-root PATH                 Read-only EFS root for RFS FileService
--nv-size BYTES                 Expected nv_data.bin size (default: 1048576)
--radio-on / --no-radio-on      Send explicit S5123 radio-on sequence
```

Example for Galaxy S21 with downstream `cpif` devices:

```sh
shannon-modemd --profile s5123 --ipc-dev /dev/umts_ipc0 --rfs-dev /dev/umts_rfs0 --framing raw --rproc none
```

Example for Galaxy S21 with mainline `wwan_core` (`exynos_shannon`-style driver):

```sh
shannon-modemd --profile s5123 --ipc-dev /dev/wwan0at0 --rfs-dev /dev/wwan0mipc0 --framing sipc5
```

## Install (on device)

```sh
sudo mkdir -p /var/lib/shannon-modemd /etc/dbus-1/system.d
sudo chmod 700 /var/lib/shannon-modemd
sudo cp /path/to/your/nv_data.bin /var/lib/shannon-modemd/nv_data.bin
sudo chmod 600 /var/lib/shannon-modemd/nv_data.bin
sudo install -m 755 shannon-modemd /usr/local/sbin/shannon-modemd
sudo install -m 644 dbus/org.freedesktop.ModemManager1.conf /etc/dbus-1/system.d/
sudo install -m 644 systemd/shannon-modemd.service /etc/systemd/system/
sudo systemctl reload dbus
sudo systemctl daemon-reload
sudo systemctl enable --now shannon-modemd
```

## Notes

- Never commit `nv_data.bin`, `FLL.bin`, or any device-specific EFS/IMEI/IMSI data to this repository.
- Requires `python3`, `dbus-python`, and `PyGObject` (`gi.repository.GLib`).
- S21 (`s5123`) protocol references: `PhialsBasement/s21-modem` (GPL-2.0-or-later).
