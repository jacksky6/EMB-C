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
