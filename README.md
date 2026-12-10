# Stargate MSX Compatible Computer

> [!NOTE]
>**Latest updates:**<br>
>- Version 2.1.3 released<br>
>  -- new onboard amp module+speaker connectors;<br>
>  -- Tang Nano PWM audio connected to the mixer.<br>
>- Kicad files available (Kicad v9.0.2) <br>

Stargate is an MSX compatible computer built using parts that are still available today.

Many original MSX parts are becoming harder to find, more expensive, or counterfeit. Stargate uses a hybrid approach where common parts remain original while rare or unreliable components are replaced with modern alternatives such as the Tang Nano 20K.

The board is a dual layer PCB using 74-series logic, an 8255 PPI, and a real PSG chip. Video is handled by a Tang Nano 20K running a V9958 compatible core. The Z80 is also implemented inside the FPGA.

If you have a soldering iron and some patience, you can probably put it together.

The machine is built around the **[Goauld SD project](https://github.com/jabadiagm/MSXgoauldSD_tn20k)** by Javier Abadia.

![Stargate](photos/imgs/stargate.jpg)
## Selling Stargate

Stargate wasn't built to be a commercial product, but as an open source project, nothing stops you from using it that way. All I ask is that you don't modify the original files in any way.

Do not modify the original files in any way or form.

## Goauld SD project

https://github.com/jabadiagm/MSXgoauldSD_tn20k

## Goauld Core specs

- Z80
- V9958 compatible video with HDMI output
- MSX2+ BIOS
- SD card support with Nextor 2.1
- 4 MB mapper
- 2 MB MegaRAM SCC
- RTC
- PSG
- OPLL
- Kanji Level 1 and 2
- Wi-Fi support using ESP

## Stargate features

- Mechanical keyboard
- OLED display
- Overclocking up to 14 MHz (WIP)
- RGB LED effects
- On-board audio
- Audio output
- Reset button
- USB-C and barrel jack for power
- Two joystick ports
- Two cartridge slots
- USB network printing
- IoT Tasmota integration
- IoT TP-Link HS1xx outlet control

## WIP Daughter Board (Internal/External)

> [!NOTE]
> Additional features are provided through an optional daughter board.<bR>
> WIP (no release date yet).

**Ready:**

- USB printer support
- Ethernet connection
- Bluetooth joystick firmware
- RGB Gaming mode (LEDs react to RGB modded games)

**WIP:**

- Slot 2 expansion with custom cartridge
- USB flash drive support
- USB floppy support
- Fast Wi-Fi
- Bluetooth joystick software (extra buttons mapped to keyboard keys)

> [!NOTE]
> Stargate can be assembled without the extra features as a standard MSX compatible computer.

## Building your Stargate

- [Assembly guide](build/README.md)
- [Flashing the Tang Nano 20K](build/TANG_NANO_FLASHING.md)
- [Flashing the ESP-12F](build/ESP_FLASHING.md)
- [Clock and ESP setup: crystal route or SI5351 + ESP route](build/CLOCK_AND_ESP_SETUP.md)
- Troubleshooting: [no picture](build/CLOCK_AND_ESP_SETUP.md#no-picture-check-clock-and-reset-at-u16), [joysticks not working](build/CLOCK_AND_ESP_SETUP.md#joysticks-not-working-test-the-psg-readback)
- [Bill of materials](BOM/Readme.md)

> [!IMPORTANT]
> Decide how your board gets its CPU clock before you start: the **crystal** (JP2 and JP3 closed, no SI5351) or the **SI5351 + ESP** (JP2 and JP3 open). If you fit the SI5351, **the ESP-12F must be flashed with [`firmware-esp/Stargate_v2.0.bin`](firmware-esp/Stargate_v2.0.bin), or nothing will work**: the ESP is the only thing that sets up the SI5351. See the [clock and ESP setup guide](build/CLOCK_AND_ESP_SETUP.md) and [Flashing the ESP-12F](build/ESP_FLASHING.md).

## GitHub

https://github.com/leomanes/stargate

> [!IMPORTANT]
> Project files will be made available when time permits.

## Open Source projects

- Javier Abadia, MSXgoauldSD_tn20k project — https://github.com/jabadiagm
- NataliaPC, MSXgoauld Settings Menu — https://github.com/nataliapc
- Skoti, JFF Computer — https://github.com/konkotgit
- Sergey Kiselev, Omega Keyboard — https://github.com/skiselev
- Oduvaldo (ducasp), UNAPI Driver — https://github.com/ducasp

## Other references

HARA, konamiman, antoniosi
