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

The ESP-12F is optional here. Without it the machine boots and has sound: R29 holds the ESP's PSG-mute line low, which keeps the sound chip enabled. If you do fit the ESP for Wi-Fi and the OLED, flash it first (see [Flashing the ESP-12F](ESP_FLASHING.md)).

## SI5351 + ESP route

> [!CAUTION]
> U1 must be an **AMS1117-3.3**. Read the marking before you solder it. The AMS1117-1.5 looks identical. On one v2.1.3 build it put out 1.5V, so the ESP and OLED stayed dead and the SI5351 never got a clock setting. After power-up, the **+3V3 WiFi** test point must read 3.3V.

> [!TIP]
> The OLED sits on top of the SI5351. Test the board before soldering the OLED over it, or use a socket header for the OLED as the assembly guide suggests. Once the OLED is soldered on top, the SI5351 is very hard to remove.

1. **Power for the ESP:** fit U1 (AMS1117-3.3, see above), C15, C16 and JP1, and **close JP1** with a jumper. JP1 must stay closed in normal use.
2. **Leave JP2 and JP3 open.** Y1 can stay on the board.
3. **Fit the SI5351 module** on FREQ1. It runs from +5V and shares the I2C bus (`ESP_SCL`/`ESP_SDA`) with the OLED.
4. **Fit the ESP stage** from step 5 of the assembly guide: U24, R27–R39, D4, C17, SW3–SW9, J11 and the OLED. Use a **modern** LED for D4. A blue one needs R37 = 220R; other colours need 470R. Old or used LEDs can stop the ESP from booting.
5. **Flash the ESP**, as described in [Flashing the ESP-12F](ESP_FLASHING.md).
6. Power on. The OLED should show **STARGATE**, and the ESP sets the SI5351 to 3.58 MHz by itself. **For a first boot you don't need to touch the OLED menu.**
7. **For sound on the speaker and the RCA jack,** open the OLED menu and set **5 - PREFERENCES → Disable PSG** to **NO**. See [The OLED menu](#the-oled-menu).

> [!NOTE]
> On this route, cold test 2 (boot to BASIC right after step 2) can't pass until the ESP is fitted and flashed in step 5, because until then there is no clock. To keep the guide's test order:
> 1. Build steps 2–4 on the crystal route: JP2/JP3 closed, no SI5351.
> 2. At step 5, open JP2 and JP3 again with solder wick.
> 3. Fit the SI5351 and the ESP.

## Flashing the ESP-12F

See **[Flashing the ESP-12F](ESP_FLASHING.md)**. It covers flashing in a jig before soldering or on the board through J11, the esptool and Windows commands, and what to check if the OLED stays black afterwards.

In short: write [`firmware-esp/Stargate_v2.0.bin`](../firmware-esp/Stargate_v2.0.bin) at address **0x0**, in DOUT mode at 40 MHz with a 1MB layout. Then power on with JP1 closed. The OLED should show **STARGATE**.

## The OLED menu

The menu uses the **UP**, **DOWN** and **SELECT** buttons (SW6, SW7, SW8) next to the OLED. It isn't documented upstream; this list comes from the text inside the firmware.

- **1 - CLOCK GEN:** CPU, SYS and PSG frequencies; Default, Profile 1 and Profile 2; OK, Cancel and Reset.
- **2 - RGB COLORS**
- **3 - BLUETOOTH**
- **4 - WIFI**
- **5 - PREFERENCES:** Boot Last Prof, Boot Last RGB, Disable RGB Btn, Use all LEDS, **Disable PSG** (must be **NO** for PSG sound, see below), RGB Count.

> [!IMPORTANT]
> **Set Disable PSG to NO.** On one v2.1.3 build it was **YES** on a freshly flashed ESP, and the speaker and RCA jack stayed silent until it was changed. The assembly guide's cold test 6 calls this setting "OFF". The ESP mutes the PSG with its `PSG_Mute` line (GPIO15, through Q1).
>
> HDMI has PSG sound whatever this setting is, because the FPGA plays its own copy of the PSG over HDMI. So sound on HDMI proves neither that this setting is right nor that the PSG chip works: listen on the speaker or the RCA jack. A board without an ESP isn't affected, because R29 holds the mute line low and that leaves the PSG on.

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
> An **AY-3-8910A** is a drop-in replacement on this board, because pin 26 (YM2149 `SEL`, AY `TEST 2`) is left unconnected. It was confirmed on a v2.1.3 build: it boots, plays sound and reads both joystick ports. The AY-3-8912 is a 28-pin chip and doesn't fit. Whichever chip you use, run the [PSG readback test](#joysticks-not-working-test-the-psg-readback): sound alone doesn't prove the chip is good.

## Joysticks not working? Test the PSG readback

The joystick ports are read through the PSG (U19). U21 (directions) and U22 (fire buttons), both 74HC157, pick port 1 or port 2 and pass its pins to the PSG's I/O port A. Playing sound only *writes* to the PSG, but reading a joystick needs the PSG to answer a *read*. **A PSG can play sound perfectly and still leave both joystick ports dead.** On one v2.1.3 build the first AY-3-8910A did exactly that, and a second AY-3-8910A fixed it. U20, U21 and U22 had been replaced first, with no change.

**1. Check that the PSG answers reads.** Type these lines in BASIC. Neither needs the `=` key, which helps if the keyboard isn't finished yet.

```
SOUND 1,5:OUT &HA0,1:PRINT INP(&HA2)
PRINT INP(&H10)
```

The first line writes 5 to PSG register 1 and reads it back, so it must print `5`. The second reads an unused port, which nothing answers. On a healthy board it prints `255`, because RN2 pulls all eight data lines up. If the first line prints the same value as the second, the PSG isn't answering reads: replace it.

On the failing build, both lines printed `127`. The faulty chip wasn't answering reads, and it was also holding D7 low all the time. With a good AY-3-8910A fitted, the second line printed `255`. So if the second line prints anything other than `255`, something is holding a data line low. Power off, remove U19 and try again: `255` now means the chip is at fault, and anything else means you should check RN2 and the data bus.

The BIOS also reads the PSG about 60 times a second, so a wrong value can occasionally slip in. Repeat the first line a few times before you condemn a chip.

**2. Test each pin without a joystick.** Run:

```
10 PRINT STICK(1);STICK(2);STRIG(1);STRIG(3);STRIG(2);STRIG(4)
20 GOTO 10
```

With nothing plugged in, it prints `0 0 0 0 0 0`. Touch a wire from pin 9 (GND) to each input pin in turn:

| Pin 9 to | Port 1 (J7) | Port 2 (J8) |
|---|---|---|
| 1 (up) | `STICK(1)` = 1 | `STICK(2)` = 1 |
| 2 (down) | `STICK(1)` = 5 | `STICK(2)` = 5 |
| 3 (left) | `STICK(1)` = 7 | `STICK(2)` = 7 |
| 4 (right) | `STICK(1)` = 3 | `STICK(2)` = 3 |
| 6 (fire A) | `STRIG(1)` = -1 | `STRIG(2)` = -1 |
| 7 (fire B) | `STRIG(3)` = -1 | `STRIG(4)` = -1 |

> [!CAUTION]
> Don't touch pin 5. It's the joystick +5V supply, through F2, and shorting it to pin 9 can blow F2.

If every pin registers, the board is fine, and any remaining problem is in the joystick.

**Pinout and signal path.** J7 and J8 are male DE9 connectors. Looking at the pins with the wide row on top, the top row is pins 1–5 and the bottom row is pins 6–9, numbered left to right. Each input idles at about 5V (10K pull-ups in RN3 and RN4) and drops to 0V when pressed.

| Pin | Signal | Port 1 (J7) to | Port 2 (J8) to | Output to the PSG |
|---|---|---|---|---|
| 1 | Up | U21 pin 2 | U21 pin 3 | U21 pin 4 → U19 pin 21 |
| 2 | Down | U21 pin 5 | U21 pin 6 | U21 pin 7 → U19 pin 20 |
| 3 | Left | U21 pin 11 | U21 pin 10 | U21 pin 9 → U19 pin 19 |
| 4 | Right | U21 pin 14 | U21 pin 13 | U21 pin 12 → U19 pin 18 |
| 5 | +5V, through F2 | | | |
| 6 | Fire A | U22 pin 2 | U22 pin 3 | U22 pin 4 → U19 pin 17 |
| 7 | Fire B | U22 pin 5 | U22 pin 6 | U22 pin 7 → U19 pin 16 |
| 8 | Output (common) | U19 pin 9 | U19 pin 8 | |
| 9 | GND | | | |

Pin 1 of U21 and U22 selects the port. It comes from U19 pin 7: low for port 1, high for port 2. U20 (74LS07) also connects to pins 6 and 7, so that the computer can drive them as outputs.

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
