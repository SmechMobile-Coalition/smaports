# SM-T220 boot notes

Facts needed to build a boot image this tablet's bootloader accepts. Taken from
the archived Nura/postmarketOS `device-samsung-gta7litewifi` package and from
testing on the tablet.

## Boot image

- Android boot image **header v2**, page size **2048**.
- Offsets: base `0x40078000`, kernel `0x00008000`, ramdisk `0x11a88000`,
  second `0xbff88000`, tags and DTB `0x07808000`.
- Extra kernel command line from the package: `bootopt=64S3,32N2,64N2`,
  `androidboot.tag=TabA7lite_Huaqin_BSP_20210408174009`, `loop.max_part=7`.

## Constraints from the archived kernel package

- The kernel must be a real **gzip-compressed** `Image` (the `Image.gz` content
  under the name `Image`). An uncompressed image makes the bootloader panic with
  "decompress kernel image fail".
- The device tree must be wrapped with `mkdtboimg` (Android DTB image with the
  64-byte header).

## Display and logs

- The bootloader leaves a scanout buffer at `0x79da0000` (800x1340, stride 3200,
  red at bit 0, alpha at bit 24, `a8b8g8r8`). The board DTS describes it as a
  `simple-framebuffer`.
- pstore/ramoops is at `0x47c90000`, size `0xe0000`. Remove the `ramoops.*`
  arguments from the command line, because the DTS now defines it.
- UART is disabled on this device. Use the screen and pstore for diagnostics.

## Memory protection

The EMI memory firewall faults on any access to the bootloader, TEE, SCP and
SSPM carve-outs. The board DTS lists every one as `no-map`. Do not remove them.
