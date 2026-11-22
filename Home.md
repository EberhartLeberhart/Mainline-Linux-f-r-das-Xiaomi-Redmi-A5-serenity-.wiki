# Redmi A5 Mainline — Hardware Status

Mainline Linux (7.1-rc1) with Ubuntu 24.04 on the **Xiaomi Redmi A5 (serenity)** — Unisoc T7250 / UMS9230E, instead of
Android. Code, patches and the full evidence log live in the
[repository](https://github.com/EberhartLeberhart/Mainline-Linux-f-r-das-Xiaomi-Redmi-A5-serenity-);
**build it yourself:** [BUILDING.md](https://github.com/EberhartLeberhart/Mainline-Linux-f-r-das-Xiaomi-Redmi-A5-serenity-/blob/main/BUILDING.md).

> **Everyone may edit this wiki** — additions from other Redmi A5 / Poco C71 owners are welcome.
> Please **never post full MAC addresses, serial numbers or IMEIs** (also not inside logs), and mark guesses as guesses.

Legend: ✅ works · 🟡 works partly / with limits · ❌ not working yet · ⏸️ on hold on purpose · ❓ unknown

*Status as of 8 November 2026. Every ✅ is backed by a dated log or measurement in
[STATUS.md](https://github.com/EberhartLeberhart/Mainline-Linux-f-r-das-Xiaomi-Redmi-A5-serenity-/blob/main/STATUS.md) (German).*

## Core

| Component | Chip / block | Driver | Status | Notes |
|---|---|---|---|---|
| CPU | 6× Cortex-A55 + 2× Cortex-A75 | PSCI, `sprd-cpufreq-v2` | ✅ | all 8 cores, deep idle on all cores, frequency scaling (A55 614–1612 MHz, A75 768–1820 MHz). Both clusters share one supply; the driver keeps it high enough for both (patch 0059, see [[Known Issues]]) |
| Boot | bootloader (LK), A/B slots | — | ✅ | cold and warm boot reliable; Linux on slot b, Android stays on slot a as rescue |
| Root filesystem check | — | systemd-fsck | ✅ | `/` is mounted read-only first and checked (and repaired) on every boot (since 7 Nov 2026) |
| Kernel size | — | — | 🟡 | must stay well below ~48 MB or it won't boot after a real power-off (slim config: ~28 MB) |
| eMMC | SDHCI | `sdhci-sprd` | ✅ | root filesystem on `userdata` |
| microSD | SDHCI | `sdhci-sprd` | ✅ | SDXC, high speed (~21 MB/s read); UHS not yet |
| Thermal | 11 zones | `sprd-thermal` | ✅ | passive 70 °C (CPU and GPU throttle), critical 110 °C (shutdown) |
| Watchdog | PMIC + AP watchdog | `sprd-wdt` | ✅ | PMIC watchdog stopped, AP watchdog bound — no surprise reboots |
| Suspend (deep sleep) | — | — | ❌ | not needed for server use; see Known Issues |

## Power

| Component | Chip / block | Driver | Status | Notes |
|---|---|---|---|---|
| PMIC | SC2730 | `sc27xx` family | ✅ | regulators, ADC, eFuse, RTC, power-off, reboot |
| Battery gauge | SC2730 FGU | `sc27xx-fuel-gauge` | ✅ | voltage, charge level, current, battery temperature |
| Charger | SGM41513 (I²C) | own scripts | 🟡 | controlled over I²C (charge limit for server use, input limit, OTG 5 V); no kernel charger driver yet |
| Real-time clock | SC2730 | `rtc-sc27xx` | ✅ | |
| Idle consumption | — | — | ✅ | ~41 mA with display off (panel supply switched off by the kernel) |

## Display and input

| Component | Chip / block | Driver | Status | Notes |
|---|---|---|---|---|
| Display | DPU + DSI, panel C3Z_42 (NT36528, 720×1640) | `sprd-drm` + own panel driver | ✅ | kernel powers the panel itself, brightness, sleep/wake, ESD check every 3 s |
| Display, 2nd panel variant | panel C3Z_36 (other chip, probably TD4160) | own panel driver | 🟡 | picture works (build `vendor_boot` with `PANEL=c3z36`), touch not yet; check your variant: `lcd_name` in the boot arguments, see BUILDING.md |
| Touchscreen | NT36528 (TDDI, SPI) | `nt36xxx_spi` (RFC) + NT36528 support | ✅ | follows the panel (sleeps/wakes with it), reloads its firmware after a crash |
| Buttons | PMIC EIC + GPIO 124 | — | ✅ | power, volume up/down |
| Vibration motor | SC2730 | `sc27xx-vibra` | ✅ | force feedback |
| Fingerprint sensor | ❓ | — | ❌ | later |

## Graphics and multimedia

| Component | Chip / block | Driver | Status | Notes |
|---|---|---|---|---|
| GPU | Mali-G57 (1 core) | Panfrost + Mesa | ✅ | OpenGL ES 3.1, 384–850 MHz, rendering straight to the display (60 FPS with vsync) |
| Vulkan | Mali-G57 | panvk | ❌ | Mesa does not support the Mali-G57 in panvk yet |
| Video decoding | VPU | — | ❌ | no node in the device tree, no driver |
| Audio | audio DSP, VBC, MCDT, SC2730 codec, AW8738-type amplifier | Otto Pflüger's ASoC drivers + own speaker path | 🟡 | **headphones and loudspeaker play music** (since 8 Nov 2026); mixer controls still set by hand (no UCM profile yet, see Known Issues); earpiece, microphone and headphone detection not yet |
| Camera | — | — | ❌ | later |

## Connectivity

| Component | Chip / block | Driver | Status | Notes |
|---|---|---|---|---|
| USB device mode | MUSB | `musb-sprd` | ✅ | network (NCM) + serial console (ACM), SSH over USB |
| USB host mode | MUSB | `musb-sprd` | ✅ | through a powered hub; USB Ethernet (RTL8153) works |
| USB role switching | — | own service | 🟡 | automatic, rare failure |
| Wi-Fi | Marlin3 in the WCN core (SC2355) | `sprd_wcn`, `sprd_sipc`, `sc23xx_wlan` (Otto Pflüger) | ✅ | 2.4 + 5 GHz, WPA2, DHCP, SSH over Wi-Fi; fixed MAC derived from the chip ID; reachable from the LAN (ARP); autostart with on/off switch (`redmi-wlan.sh an\|aus`); firmware must come from your own phone |
| Bluetooth | WCN core | `btsprdsipc` (Otto Pflüger) + own fix | ✅ | Bluetooth 5.0, Classic + LE, scanning works, autostart with on/off switch (`redmi-bt.sh an\|aus`); two config files must come from your own phone; pairing and audio not tested yet |
| FM radio / GNSS | WCN core | — | ❌ | |
| Mobile (LTE) | modem + TEE | — | ⏸️ | deliberately on hold until the legal side is clear: an inquiry to Germany's Federal Network Agency (Bundesnetzagentur) was sent on 23 Oct 2026, the answer is still pending (a reminder is planned for the end of November) |

## Help wanted

- **Poco C71:** is it really the same hardware? A `cat /proc/device-tree/compatible` from Android, or the board name
  from the boot log, would already help.
- Test reports of [BUILDING.md](https://github.com/EberhartLeberhart/Mainline-Linux-f-r-das-Xiaomi-Redmi-A5-serenity-/blob/main/BUILDING.md)
  (some steps are not re-verified yet).

See also: [[Known Issues]]
