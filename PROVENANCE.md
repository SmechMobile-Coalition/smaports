# Provenance

Where the material in this repository came from. Authorship and licenses stay
as found.

## SM-T220 mainline port (`maintained`)

| What | Source | License | Notes |
|---|---|---|---|
| 26 MT6765 kernel patches (`patches/mt6765-mainline/`) | [TheKnightSky/linux-mt6765](https://github.com/TheKnightSky/linux-mt6765), branch `mt6765-devel` | GPL-2.0 (Linux kernel) | Authors: Arseniy Velikanov (most), evilMyQueen, Jakub Ludera. Each patch keeps its original `From:` author. Patches 0007 and 0010 needed patch fuzz to apply on Linux 6.18.9. |
| Board device tree (`mt6765-samsung-gta7litewifi.dts`) | Written here on top of the shared `mt6765.dtsi` from the series above | GPL-2.0 | Board data (reserved memory, framebuffer, pstore addresses) read from the stock Samsung device tree and from the running tablet. |
| Samsung stock kernel source | Samsung Open Source Release Center, `SM-T220_14_Opensource.zip` (T220XXSAEYE4) | GPL-2.0 | **Not included** in this repository. Used as a reference for Himax touch, audio and Wi-Fi driver ports. |

Patches the series author published that are **not** imported: a panel test
commit, a work-in-progress defconfig, and two other devices' board files.

## Old downstream packages (`archived`)

| What | Source | License |
|---|---|---|
| `device-samsung-gta7litewifi`, `linux-samsung-gta7litewifi` | postmarketOS / Nura `pmaports`, `device/archived/` | MIT (packaging); kernel source GPL-2.0 |

They were removed from `pmaports` under the organization policy and moved here.
