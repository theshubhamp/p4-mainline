# Patch index

Apply in numerical order against Linux 7.4. See the [build instructions](../README.md#apply).

| Patch | Area | Change |
| --- | --- | --- |
| [0001](0001-cmc623-binding.patch) | Panel binding | Describe the CMC623 I²C interface and eight panel control signals. |
| [0002](0002-cmc623-panel.patch) | Panel driver | Sequence power and reset, program the LSI converter and check the input size before enabling LVDS and the backlight. |
| [0003](0003-p4-board-binding.patch) | Board binding | Register the Samsung GT-P7500 as a Tegra20 board. |
| [0004](0004-p4-dts.patch) | Board device tree | Register the DTB target, reserve firmware and RAM console memory and route USB to the application processor. |
| [0005](0005-p4-display.patch) | Display | Set the display clock parent to 137.5 MHz and connect the first RGB output to the 1280 × 800 panel. |
| [0006](0006-p4-touch.patch) | Touch | Connect the maXTouch controller at address 0x4c, describe its supply, reset and interrupt, and use programmed I/O on I²C2. |
| [0007](0007-brcmfmac-p4-ht20.patch) | Wi-Fi channel width | Keep the P4 BCM4330 at its default 2.4 GHz width to avoid invalid HT40 channel reports. |
| [0008](0008-p4-wifi.patch) | Board Wi-Fi | Route SDMMC1 to the BCM4330, configure four-bit SDIO and sequence the 32 kHz clock and WLAN enable signal. |
| [0009](0009-p4-emmc.patch) | eMMC | Enable eight-bit SDMMC4 and use the Tegra alternate GPT search for the Samsung partition map. |
| [0010](0010-bcm4330-le-events.patch) | Bluetooth events | Restore Bluetooth 4.0 LE events on BCM4330B1 UART firmware build 0525, which omits LE commands from its bitmap. |
| [0011](0011-p4-bluetooth.patch) | Board Bluetooth | Connect the radio to UARTC with flow control, the 32 kHz clock, power, reset and both wake signals. |
| [0012](0012-p4-gauge-binding.patch) | Fuel gauge binding | Describe the preconfigured P4 MAX17042 and its 10 mΩ sense resistor. |
| [0013](0013-max17042-p4-read-only.patch) | Fuel gauge driver | Reuse measurement conversions while skipping initialization writes and refusing register writes. |
| [0014](0014-p4-battery.patch) | Board sensing | Connect the GPIO I²C fuel gauge and read the active-low power-present and charger status signals. |
| [0015](0015-p4-audio.patch) | Audio | Connect the WM8994 control bus, I²S1, master clock and stereo output routes. |
| [0016](0016-p4-charge-binding.patch) | Charger binding | Describe the two control lines and references to the charger and gauge. |
| [0017](0017-p4-charge-control.patch) | Charger driver | Add opt-in USB charging with periodic gauge checks and a two-hour limit. |
| [0018](0018-p4-charge-gpios.patch) | Board charging | Wire the enable and current selection pins to the supervised controller. |
| [0019](0019-p4-mic.patch) | Internal microphone | Connect both IN1L inputs and switch microphone bias on PX6 during capture. |
| [0020](0020-p4-backlight.patch) | Backlight | Expose manual CMC623 PWM, switch off at zero and restore the requested level on panel wake. |
| [0021](0021-p4-tps6586x.patch) | Power management | Enable the TPS658624 on DVC and describe the regulator supplies and boot voltages. |
| [0022](0022-p4-auto-charge.patch) | Automatic USB charging | Supervise low-current charging in the kernel with hysteresis, a session timer and manual inhibition. |
| [0023](0023-p4-rtc-binding.patch) | RTC binding | Document the four selectable TPS6586x crystal loads. |
| [0024](0024-p4-rtc-load.patch) | RTC driver | Read the crystal load from the parent PMIC, retaining the existing default elsewhere. |
| [0025](0025-p4-rtc-clock.patch) | P4 clock | Select 12.5 pF to keep the 32 kHz reference running with USB present, charging inhibited and the panel off. |
| [0026](0026-p4-nct1008.patch) | Temperature | Describe the NCT1008 GPIO bus and its LDO6 supply. |
| [0027](0027-p4-bh1721.patch) | Ambient light | Add the BH1721 while leaving the shared audio enable asserted. |
| [0028](0028-p4-motion.patch) | Motion | Connect the MPU3050 to I²C1 and the KXTF9 behind its bypass gate. |
| [0029](0029-p4-ak8975.patch) | Compass | Poll the AK8975 on its own GPIO bus. |
| [0030](0030-p4-sensor-matrices.patch) | Orientation | Use Samsung's P4 sensor initialization table for the KXTF9 and AK8975. |
| [0031](0031-mpu3050-axis.patch) | Gyroscope | Parenthesize the MPU3050 axis argument so direct reads select the correct register pairs. |
