# Samsung Galaxy Tab 10.1 · P4

**Tested kernel: [Linux 7.4](https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.4.tar.xz)**

A kernel patch series for the Samsung Galaxy Tab 10.1 GT-P7500
(`p4`, NVIDIA Tegra 20). The [31 patches](patches/README.md) cover the
board device tree, display, touch, USB, eMMC, Wi-Fi, Bluetooth, audio,
power management and sensors.

Testing covered the 3G model with the LSI CMC623 panel. The GT-P7510
(`p4wifi`) and other panel variants are untested.

## Apply

Start with a clean Linux Git checkout at `v7.4`. From its root, with
this repository in the adjacent directory, run

```sh
git am ../p4-mainline/patches/*.patch
```

## Build the device tree

With a 32-bit ARM toolchain configured, run

```sh
make ARCH=arm tegra_defconfig
make ARCH=arm nvidia/tegra20-samsung-p4.dtb
```

The DTB is written to
`arch/arm/boot/dts/nvidia/tegra20-samsung-p4.dtb`.
Keep `gpt` on the kernel command line so Linux finds the tablet’s
partition table. Enable these options alongside the Tegra platform
drivers.

| Subsystem | Kernel options |
| --- | --- |
| Display and backlight | `DRM_TEGRA`, `DRM_PANEL_SAMSUNG_P4_CMC623`, `BACKLIGHT_CLASS_DEVICE`, `I2C_GPIO`, `CMA`, `DMA_CMA` |
| Touch | `I2C_TEGRA`, `INPUT_EVDEV`, `TOUCHSCREEN_ATMEL_MXT` |
| USB serial | `USB_TEGRA_PHY`, `USB_CHIPIDEA`, `USB_CHIPIDEA_TEGRA`, `USB_CHIPIDEA_UDC`, `USB_G_SERIAL` |
| eMMC and SDIO | `MMC_SDHCI_TEGRA`, `MMC_BLOCK`, `MMC_BLOCK_MINORS=16`, `EFI_PARTITION`, `EXT4_FS` |
| Wi-Fi | `PWRSEQ_SIMPLE`, `CFG80211`, `BRCMFMAC`, `BRCMFMAC_SDIO`, `FW_LOADER` |
| Bluetooth | `SERIAL_TEGRA`, `SERIAL_DEV_BUS`, `BT_HCIUART`, `BT_HCIUART_SERDEV`, `BT_HCIUART_BCM` |
| Audio | `MFD_WM8994`, `REGULATOR_WM8994`, `SND_SOC_TEGRA20_I2S`, `SND_SOC_TEGRA20_DAS`, `SND_SOC_TEGRA_WM8994`, `SND_SOC_WM8994` |
| Power and clock | `MFD_TPS6586X`, `REGULATOR_TPS6586X`, `GPIO_TPS6586X`, `RTC_DRV_TPS6586X` |
| Battery and charging | `POWER_SUPPLY`, `BATTERY_MAX17042`, `CHARGER_GPIO`, `CHARGER_SAMSUNG_P4` |
| Sensors | `SENSORS_LM90`, `IIO`, `I2C_MUX`, `MPU3050_I2C`, `KXCJK1013`, `AK8975`, `BH1750` |

## Firmware

Copy these files from the tablet’s Android system image to
`/lib/firmware/brcm/`. Include them in the initramfs if the drivers
probe before the root filesystem is mounted.

| Linux filename | Android source |
| --- | --- |
| `brcmfmac4330-sdio.bin` | `/system/etc/wifi/bcmdhd_sta.bin` |
| `brcmfmac4330-sdio.samsung,p4.txt` | `/system/etc/wifi/nvram_net.txt` |
| `BCM4330B1.hcd` | `/system/etc/firmware/bcm4330B1.hcd` |

Set `macaddr` in the calibration file to the tablet’s Wi-Fi address.
Install `regulatory.db` and `regulatory.db.p7s` from `wireless-regdb`
under `/lib/firmware/`.

If Bluetooth reports a placeholder address, read the tablet’s address
from `/efs/bluetooth/bt_addr` with EFS mounted read-only (`ro,noload`).
Apply it with BlueZ `btmgmt public-addr` while the controller is off.

## License

[GPL-2.0-only](LICENSE). Individual kernel files retain their SPDX terms.
