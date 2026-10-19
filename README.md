# Fosi Audio K7 DAC/Amp - PipeWire Configuration

This package provides PipeWire and WirePlumber configuration files for the **Fosi Audio K7** DAC/Amp, enabling seamless support for both UAC 1.0 and UAC 2.0 modes on Linux.

## Device Specifications

- **DAC Chip**: AKM AK4493SEQ
- **USB Interface**: XMOS XU208
- **Headphone Amp**: Dual TPA6120A2
- **Op-Amp**: OPA1612
- **Bluetooth Module**: Qualcomm QCC3031 (Bluetooth 5.0)
- **USB Modes**: UAC 1.0 / UAC 2.0 (switchable via button on device)

### UAC 2.0 Mode (High Resolution)
- PCM: Up to 32-bit / 384kHz
- DSD: Native DSD up to DSD256
- Sample rates: 44.1, 48, 88.2, 96, 176.4, 192, 352.8, 384 kHz
- **No microphone input**

### UAC 1.0 Mode (Compatibility + Microphone)
- PCM: 16-bit / 48kHz only
- **Microphone input available**
- Simultaneous recording and playback

## Requirements

- Linux with PipeWire audio server
- WirePlumber session manager
- USB audio support in kernel

### Tested On
- Ubuntu 24.04
- Ubuntu 26.04 with PipeWire 1.6.2 and WirePlumber 0.5.13 (UAC 2.0 playback verified)

### Should work on
- Any distribution with PipeWire 1.0+ and WirePlumber 0.4 or 0.5+

## Installation

```bash
# Make the install script executable
chmod +x install.sh

# Run the installer
./install.sh
```

The installer will:
1. Check for PipeWire and WirePlumber
2. Back up existing K7 configuration files under `~/.config/fosi-k7-backups/`
3. Install the configuration format supported by your WirePlumber version
4. Restart PipeWire, PipeWire Pulse and WirePlumber (briefly interrupting audio)

`XDG_CONFIG_HOME` is respected when set. Other devices' configuration files are left alone.

### After upgrading from Ubuntu 24.04 to 26.04

Run `./install.sh` again. WirePlumber 0.5 no longer loads the old
`main.lua.d/*.lua` configuration files. Earlier versions of this package put
the K7 rate and buffer settings only in those Lua files; the `.conf` file
contained only profile rules. The installer now migrates to a complete
`wireplumber.conf.d/51-fosi-audio-k7.conf` and removes the two obsolete K7 Lua
files after backing them up. WirePlumber 0.4 still uses the legacy Lua files.

See the [WirePlumber migration guide](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/migration.html).

## Uninstallation

```bash
./install.sh --remove
```

## Usage

### Switch UAC Mode
Press the **UAC button** on the Fosi Audio K7 device to toggle between modes.

The device will disconnect and reconnect in the new mode. PipeWire/WirePlumber will automatically detect the mode and apply appropriate settings.

## Configuration Files

| File | Purpose |
|------|---------|
| `~/.config/pipewire/pipewire.conf.d/10-fosi-audio-k7.conf` | PipeWire global settings |
| `~/.config/wireplumber/wireplumber.conf.d/51-fosi-audio-k7.conf` | WirePlumber 0.5+: device profiles, node rates, formats and buffers |
| `~/.config/wireplumber/main.lua.d/51-fosi-audio-k7.lua` | WirePlumber 0.4 only: node-level audio settings |
| `~/.config/wireplumber/main.lua.d/52-fosi-audio-k7-profile.lua` | WirePlumber 0.4 only: legacy profile settings |

## DSD Playback (UAC 2.0 Mode Only)

The K7 supports DSD via two methods:

### DoP (DSD over PCM) - Through PipeWire
- DSD64 (2.8MHz) → transmitted as 176.4kHz PCM
- DSD128 (5.6MHz) → transmitted as 352.8kHz PCM

### Native DSD - Bypassing PipeWire (Best Quality)
```bash
# Using mpv
mpv --audio-device=alsa/hw:K7,0 --audio-spdif=dsd your-file.dsf
```

### Recommended Players
- **MPV**: DoP support, configure with `--audio-device=alsa/hw:K7,0`
- **Deadbeef**: GUI player with DSD plugin
- **Strawberry**: Qt player with native DSD support

## Troubleshooting

### No Audio Output
1. Check if device is detected: `cat /proc/asound/cards | grep K7`
2. Check PipeWire status: `systemctl --user status pipewire`
3. Restart WirePlumber: `systemctl --user restart wireplumber`

### No Microphone Input
- Microphone is only available in **UAC 1.0 mode**
- Press the UAC button to switch modes

### Audio Crackling/Glitches
On WirePlumber 0.5+, adjust the applicable node rule in
`~/.config/wireplumber/wireplumber.conf.d/51-fosi-audio-k7.conf`, then restart
WirePlumber. For example:
```ini
api.alsa.period-size = 4096
api.alsa.headroom = 4096
```

### Wrong Sample Rate
Check the USB mode and the actual hardware rate during playback:
```bash
cat /proc/asound/cards
cat /proc/asound/K7/stream0
cat /proc/asound/K7/pcm0p/sub0/hw_params
pw-metadata -n settings
pw-top
```

UAC 2.0 should report `high speed` and expose rates through 384000 Hz.
UAC 1.0 reports `full speed` and has lower rate limits. The migrated UAC 2.0
rule retains the original fixed `audio.rate = 384000` hardware setting and
the allowed-rate list from 44100 through 384000. Lower-rate source audio is
resampled to 384 kHz. The graph rate and hardware rate can differ; a 44.1 kHz
graph display alone does not prove a hardware limit. Automatic graph rate
changes happen when devices are idle.

After changing the global PipeWire configuration, restart all audio services:

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

For a ten-second silent playback check in UAC 2.0 mode:

```bash
head -c 30720000 /dev/zero | pw-play --raw --rate 384000 --channels 2 --format s32 \
  --target alsa_output.usb-Fosi_Audio_Fosi_Audio_K7-00.iec958-stereo -
```

During playback, read `hw_params` in another terminal to confirm `S32_LE`
and `rate: 384000`. When the device is suspended, `hw_params` says `closed`.

Higher rates do not add detail to lower-rate source audio.

## License

This configuration is provided as-is for personal use with the Fosi Audio K7 DAC/Amp.

## Credits

Configuration created for optimal Fosi Audio K7 support on Linux with PipeWire.
