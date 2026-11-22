# Known Issues

- **Random crashes with CPU frequency scaling (found 21./22.11., fixed 22.11. with patch 0059).** With `sprd-cpufreq-v2` loaded,
  the phone crashed every 10–40 minutes under load (Firefox + video) and sometimes even when idle: Oopses and panics
  in unrelated places (scheduler, timer, cpuidle), single flipped bits in kernel code as seen by one core, registers
  read as zero. Cause: both CPU clusters share one supply (`DCDC_CPU`, bootloader: `power.from.extern=0`), but the
  firmware programs the voltage only for the cluster that is being switched and ignores the other one. Example: little
  cores at 1612 MHz need 928 mV; switching the big cores down to 768 MHz drops the supply to 750 mV and the phone
  resets instantly.
  - Proven on two phones: without frequency scaling (fixed 1.0 V from the bootloader) 60 min stress on all 8 cores
    without a single error; with each cluster held at a fixed frequency also stable.
  - **Fix:** the cpufreq driver couples both clusters, so the shared supply always covers the higher demand
    (patch 0059). A stress test that crashed within one minute ran 30 minutes without an error, and daily use with
    Firefox and video ran 67 minutes without a single Oops (crashed after 9–40 minutes before). The phone also feels
    smoother, because the little cores no longer drop to 614 MHz while the big cores are active (slightly higher idle
    power, to be measured). The coupling can be switched off at runtime:
    `echo 0 | sudo tee /sys/module/sprd_cpufreq_v2/parameters/couple_clusters`.
  - **If you run an older kernel without patch 0059:** `sudo systemctl disable redmi-cpufreq.service` and reboot
    (stable, but slower).
  - Crash reports survive a reboot via pstore/ramoops: `/var/lib/systemd/pstore/`.
- **Audio DMA use-after-free after a stop (found 21.11., fixed with patch 0058).** `sprd-pcm-dma` reused a DMA descriptor
  that was freed on `TRIGGER_STOP` when PipeWire restarted a stream (e.g. after an xrun) → Oops in
  `vchan_tx_submit` at `dead000000000108`. Fixed by building a new descriptor in `prepare()` (patch 0058). The same bug is
  in mainline.
- **Kernel too large → no boot after power-off.** Keep the image well below ~48 MB (the bootloader's load area).
  A warm reboot may still work, which hides the problem.
- **Slot b falls back to Android after 7 boots** if `redmi-boot-ok.service` is missing — it marks slot b as
  successfully booted (see BUILDING.md, section 4).
- **USB network interface name on the PC changes on every boot** (no fixed gadget MAC yet); `werkzeuge/pc/net.sh`
  finds it.
- **Wi-Fi:** first packet to the phone takes ~0.25 s (the phone sleeps between beacons and wakes every DTIM — normal
  power saving). DHCP takes 14–45 s after connecting; right after boot the first WPA2 handshake sometimes times out (reason 15) and `wpa_supplicant` reconnects by itself a few seconds later. Switching Wi-Fi off (`redmi-wlan.sh aus`) disconnects at once, but the Wi-Fi core itself only stays off from the next boot on. Upload rate to the access point is low (6 Mbit/s).
- **I²C controller reports no NACK:** empty addresses return the last value read — never trust a bus scan alone.
- **No suspend** (deep sleep of the whole SoC): known obstacles from the related RG Rotate project (same PMIC):
  fuel gauge `power-supplies`, watchdog without sleep callbacks, USB wake interrupt.
- **USB host DMA:** only the DMA path works (PIO path, `musb_hdrc.use_dma=0`, is broken).

Found something new? Add it here — with date, what you did and what you saw.
- **Audio needs mixer settings before the first playback** (no UCM profile yet): `TX0 SEL` = IIS0, `RX0 SEL` = IIS1,
  `FE_FAST_PLAYBACK TX Switch` and `FE_CAPTURE_DSP RX Switch` on, `TX0 MIXER0 Mode` = NOT_MIX, then `Headphone`/`Speaker`
  switches. Playing before `FE_FAST_PLAYBACK TX Switch` is on leaves the audio DMA stuck until the next reboot. The
  loudspeaker is already loud at `SPK Volume` 0 — start quiet. Details in STATUS.md, row "Ton".
