# owrt22-pulseaudio-lates

GitHub Actions build pipeline for **PulseAudio 17.0** (Bluetooth-only, native BlueZ 5 HFP/HSP without oFono, Avahi, or ALSA) targeting **OpenWrt 22.03.3** (`armvirt/64`, `aarch64_cortex-a53`, `musl`).

## Artifacts
- `dist/ipk/` — `pulseaudio-daemon`, `pulseaudio-tools`, and `pulseaudio-profiles` `.ipk` packages (`Provides: pulseaudio` to keep `mpd-full` satisfied).
- `dist/tarball/pulseaudio-17.0-armvirt64-musl-bt-only.tar.gz` — fallback staging tarball.

## Safe Upgrade Procedure on Host (`MrAsxNet`)

### 1. Backup existing PulseAudio 14.2
```sh
mkdir -p /root/backup-pa14.2
tar -czf /root/backup-pa14.2/pa14.2-files.tar.gz \
  /usr/bin/pulseaudio /usr/bin/pactl /usr/bin/paplay /usr/bin/parec \
  /usr/lib/libpulse* /usr/lib/pulseaudio /usr/lib/pulse-14.2 2>/dev/null || true
cp /usr/lib/opkg/status /root/backup-pa14.2/opkg-status.bak
cp /etc/pulse/system.pa /root/backup-pa14.2/system.pa.bak
```

### 2. Stop daemon and install `.ipk` packages
```sh
/etc/init.d/pulseaudio stop
opkg install --force-reinstall --force-overwrite \
  pulseaudio-daemon_17.0-1_aarch64_cortex-a53.ipk \
  pulseaudio-tools_17.0-1_aarch64_cortex-a53.ipk \
  pulseaudio-profiles_17.0-1_aarch64_cortex-a53.ipk
/etc/init.d/pulseaudio start
```

### 3. 4-Gate Verification
1. **Daemon & socket:** `pulseaudio --version` returns `17.0` and `/run/pulse/native` exists.
2. **Tubify compatibility:** `pactl list sinks short` shows `bluez_sink.41_42_A2_D7_16_AC.a2dp_sink`.
3. **HFP battery & mic:** `bluetoothctl info 41:42:A2:D7:16:AC` shows `Battery Percentage`, and switching to `handsfree_head_unit` records CVSD audio and switches back to `a2dp_sink`.
4. **AVRCP volume check:** Test physical volume/play/pause buttons on Olike SF9 (note PA 17.0 defaults to `avrcp_absolute_volume=1`).

### 4. Rollback (< 1 minute)
```sh
/etc/init.d/pulseaudio stop
rm -rf /usr/lib/pulseaudio/modules/* /usr/lib/pulse-17.0 /usr/lib/libpulse*17.0*
tar -xzf /root/backup-pa14.2/pa14.2-files.tar.gz -C /
/etc/init.d/pulseaudio start
```
