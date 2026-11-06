# Known Issues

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
