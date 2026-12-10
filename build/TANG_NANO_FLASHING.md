# Flashing the Tang Nano 20K

The Tang Nano 20K needs firmware before it can act as the Stargate's Z80, V9958 video chip and more. The [assembly guide](README.md) says to program it before cold test 2. This page shows how.

The firmware is Javier Abadia's **[MSXgoauldSD_tn20k](https://github.com/jabadiagm/MSXgoauldSD_tn20k)**. Use that project's original firmware: the Gradiente Expert version does not work on the Stargate.

## What gets flashed

Both parts go into the Tang's **external SPI flash**, and the Stargate needs **both**:

| Part | File in MSXgoauldSD_tn20k | Flash address | What it is |
|---|---|---|---|
| 1. FPGA bitstream | `fpga/impl/pnr/Z80_goauld.fs` | start of flash | the hardware: Z80, V9958 with HDMI, PSG, OPLL, mapper, SD… |
| 2. ROM pack | `fpga/src/rom/goauld_rom_int.bin` | **0x200000** | the software: MSX2+ BIOS and sub-ROM, Kanji, Nextor, the ESP8266 UNAPI driver and the config storage |

`goauld_rom_int.bin` is the international MSX2+ ROM pack, the one used on a working v2.1.3 build. The same folder has `goauld_rom_japan.bin`, a Japanese variant. Flash only one of them.

Take both files from the **same checkout** of MSXgoauldSD_tn20k, so the bitstream and the ROM pack match.

## Before you start

1. **Get the files.**
   ```sh
   git clone https://github.com/jabadiagm/MSXgoauldSD_tn20k.git
   cd MSXgoauldSD_tn20k
   ```
2. **Install [openFPGALoader](https://github.com/trabucayre/openFPGALoader).**
   - Fedora: `sudo dnf install openFPGALoader`
   - Debian/Ubuntu: `sudo apt install openfpgaloader`
   - macOS: `brew install openfpgaloader`
   - Others: see the [openFPGALoader install guide](https://trabucayre.github.io/openFPGALoader/guide/install.html).
3. **Connect the Tang Nano** to your computer with a USB-C **data** cable. Flash it on its own, out of the Stargate's socket. The USB cable powers it.

On Linux, if openFPGALoader can't open the device, install its udev rules (see its install guide) or run the commands with `sudo`.

## Flashing with openFPGALoader

Run these from the top of the MSXgoauldSD_tn20k checkout.

**1. The bitstream:**
```sh
openFPGALoader -f -b tangnano20k --external-flash fpga/impl/pnr/Z80_goauld.fs
```

**2. The ROM pack, at 0x200000:**
```sh
openFPGALoader -f -b tangnano20k --external-flash -o 0x200000 fpga/src/rom/goauld_rom_int.bin
```

What the options mean:

| Option | Meaning |
|---|---|
| `-b tangnano20k` | the board, which also selects the Tang's built-in USB programmer |
| `-f` | write to flash, so it survives power-off. Without it, openFPGALoader only loads the FPGA's RAM, which is lost at power-off. |
| `--external-flash` | write to the SPI flash chip on the Tang board |
| `-o 0x200000` | start address. The core looks for the ROM pack exactly here. |

The bitstream ends well below 0x200000, so the two parts don't overlap. Flash them in this order: bitstream first, then the ROM pack.

To check that the computer sees the Tang, run `openFPGALoader -b tangnano20k --detect`.

## Flashing with Gowin Programmer (Windows)

Upstream documents the same two steps with Gowin's own programmer. The [MSXgoauldSD_tn20k README](https://github.com/jabadiagm/MSXgoauldSD_tn20k#flashing) has screenshots.

1. Flash `Z80_goauld.fs` as the FPGA firmware.
2. Flash the ROM pack with **Operation = "exFlash C Bin Erase, Program thru GAO-Bridge"** and **Start Address = 0x200000**.

## After flashing

- **Don't test the Tang on its own.** It expects the clock and reset signals from the Stargate board, so plugging it straight into a monitor proves nothing. Fit it in its socket (U17, pin-1 end toward the front of the board) and run the cold test.
- **No picture on the Stargate?** Don't assume the flashing is bad. On one v2.1.3 build, "No signal" on HDMI turned out to be the Tang being held in reset, with correctly flashed firmware. Work through [Clock and ESP setup](CLOCK_AND_ESP_SETUP.md) first: it covers the crystal and SI5351 routes, and the clock and reset checks at U16.
- **Config menu:** press **G** while the MSX logo is showing. It controls the mapper and MegaRAM slots, SD, Ghost SCC, scanlines, compatible mode and turbo. See the upstream README for each option.
- **Updating later:** pull the new MSXgoauldSD_tn20k version and flash both parts again.
