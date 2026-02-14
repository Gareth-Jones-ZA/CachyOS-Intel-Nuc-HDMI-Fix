# Intel NUC HDMI Audio Fix

A systemd service that fixes HDMI audio output on Intel NUC 11th Gen (Tiger Lake) running Linux.

## Problem

Intel NUC 11th Gen devices often have no HDMI audio output on Linux after a cold boot, even though the system detects the audio device. The audio works correctly after a suspend/resume cycle. This service automates that workaround.

## Tested On

- CachyOS (Arch-based)
- Bazzite (Fedora Atomic-based)
- Should work on any systemd-based Linux distribution

## Installation

### 1. Create the service file

```bash
sudo nano /etc/systemd/system/intel-hdmi-audio-fix.service
```

### 2. Paste the following

```ini
[Unit]
Description=Suspend and resume to fix HDMI audio on Intel NUC
After=graphical.target
Wants=graphical.target

[Service]
Type=oneshot
ExecStartPre=/usr/bin/sleep 10
ExecStart=/usr/sbin/rtcwake -m mem -s 3

[Install]
WantedBy=graphical.target
```

### 3. Reload systemd and enable the service

```bash
sudo systemctl daemon-reload
sudo systemctl enable intel-hdmi-audio-fix.service
```

### 4. Reboot

```bash
sudo reboot
```

After reboot, the system will wait 10 seconds, suspend briefly for 3 seconds, and wake automatically with HDMI audio working.

## Configuration

| Parameter | Location | Default | Description |
|---|---|---|---|
| `sleep` | `ExecStartPre` | `10` | Seconds to wait after desktop loads before suspending |
| `-s` | `ExecStart` | `3` | Seconds to stay suspended before auto-waking |

- If audio still doesn't work, try increasing the sleep to `15` or `20`.
- If the suspend is too short, increase `-s 3` to `-s 5`.

## Uninstall

```bash
sudo systemctl disable intel-hdmi-audio-fix.service
sudo rm /etc/systemd/system/intel-hdmi-audio-fix.service
sudo systemctl daemon-reload
```

## Additional Troubleshooting

If this workaround alone doesn't resolve the issue, also try:

- **Install SOF firmware:** `sudo pacman -S sof-firmware` (Arch/CachyOS)
- **Force legacy HDA driver:** Add `snd_intel_dspcfg.dsp_driver=1` to your kernel parameters
- **Update BIOS:** Download the latest BIOS from ASUS (now maintains Intel NUC), flash via F7 method with a FAT32 USB drive
- **Update HDMI firmware (LSPCon):** Requires a temporary Windows boot to run Intel's update tool
