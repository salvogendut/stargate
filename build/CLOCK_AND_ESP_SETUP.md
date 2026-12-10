# Clock and ESP setup: crystal route or SI5351 + ESP route

The Tang Nano 20K runs the Z80 and the video, but it takes its CPU clock from the Stargate board. The board can make that clock in two ways, and **you must pick one before you solder step 2 of the [assembly guide](README.md)**:

- **Crystal route:** the Y1 oscillator makes a fixed 3.58 MHz clock. Simple and self-contained.
- **SI5351 + ESP route:** an SI5351 clock-generator module makes the clock, and the ESP-12F programs it at power-on. This is what the OLED clock menu and overclocking need.

The assembly guide only describes the crystal route (step 2 says "close JP2 and JP3"), and it doesn't mention the SI5351 at all. Mixing the two routes, or fitting the SI5351 without a working ESP, leaves a board that powers on but never boots.

> [!IMPORTANT]
> **If you fit the SI5351, the ESP-12F must be flashed and running, or nothing will work.**
> The SI5351 has no clock settings of its own. The ESP writes them over I2C every time the board powers on. With a blank ESP, a missing ESP or an ESP that doesn't boot, there is no CPU clock. The Tang never starts, so you get no picture.

## The two routes at a glance

| | Crystal route | SI5351 + ESP route |
|---|---|---|
| Clock source | Y1, 3.579545 MHz oscillator | SI5351 module (FREQ1), set up by the ESP |
| **JP2** "XTAL ON" | **closed** | **open** |
| **JP3** "XTAL>SYS" | **closed** | **open** |
| Y1 oscillator | fitted | may stay fitted (JP2 disconnects it) |
| SI5351 module (FREQ1) | **not fitted** | fitted |
| ESP-12F (U24) | optional (Wi-Fi, OLED) | **required, and flashed** |
| U1, C15, C16, JP1 | only if the ESP is fitted | required, **JP1 closed** |
| CPU speed | fixed 3.58 MHz | 3.58 MHz by default, adjustable in the OLED menu (overclocking is WIP) |
| Boots with no ESP? | yes | **no** |

### Why they can't be mixed

Both clock sources drive the same lines:

- **Crystal:** Y1 → JP2 → `CLK_SYS` → JP3 → `CLK_CPU`.
- **SI5351:** FREQ1 pin 1 → `CLK_SYS`, pin 2 → `CLK_PSG`, pin 3 → `CLK_CPU`.

`CLK_SYS` is the bus clock: cartridge slot pin 42, the PSG clock divider U2 and the WAIT logic U4. `CLK_CPU` goes through U16 (pin 8 → pin 12) to Tang pin 29.

> [!WARNING]
> Never close JP2 or JP3 while an SI5351 is fitted and the ESP is running. The oscillator and the SI5351 would then drive the same clock line at the same time.

## Crystal route

1. Fit Y1, matching its pin-1 corner to the silkscreen.
2. Close **JP2** and **JP3** with a blob of solder across each pad pair. They are right below the oscillator.
3. **Do not fit the SI5351 module.**
4. Carry on with the assembly guide. Cold test 2 (boot to BASIC) should pass straight away.

The ESP-12F is optional here. Without it the machine boots and has sound: R29 holds the ESP's PSG-mute line low, which keeps the sound chip enabled. If you do fit the ESP for Wi-Fi and the OLED, flash it as described below.

## SI5351 + ESP route

> [!CAUTION]
> U1 must be an **AMS1117-3.3**. Read the marking before you solder it. The AMS1117-1.5 looks identical. On one v2.1.3 build it put out 1.5V, so the ESP and OLED stayed dead and the SI5351 never got a clock setting. After power-up, the **+3V3 WiFi** test point must read 3.3V.

> [!TIP]
> The OLED sits on top of the SI5351. Test the board before soldering the OLED over it, or use a socket header for the OLED as the assembly guide suggests. Once the OLED is soldered on top, the SI5351 is very hard to remove.

