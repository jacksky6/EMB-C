# EMB

[中文](README_CN.md)

EMB-C is a single-board solution for a two- to five-lane EMU.

Happy Hare has integrated support for the EMB-C board via
[PR #1501](https://github.com/moggieuk/Happy-Hare/pull/1501). Support is currently available in the
[development branch](https://github.com/moggieuk/Happy-Hare/tree/development) and will be included
in the stable 4.3 release.

AFC has also added support for the EMB-C board, and
[PR #925](https://github.com/AFCProject/AFC-Klipper-Add-On/pull/925) has been merged into its main branch.

- [Happy-Hare-Config](Happy-Hare-Config/README.md): Happy Hare configuration templates.
- [AFC-Config](AFC-Config/README.md): AFC configuration templates.

Before replacing any existing configuration with these templates, back up the original files. This makes it easier to recover from or investigate compatibility issues after Happy Hare or AFC upgrades.

Hardware documentation and further setup details will be added later.

![EMB-C front view](assets/EMB-Front.jpg)

## Wiring diagram

![EMB-C wiring to the EMU hatch and front button boards](assets/1.jpg)

![EMB-C board wiring diagram (single-lane example)](assets/emb_wiring_diagram.jpg)

## Installation examples

![EMB-C installed in EMU enclosures](assets/2.jpg)
