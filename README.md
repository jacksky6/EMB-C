# EMB

[中文](README_CN.md)

EMB-C is a single-board solution for a two- to five-lane EMU.

Happy Hare has integrated support for the EMB-C board via
[PR #1501](https://github.com/moggieuk/Happy-Hare/pull/1501). Support is currently available in the
[development branch](https://github.com/moggieuk/Happy-Hare/tree/development) and will be included
in the stable 4.3 release.

AFC has also added support for the EMB-C board, and
[PR #925](https://github.com/AFCProject/AFC-Klipper-Add-On/pull/925) has been merged into its main branch.

## Required I2C add-on and firmware compatibility

> [!IMPORTANT]
> **EMB-C has an onboard TCA9548A I2C multiplexer. Install and configure the
> [TCA9548A Klipper add-on](https://github.com/jacksky6/TCA9548A-klipper-addon)
> to use the temperature/humidity sensors connected through it.** This is required
> with both Happy Hare and AFC; their board support does not replace the add-on.

The add-on selects the appropriate I2C channel for each sensor. Its ability to
catch supported environment sensor I2C errors and retry without stopping Klipper
depends on the firmware's I2C protocol:

- **Klipper:** use **`v0.13.0-525-g8965958` or newer**, including
  [commit `8965958a8b6c`](https://github.com/Klipper3d/klipper/commit/8965958a8b6c).
  This adds the `i2c_transfer` protocol with `i2c_bus_status` responses, allowing
  the add-on to handle errors such as `NACK` and `BUS_TIMEOUT` on the host.
  **Update the Klipper host software and rebuild and flash the EMB-C MCU firmware
  from matching source.** Updating only the host software is insufficient.
- **Kalico:** the current main branch does **not** support this I2C error-reporting
  feature. The add-on can run in legacy mode, but a missing or faulty sensor may
  still cause an MCU shutdown and stop Kalico. Older Klipper versions have the same
  limitation; installing the add-on alone does not enable error recovery.

See the add-on's [installation guide](https://github.com/jacksky6/TCA9548A-klipper-addon#installation)
and [I2C recovery feature check](https://github.com/jacksky6/TCA9548A-klipper-addon#i2c-recovery-check)
for setup and compatibility checks. Recovery applies to the add-on's supported
temperature/humidity sensor communication errors; configured temperature limit
violations still trigger the normal Klipper safety shutdown.

## Board configuration templates

- [Happy-Hare-Config](Happy-Hare-Config/README.md): Happy Hare configuration templates.
- [AFC-Config](AFC-Config/README.md): AFC configuration templates.

Before replacing any existing configuration with these templates, back up the original files. This makes it easier to recover from or investigate compatibility issues after Happy Hare or AFC upgrades.

Hardware documentation and further setup details will be added later.

![EMB-C front view](assets/EMB-Front.jpg)

## Wiring diagram

![EMB-C board wiring diagram (single-lane example)](assets/emb_wiring_diagram.jpg)

## Installation examples

![EMB-C installed in EMU enclosures](assets/2.jpg)

## Firmware flashing guide (EMB-C V1)

### 1. Choose a connection and flashing method

EMB-C V1 uses an **STM32G0B1RBT6** MCU with an **8 MHz crystal**. Katapult
(formerly CanBoot) is optional. This guide uses Katapult for CAN updates; USB
serial and CAN firmware can also be flashed directly through the MCU's USB DFU mode.

| Connection / update method | Klipper bootloader offset | Flashing path |
| --- | --- | --- |
| CAN with Katapult | `8KiB bootloader` | Install Katapult once over USB DFU, then update Klipper over CAN |
| CAN without Katapult | `No bootloader` | Flash Klipper over USB DFU |
| USB serial without Katapult | `No bootloader` | Flash Klipper over USB DFU |

Run the commands below in an SSH terminal on the Linux Klipper host. They assume
Klipper is in `~/klipper`, its Python environment is `~/klippy-env`, and the CAN
interface is `can0`. The host needs a working Klipper build environment;
USB DFU flashing also requires `dfu-util`, and `lsusb` comes from `usbutils`.

For CAN, configure the host interface first and use the **same bitrate on the host,
Katapult, and Klipper**; the examples use `1000000` bit/s. Connect 24V, GND, CAN-H,
and CAN-L according to the board labels. Remove the **VBUS / 5V USB jumper** for
normal 24V-powered use.

A CAN bus needs **two 120Ω termination resistors, one at each end**. Enable the
EMB-C `120R` jumper only if the board is an endpoint requiring termination; count
any resistor already present on the adapter. With all power off, CAN-H to CAN-L
should measure about 60Ω. See [Klipper's CAN wiring guidance](https://www.klipper3d.org/CANBUS.html#terminating-resistors).

![EMB-C V1 CAN, 24V power, and termination jumper locations](assets/flash-can-power-termination.png)

Flash only while the printer is idle. Stop the Klipper service before flashing
and start it again after the board is running the new firmware.

### 2. Install Katapult (optional, for CAN updates)

Skip this section if you will flash Klipper directly through DFU.

```bash
cd ~
git clone https://github.com/Arksine/katapult
cd ~/katapult
make clean
make menuconfig
```

If Katapult is already downloaded, use the existing directory instead of cloning again.
Select these settings:

| Katapult setting | Value |
| --- | --- |
| Micro-controller Architecture | `STMicroelectronics STM32` |
| Processor model | `STM32G0B1` |
| Build Katapult deployment application | `Do not build` |
| Clock Reference | `8 MHz crystal` |
| Communication interface | `CAN bus (on PB8/PB9)` |
| Application start offset | `8KiB offset` |
| CAN bus speed | `1000000` (or your bus bitrate) |
| Support bootloader entry on rapid double click of reset button | Enabled |
| Enable bootloader entry on button (or gpio) state | Disabled |
| Enable Status LED | Disabled |

![Katapult configuration for STM32G0B1, 8 MHz crystal, CAN PB8/PB9, and 8 KiB offset](assets/flash-katapult-menuconfig.png)

Press `Q`, save with `Y`, then build:

```bash
make
```

The output is `~/katapult/out/katapult.bin`.

![Katapult build output](assets/flash-katapult-build.png)

Enter USB DFU mode using the [DFU instructions below](#enter-dfu-mode), confirm
that `lsusb` lists `0483:df11`, then flash **from the Katapult directory**:

```bash
cd ~/katapult
make flash FLASH_DEVICE=0483:df11
```

![Initial Katapult flashing over USB DFU](assets/flash-katapult-dfu.png)

After flashing, disconnect USB and remove the VBUS jumper before using 24V power.
Connect CAN and 24V, then query the board:

```bash
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```

If necessary, rapidly double-click Reset to enter Katapult. Record the board's
own `canbus_uuid`; the value in the screenshot is only an example. A fresh
Katapult installation may identify itself as `Application: CanBoot`.

![CAN UUID query with Katapult running](assets/flash-katapult-can-query.png)

### 3. Build Klipper firmware

```bash
cd ~/klipper
make clean
make menuconfig
```

| Klipper setting | Value |
| --- | --- |
| Enable extra low-level configuration options | Enabled |
| Micro-controller Architecture | `STMicroelectronics STM32` |
| Processor model | `STM32G0B1` |
| Clock Reference | `8 MHz crystal` |
| Bootloader offset, without Katapult | `No bootloader` |
| Bootloader offset, with the Katapult setup above | `8KiB bootloader` |
| Communication interface, USB serial | `USB (on PA11/PA12)` |
| Communication interface, CAN | `CAN bus (on PB8/PB9)` |
| CAN bus speed, if using CAN | `1000000` (must match the host and Katapult) |

Choose **one** communication interface. The bootloader offset must match the
board's actual bootloader installation; the screenshot shows the **CAN + Katapult** case.

![Klipper configuration for CAN with an 8 KiB Katapult bootloader](assets/flash-klipper-menuconfig.png)

Press `Q`, save with `Y`, then build:

```bash
make
```

The output is `~/klipper/out/klipper.bin`. Build from the Klipper source matching
your host, including the I2C error-reporting support described earlier.

![Klipper build output and klipper.bin location](assets/flash-klipper-build.png)

### 4. Flash or update Klipper through Katapult over CAN

Use this method after installing Katapult and building Klipper with the matching
`8KiB bootloader` offset and CAN interface. Connect CAN and 24V, with the VBUS
jumper removed. Query the UUID as shown above; if needed, double-click Reset
to enter Katapult.

Replace `YOUR_CAN_UUID` with your board's actual UUID:

```bash
cd ~/katapult/scripts
python3 flashtool.py -i can0 -f ~/klipper/out/klipper.bin -u YOUR_CAN_UUID
```

![Klipper CAN flashing with Katapult and Programming Complete output](assets/flash-klipper-katapult.png)

After `Programming Complete`, query again before Klipper claims the device:

```bash
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```

The board should now report `Application: Klipper`. Devices already configured
by a running Klipper host do not appear in this query. Use the actual UUID in
the MCU section of your Happy Hare or AFC board configuration:

```ini
canbus_uuid: YOUR_CAN_UUID
```

For later updates, rebuild Klipper with the same settings and repeat the flash
command. The flash tool can request bootloader entry from running Klipper MCU
firmware; if that fails, use the configured double-click Reset entry.

### 5. Flash Klipper directly through USB DFU

This is the direct flashing path for USB serial or CAN **without Katapult**.
Build Klipper with `No bootloader` and your chosen communication interface first.

<a id="enter-dfu-mode"></a>

#### Enter DFU mode

If powering the board only from USB for flashing, fit the **VBUS / 5V USB jumper**.
If the board is powered from 24V, leave that jumper removed and use the Reset
sequence below. Use a USB-C **data** cable to connect the board to the host.

![EMB-C V1 BOOT button and VBUS jumper locations; NRST is directly above BOOT](assets/flash-dfu-boot-vbus.png)

- **Starting with the board fully unpowered:** hold BOOT, plug in USB to power
  the board, then release BOOT.
- **With the board already powered:** connect USB, hold BOOT, press and release
  Reset (NRST), then release BOOT.

Check for the STM32 DFU device:

```bash
lsusb
```

It should list `0483:df11` (`STM Device in DFU Mode`). If not, repeat the BOOT /
Reset sequence and check the data cable and power source.

![lsusb listing the STM32 DFU device 0483:df11](assets/flash-dfu-lsusb.png)

#### Write Klipper firmware

With the board in DFU mode, run **from the Klipper directory**:

```bash
cd ~/klipper
make flash FLASH_DEVICE=0483:df11
```

Enter the host's sudo password if prompted. If `dfu-util` is missing, install
the `dfu-util` package on the host; a missing `make` command requires the build
tools instead.

![Direct Klipper DFU flash showing a completed download and a subsequent status error](assets/flash-klipper-dfu.png)

The original screenshot shows `File downloaded successfully` followed by an
`Error during download get_status` message. **Verify that the board boots and
enumerates with the expected firmware before treating this as a successful
flash.** Investigate other errors or a board that does not restart correctly.

Disconnect USB, remove the VBUS jumper, and restore normal 24V power. For USB
serial operation, reconnect the data cable and find the device path:

```bash
ls /dev/serial/by-id/
```

![USB serial path for a Klipper STM32G0B1 device](assets/flash-usb-serial-id.png)

Copy your board's complete `/dev/serial/by-id/usb-Klipper_stm32g0b1xx_...-if00`
path into the appropriate MCU section as `serial: ...`; do not copy the example
device ID from the screenshot. For direct CAN firmware, use the CAN UUID query
and `canbus_uuid` setting from the previous section instead. Start the Klipper
service after updating the board configuration.