1. **Power for the ESP:** fit U1 (AMS1117-3.3, see above), C15, C16 and JP1, and **close JP1** with a jumper. JP1 must stay closed in normal use.
2. **Leave JP2 and JP3 open.** Y1 can stay on the board.
3. **Fit the SI5351 module** on FREQ1. It runs from +5V and shares the I2C bus (`ESP_SCL`/`ESP_SDA`) with the OLED.
4. **Fit the ESP stage** from step 5 of the assembly guide: U24, R27–R39, D4, C17, SW3–SW9, J11 and the OLED. Use a **modern** LED for D4. A blue one needs R37 = 220R; other colours need 470R. Old or used LEDs can stop the ESP from booting.
5. **Flash the ESP** (next section).
6. Power on. The OLED should show **STARGATE**, and the ESP sets the SI5351 to 3.58 MHz by itself. **For a first boot you don't need to touch the OLED menu.**

> [!NOTE]
> On this route, cold test 2 (boot to BASIC right after step 2) can't pass until the ESP is fitted and flashed in step 5, because until then there is no clock. To keep the guide's test order:
> 1. Build steps 2–4 on the crystal route: JP2/JP3 closed, no SI5351.
> 2. At step 5, open JP2 and JP3 again with solder wick.
> 3. Fit the SI5351 and the ESP.

## Flashing the ESP-12F

The firmware is [`firmware-esp/Stargate_v2.0.bin`](../firmware-esp/Stargate_v2.0.bin). It is a **complete flash image**: write it at address **0x0** and keep its own flash settings (DOUT, 40 MHz). Don't force QIO mode.

### Option A: before soldering the module (easiest)

Put the bare ESP-12F in an ESP-12 programming jig or adapter board, flash it, then solder it onto the Stargate.

### Option B: on the board, through J11

J11 is the 4-pin UART header next to the ESP. Its silkscreen reads `GND +3V3 TX RX`.

1. **Turn the board off** and **remove the JP1 jumper**, so the adapter powers only the ESP side.
2. Take the **Tang Nano out of its socket**. J11's TX and RX lines also run to the Tang (pins 5 and 27), and the Tang can disturb the transfer.
3. Wire a **3.3V** USB-serial adapter to J11:

   | Adapter | J11 |
   |---|---|
   | GND | GND (pin 1) |
   | 3V3 | +3V3 (pin 2) |
   | RX | TX (pin 3) |
   | TX | RX (pin 4) |

   The ESP draws a few hundred mA at peaks. Adapters with a weak 3.3V output (for example many FT232 boards) cause random failures.
