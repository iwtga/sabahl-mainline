# Mainline Linux / postmarketOS port for the Motorola Moto E13 (sabahl)

A candidate **device tree** and **postmarketOS device package** for the
Motorola Moto E13 (`sabahl`, XT2345-3), a Unisoc T606 (UMS9230) phone.

> **Status: UNTESTED. Never booted on the hardware.**
> Every value was derived from the phone's stock downstream device tree
> (Android build `TLAS33.105-285-7`) and checked against the mainline
> `ums9230.dtsi`. The device tree **compiles cleanly** and all of its
> references resolve, but nothing here has run on a real phone. It is a
> starting point for someone with an unlocked E13, not a finished port.

## Why this exists

The Unisoc T606 / UMS9230 (`qogirl6`) is already being mainlined — the
[`ums9230-mainline`](https://codeberg.org/ums9230-mainline) project has a
kernel and U-Boot fork, and postmarketOS ships a
`linux-postmarketos-unisoc-ums9230` kernel. The SoC support (CPU, UART,
UFS, USB, GPU, suspend) works; what each phone needs is its own board
device tree. No Moto E13 port existed, so this fills in the board half,
derived from the stock firmware, to save the next person the desk work.

## What's here

| File | Purpose |
|---|---|
| `arch/arm64/boot/dts/sprd/ums9230-motorola-sabahl.dts` | The device tree |
| `0001-arm64-dts-sprd-add-Motorola-Moto-E13-sabahl.patch` | Same, as a patch against the [`ums9230-mainline/linux`](https://codeberg.org/ums9230-mainline/linux) `ums9230` branch (adds the Makefile entry) |
| `pmaports/device-motorola-sabahl/` | postmarketOS device package (deviceinfo, APKBUILD) |

## What the device tree enables

Derived with confidence from the stock tree and verified to resolve:

- Debug UART console (`ttyS1`, 115200)
- **eMMC** internal storage (the rootfs device)
- **USB** (OTG/peripheral) — USB networking for bring-up
- **Mali GPU**
- Power / Volume-up / Volume-down keys
- microSD slot
- `bq25601` charger + `sc2730` fuel gauge + battery data
- Marlin3 **Wi-Fi / Bluetooth** combo power/reset

## What is NOT done (needs the hardware)

The phone is **dual-sourced** — each unit has one of two display+touch
modules, and the matching driver has to exist first:

- **Display panel:** ILITEK **ILI9882Q** (BOE) *or* Novatek **NT36528**
  (Tianma), both 720×1600 DSI video-mode. Neither has a mainline DRM panel
  driver. Panel GPIOs (from stock): reset `&ap_gpio 50`, avdd `&ap_gpio 113`,
  avee `&ap_gpio 133`.
  - The sprd DPU/DSI support for UMS9230 is in the `ums9230-mainline/linux`
    fork (Otto Pflüger's "drm: sprd: usable on UMS9230" series, still in
    review for mainline as of early 2026), so the controller side is done;
    only a panel driver is missing.
  - Starting points for one: `chipone,icnl9916` (written for the sibling
    Reeder S19 Max Pro S) and the mainline `panel-ilitek-ili9882t.c` (a
    different but related Ilitek controller). The stock panel init
    sequences are in the downstream `lcd_ili9882q_boe_mipi_hd` /
    `lcd_nt36528_tm_mipi_hd` nodes.
- **Touch:** SPI, `tchip,ilitek` / `novatek,NVT-ts-spi`, no mainline driver.
  irq `&ap_gpio 144`, reset `&ap_gpio 145`.
- **Audio** machine (UCP1301 smart PA + sc2730 codec + modem DAI) and
  **cameras** are not wired up.

The `.dts` has a TODO block with these details inline.

## Building and testing

The device tree builds in a [`ums9230-mainline/linux`](https://codeberg.org/ums9230-mainline/linux)
checkout (`ums9230` branch):

```sh
git am 0001-arm64-dts-sprd-add-Motorola-Moto-E13-sabahl.patch
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- sprd/ums9230-motorola-sabahl.dtb
```

Booting mainline on UMS9230 is done by **chainloading U-Boot** (see the
`ums9230-mainline/u-boot` fork and the Jolla C2 / Reeder work). That path,
and flashing, require an **unlocked bootloader**; the E13 can be unlocked
via [CVE-2022-38694](https://github.com/MotorolaE13/CVE-2022-38694_unlock_bootloader).
Keep a full stock backup first — this is experimental and can leave the
phone unbootable until you restore stock.

If you boot it, please open an issue with what came up (serial console,
USB, storage) and which display/touch module your unit has.

## Notes for upstreaming

The patch is authored under the GitHub no-reply identity. The kernel DCO
requires a real `Signed-off-by`, so **add your own sign-off** before
sending it to the `ums9230-mainline` project or a mailing list.

## Credits

- Board values: the phone's stock firmware (see
  [iwtga/moto-e13](https://github.com/iwtga/moto-e13)).
- SoC support and method: the
  [`ums9230-mainline`](https://codeberg.org/ums9230-mainline) project and
  Otto Pflüger's Reeder S19 Max Pro S device tree.
- Bootloader unlock research: the [MotorolaE13](https://github.com/MotorolaE13) group.
- Offered upstream: [ums9230-mainline/linux#23](https://codeberg.org/ums9230-mainline/linux/issues/23).
- Written with AI assistance (Claude).

## Licence

The device tree is `GPL-2.0-OR-MIT` (SPDX header in the file). The
postmarketOS package files are MIT, matching pmaports convention.
