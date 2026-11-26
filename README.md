# vivo-x7-linux

Mainline Linux progress for **vivo X7 (PD1602, MSM8976)**.

## Status

| Feature | Status |
|---|---|
| Boot (lk2nd + Debian 13) | working |
| Display (1080x1920, native orientation) | working |
| Touch (Synaptics RMI4) | working |
| Capacitive keys (cyttsp-button) | working (via vivo-keys remap) |
| Key backlight (KTD2026, i2c 7af6000) | working, 3s timeout |
| Vibrator (gpio-vibrator) | working |
| Wi-Fi / BT (WCN3680) | working |
| Charger / fuel gauge | working |
| USB role switch (host/device) | working |
| zram | working |
| Desktop | Plasma Mobile (Wayland, KWin) |
| ADSP remoteproc | **working** with the matching 2016 firmware |
| Audio (AK4376 / TFA9890) | registers, PCM does not flow yet |
| Charging LED | unknown hardware |
| Camera / fingerprint | not supported (mainline) |

## Hardware notes

From stock firmware and TWRP:

```
i2c 78b6000 (linux i2c-0/2): cyttsp-button @0x28
i2c 78b8000 (linux i2c-1/4): synaptics-ts @0x20
i2c 7af6000 (linux i2c-2/6): ktd2026 @0x30  (key backlight)
i2c 7af8000 (linux i2c-3/8): ak4376 @0x10, tfa9890 @0x34, adv7533 @0x39
```

Display and touch both use the panel's native orientation; no rotation
property, no `MADCTL` override and no libinput calibration matrix.

Audio playback path is LPASS **Quinary MI2S** -> AK4376 DAC (headphones)
/ TFA9890 amp (speaker), not WCD9335.  The vendor mixer paths
(`mixer_paths.PD1602.xml`) confirm every media route uses `QUIN_MI2S_RX`.

## ADSP / audio

The ADSP only starts with the **2016-08 factory firmware** (`modem`
partition, `/image/adsp.*`), which matches the TZ in the same ROM.  The
2017 firmware from later system images authenticates but the DSP core
hangs (`watchdog without message`, `start timed out`).  The 2016 set is
shipped in `rootfs-overlay.tar.gz` under `lib/firmware/`.

With that firmware the ADSP comes up, `apr` registers the ADSP CORE / AFE
/ ASM / ADM services, and a sound card is created:

```
card0: vivo-x7
  AK4376 (headphones) + mixer controls present
  QUIN_MI2S_RX Audio Mixer MultiMedia1
```

Playback currently fails after `prepare`/`run` succeed: the DSP never
consumes PCM buffers, so the first write returns `-EIO`.  Ruled out so
far: PAS/SCM sequence, firmware metadata format, crypto/PAS clocks,
interconnect bandwidth, memory carveout placement (buffers placed inside
the TZ-mapped ADSP region), MI2S clock/format (Quinary IBIT clock + CPU
as I2S master), ADM topology defaults.  Remaining suspects are inside the
DSP (ADM/ASM calibration, ACDB) and require the vendor calibration
protocol — not implemented in mainline.

## Kernel

Base: `linux-v7.2.3-r0.tar.gz` (msm8956-mainline)

```bash
tar xzf linux-v7.2.3-r0.tar.gz
cd linux
patch -p1 < ../kernel/vivo-x7-mainline-7.2.3.patch
cp ../kernel/config-vivo-x7 .config
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) Image.gz dtbs modules
```

Note: `msm.ko` and the panel module must also be updated **inside the
initramfs** (`update-initramfs -u`), otherwise the stale copy from the
initramfs is loaded at boot and driver changes appear to have no effect.

## Root filesystem

`rootfs-overlay.tar.gz` contains the userspace bits (configs, services,
vivo-keys, 2016 ADSP firmware):

```bash
sudo tar xzf rootfs-overlay.tar.gz -C /
sudo depmod -a 7.2.3
```

`kernel/vivo-keys.c` is the key remapper / backlight source (build static aarch64).

Desktop: `apt install plasma-mobile plasma-mobile-tweaks`, then select the
`plasma-mobile` session for the user (AccountsService `Session=`).

## Flashing

See `flash/flash.sh` (fastboot, bootfs -> system, rootfs -> userdata sparse).