4. Enter flash mode: **hold PROGRAM ESP (SW9)**, **press and release RESET ESP (SW5)**, then **release PROGRAM ESP**.
5. Flash it.
   - With [esptool](https://github.com/espressif/esptool) (`pip install esptool`), on any OS:
     ```sh
     esptool.py --port /dev/ttyUSB0 write_flash 0x0 firmware-esp/Stargate_v2.0.bin
     ```
     On Windows use `COM3` (or whichever port it is). Recent esptool versions also accept `esptool --port ... write-flash ...`. By default esptool keeps the image's own flash mode and size.
   - With Espressif's **Flash Download Tool** on Windows: choose ESP8266, add the `.bin` at `0x0`, set SPI SPEED to 40 MHz and SPI MODE to DOUT. If the "DoNotChgBin" box is there, tick it.
6. Unplug the adapter, **close JP1**, put the Tang back and power on. The OLED should show **STARGATE**.

### If the OLED stays black

Check these in order:

1. **+3V3 WiFi test point = 3.3V.**
   - Exactly 1.5V: U1 is the wrong variant (AMS1117-1.5).
   - Low and U1 is hot: something on the rail is overloading it. Usual suspects: an OLED with its power pins reversed, a reversed C17, or a solder bridge on the ESP pads.
2. **JP1 is closed.**
3. **OLED pin order:** the board expects `GND, +3V3, SCL, SDA`. Many OLED modules are `VCC, GND, SCL, SDA`.
4. **The ESP's boot log.** Connect only adapter GND → J11 GND and adapter RX → J11 TX, open the port at **74880 baud** (for example `python3 -m serial.tools.miniterm /dev/ttyUSB0 74880`), and power on.
   - `boot mode:(3,x)`: normal boot from flash.
   - `boot mode:(1,x)`: GPIO0 is held low; check the PROGRAM ESP button.
   - Any other first number: GPIO2 or GPIO15 is wrong; check D4/R37.
   - Nothing at all: no power, or a bad solder joint on the module.

## The OLED menu

The menu uses the **UP**, **DOWN** and **SELECT** buttons (SW6, SW7, SW8) next to the OLED. It isn't documented upstream; this list comes from the text inside the firmware.

- **1 - CLOCK GEN:** CPU, SYS and PSG frequencies; Default, Profile 1 and Profile 2; OK, Cancel and Reset.
- **2 - RGB COLORS**
- **3 - BLUETOOTH**
- **4 - WIFI**
- **5 - PREFERENCES:** Boot Last Prof, Boot Last RGB, Disable RGB Btn, Use all LEDS, **Disable PSG** (must be OFF for PSG sound), RGB Count.

## No picture? Check clock and reset at U16

If the board powers on but the HDMI monitor shows "No signal", check first that the Tang is getting a clock and isn't held in reset. On one v2.1.3 build the cause was a stuck reset. Both signals pass through **U16** (74LVC245, next to the Tang, notch toward the rear of the board). Measure with the board on:

| U16 pin | Signal | Expected |
|---|---|---|
| 8 | CPU clock in | 3.58 MHz square wave |
| 12 | clock to Tang pin 29 | 3.58 MHz, 0 to 3.3V |
| 13 | reset to Tang pin 28 | low for about 0.1 s after power-on, then **3.3V** and stays there |
| 20 | supply (from the Tang) | 3.3V |

With no scope, a DC meter on a clock pin reads about half the signal's swing. That's roughly 1.6V for a 3.3V clock, or about 2.5V for the 5V crystal oscillator on pin 8. A steady 0V or full supply means there's no clock.

**Reset stuck low (pin 13 at 0V):** the reset line comes from U3 (TL7705A) pin 5. R4 (10K) pulls it up, and it also goes to U16 pin 7, YM2149 pin 23, U9 pin 5 and pin 15 of both cartridge slots. With the board running, **R4's left end must read 5V**.

> [!WARNING]
> **A fake or broken YM2149 can hold the reset line low**, and then the board never boots. To test, power off, remove U19 and power on. If the board now boots (no sound), replace the chip. Both YM2149s bought for one v2.1.3 build were bad.
>
> An **AY-3-8910A** is a drop-in replacement on this board, because pin 26 (YM2149 `SEL`, AY `TEST 2`) is left unconnected. It was confirmed on a v2.1.3 build: it boots and plays sound. The AY-3-8912 is a 28-pin chip and doesn't fit.

## Other things that caught out a v2.1.3 build

- **Chip notches point four different ways.** With the keyboard edge toward you:

  | Notch faces | Chips |
  |---|---|
  | right | U7–U12, U15, U20–U22 |
  | left | U2, U5 (8255), U19 (PSG), U23, U26, U27 |
  | rear | U3, U4, U13, U14, U16, U18 |
  | front | U6, U25 |

  The Tang Nano (U17) has its pin-1 end toward the front. A backwards U22 blew the 1.5A fuse F1 on first power-up.
- **C52, C8 and C11** use a footprint with a square pad, but that pad is **not** the positive side: it's GND on C52 and −12V on C8 and C11. Fit ceramic 100nF, as in the BOM. If you use tantalums, put + on the **round** pad.
- **Tang Nano firmware:** flash both the bitstream and the ROM pack (at 0x200000), as described in [Flashing the Tang Nano 20K](TANG_NANO_FLASHING.md). The Gradiente Expert firmware doesn't work on the Stargate.
