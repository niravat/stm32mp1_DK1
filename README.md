# stm32mp1_DK1

A [Buildroot](https://buildroot.org/) tree (based on Buildroot 2026.05.x) with a
custom Linux image for the **STM32MP157A-DK1** Discovery Kit. The image boots to
a Wayland (Weston) desktop and autostarts a Qt6/QML **home automation
dashboard** that shows temperature, humidity and pressure from a **BME280**
sensor connected over I2C.

## Features

- Cortex-A7 (ARMv7 hard-float, glibc) with a Bootlin external toolchain
- TF-A (FIP, `sp_min`) + U-Boot 2026.04 + Linux 6.12.80, systemd init
- Graphics: Mesa3D (Etnaviv GC400), Weston, Qt6 (Quick/QML, Wayland)
- Home automation dashboard started by `home-automation.service` after Weston
- BME280 on I2C5 (GPIO header CN2), read through the kernel IIO `bmp280` driver
- Debug/network tools: Dropbear SSH, i2c-tools, gdb, strace, tcpdump, ethtool, iproute2

## Repository layout

| Path | Purpose |
|------|---------|
| `configs/my_stm32mp157a_dk1_defconfig` | The custom configuration for this project |
| `board/my_dk1/` | Project-specific files: kernel fragments, device tree, rootfs overlay |
| `board/my_dk1/stm32mp157a-dk1-sensors.dts` | Stock DK1 device tree plus I2C5 with a BME280 (address `0x76`) |
| `board/my_dk1/linux-graphics.fragment` | Kernel options for display, Etnaviv GPU and USB HID |
| `board/my_dk1/linux-sensors.fragment` | Kernel options for the BMP280/BME280 IIO driver |
| `board/my_dk1/overlay/` | Rootfs overlay: Weston/dashboard systemd units, static network config, prebuilt `home_automation` and `hello_qml` binaries |
| `board/stmicroelectronics/stm32mp157a-dk1/` | Upstream Buildroot board files (kernel config, extlinux) |
| `*.log` | Logs from earlier builds (reference only) |

The rest of the tree (`package/`, `boot/`, `toolchain/`, `docs/`, ...) is stock Buildroot.

## Building

Host requirements are the usual [Buildroot ones](https://buildroot.org/downloads/manual/manual.html#requirement)
(make, gcc, wget, etc.).

```sh
make my_stm32mp157a_dk1_defconfig
make
```

The result is `output/images/sdcard.img`. The upstream, minimal configuration is
still available with `make stm32mp157a_dk1_defconfig`.

## Flashing and booting

```sh
sudo dd if=output/images/sdcard.img of=/dev/sdX bs=1M conv=fsync status=progress
```

Replace `/dev/sdX` with your microSD device (double-check it, `dd` overwrites it).

1. Insert the microSD card in connector **CN15**.
2. Connect a micro-USB cable to **CN11** and open a serial console on
   `/dev/ttyACM0` (115200 8N1).
3. Power the board with a USB-C cable on **CN6**.

The console is on the UART and Weston/dashboard appear on the display.

## BME280 wiring

The sensor uses I2C5 on the 40-pin header **CN2** (also Arduino D14/D15 on CN13):

| BME280 | CN2 pin |
|--------|---------|
| VCC | 1 (3V3) |
| SDA | 3 (PA12) |
| SCL | 5 (PA11) |
| GND | 6 |

The device tree expects address `0x76`; if your module uses `0x77`, change the
`bme280@76` node in `board/my_dk1/stm32mp157a-dk1-sensors.dts`. Verify on the
target with `i2cdetect -y 4` or by reading
`/sys/bus/i2c/drivers/bmp280/*/iio:device*/in_temp_input`.

## Networking and access

- `end0` has a **static IP** (`192.168.189.59/24`, gateway/DNS `192.168.189.1`),
  defined in `board/my_dk1/overlay/etc/systemd/network/10-end0.network`. Adjust it
  for your network.
- SSH is provided by Dropbear.
- **Security note:** the root password is set in the defconfig
  (`BR2_TARGET_GENERIC_ROOT_PASSWD`). Change it before using the image on any
  shared or untrusted network.

## Further documentation

- Upstream board notes: `board/stmicroelectronics/stm32mp157a-dk1/readme.txt`
- [Buildroot manual](https://buildroot.org/downloads/manual/manual.html) (sources in `docs/manual`; `make manual-text` builds a text version)
- [STM32MP157A-DK1 product page](https://www.st.com/en/evaluation-tools/stm32mp157a-dk1.html)

## License

Buildroot is licensed under GPL-2.0-or-later, see [COPYING](COPYING). Individual
packages carry their own licenses.
