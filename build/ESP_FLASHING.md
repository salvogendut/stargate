# Flashing the ESP-12F

The ESP-12F module (U24) runs the OLED and its menu, the RGB LEDs and Wi-Fi. On the SI5351 route it also makes the CPU clock. New modules come blank or with Espressif's AT firmware, so you have to flash the Stargate firmware yourself.

> [!IMPORTANT]
> If your board uses the **SI5351 clock generator**, an unflashed ESP means **no CPU clock, and the Stargate will not boot**. The ESP is the only thing that sets up the SI5351. See [Clock and ESP setup](CLOCK_AND_ESP_SETUP.md).

## The firmware

- **File:** [`firmware-esp/Stargate_v2.0.bin`](../firmware-esp/Stargate_v2.0.bin), 503,424 bytes.
- **It's a complete flash image.** Write it at address **0x0**. There are no other files to flash.
- **Flash settings:** the image's header asks for **DOUT mode, 40 MHz, 1MB layout**, so use those. The ESP-12F has 4MB of flash, and a 1MB layout runs on it without problems. Don't switch to QIO.
- It's built on Oduvaldo Pavan Junior's (ducasp) ESP8266 TCP-IP UNAPI firmware, with the Stargate's OLED, clock and LED features added.

## What you need

- **A USB-serial adapter with 3.3V logic** (CH340, CP2102, FT232…). A 5V adapter can damage the ESP. If the adapter also powers the ESP (option B below), its 3.3V pin must supply a few hundred mA. Many FT232 boards can't, and then flashing fails at random.
- **esptool:** `python3 -m pip install --user esptool`, or `pipx install esptool`. On Windows you can use Espressif's **Flash Download Tool** instead (see below).
- **On Linux, permission to use the serial port:** add yourself to the `dialout` group (`sudo usermod -aG dialout $USER`, then log out and back in), or run esptool with `sudo`.

The serial port is usually `/dev/ttyUSB0` on Linux (sometimes `/dev/ttyACM0`), `/dev/cu.usbserial-…` on macOS, or `COM3` and similar on Windows. The examples below use `/dev/ttyUSB0`.

## Step 1: connect the ESP

### Option A: in a programming jig, before soldering (easiest)

Put the bare ESP-12F in an ESP-12 pogo-pin programming jig or adapter board, flash it, then solder it onto the Stargate. Many jigs have their own USB-serial chip and switch the ESP into flash mode automatically. If yours has PROG and RST buttons instead, use the button sequence from option B, step 4.

### Option B: on the board, through J11

J11 is the 4-pin UART header next to the ESP. Its silkscreen reads `GND +3V3 TX RX`.

1. **Turn the Stargate off** and **remove the JP1 jumper**, so the adapter powers only the ESP side of the board.
2. **Take the Tang Nano out of its socket.** J11's TX and RX lines also run to the Tang (pins 5 and 27), and the Tang can disturb the transfer.
3. **Wire the adapter to J11:**

   | Adapter | J11 |
   |---|---|
   | GND | GND (pin 1) |
   | 3V3 | +3V3 (pin 2) |
   | RX | TX (pin 3) |
   | TX | RX (pin 4) |

4. **Put the ESP into flash mode:** hold **PROGRAM ESP** (SW9), press and release **RESET ESP** (SW5), then release **PROGRAM ESP**.

Without an adapter that resets the ESP automatically, repeat step 4 before **each** esptool command.

## Step 2: check the connection

```sh
python3 -m esptool --chip esp8266 --port /dev/ttyUSB0 flash-id
```

It should report an **ESP8266EX** and a 4MB flash chip. If it says "Failed to connect", see [Troubleshooting](#troubleshooting).

## Step 3 (optional): erase the module

This is worth doing if the module has run other firmware before. It clears old Wi-Fi settings and saved data, so the Stargate firmware starts from its defaults.

```sh
python3 -m esptool --chip esp8266 --port /dev/ttyUSB0 erase-flash
```

## Step 4: write the firmware

Run this from the top of the Stargate repository:

```sh
python3 -m esptool --chip esp8266 --port /dev/ttyUSB0 --baud 115200 \
  write-flash --flash-mode dout --flash-freq 40m --flash-size 1MB \
  0x0 firmware-esp/Stargate_v2.0.bin
```

esptool writes, then verifies, and finishes with "Hash of data verified".

> [!NOTE]
> These commands use esptool v5 spelling. Versions before v5 use underscores instead: `flash_id`, `erase_flash`, `write_flash`, `--flash_mode`, `--flash_freq`, `--flash_size`. v5 still accepts the old spelling, with a warning.

### Windows: Flash Download Tool instead of esptool

1. Start Espressif's Flash Download Tool and choose **ESP8266**.
2. Add `Stargate_v2.0.bin` at address `0x0` and tick it.
3. Set **SPI SPEED** to 40 MHz and **SPI MODE** to DOUT. If the **DoNotChgBin** box is there, tick it.
4. Select the COM port, put the ESP into flash mode, and press **START**.

## Step 5: finish and check

1. If you used option B: unplug the adapter, **close JP1** again and put the Tang back.
2. Power on the Stargate. **The OLED should show STARGATE.**
3. On the SI5351 route, the ESP now sets the CPU clock to 3.58 MHz by itself. You don't need the OLED menu for the clock. To confirm, U16 pin 8 should carry a 3.58 MHz square wave (see [Clock and ESP setup](CLOCK_AND_ESP_SETUP.md#no-picture-check-clock-and-reset-at-u16)).
4. **Turn the PSG on.** Open the OLED menu and set **5 - PREFERENCES → Disable PSG** to **NO**. On one build it was YES after flashing, which leaves the speaker and RCA jack silent while HDMI still has sound. See [The OLED menu](CLOCK_AND_ESP_SETUP.md#the-oled-menu).

## Troubleshooting

### esptool: "Failed to connect to ESP8266"

- **The ESP isn't in flash mode.** Repeat the PROGRAM/RESET button sequence, then run the command straight away.
- **TX and RX are swapped.** The adapter's TX goes to the ESP's RX, and RX to TX.
- **Wrong port**, or no permission to use it (see [What you need](#what-you-need)).
- **Not enough power:** the adapter's 3.3V output is too weak. Try another adapter.
- **Option B:** the Tang is still in its socket.

### The OLED stays black after flashing

Check these in order:

1. **The +3V3 WiFi test point must read 3.3V.**
   - Exactly 1.5V: U1 is the wrong part (AMS1117-1.5). It must be an AMS1117-3.3.
   - Low, and U1 is hot: something on the 3.3V rail is overloading it. Usual suspects: an OLED with its power pins reversed, C17 fitted backwards, or a solder bridge on the ESP pads.
2. **JP1 is closed.**
3. **OLED pin order:** the board expects `GND, +3V3, SCL, SDA`. Many OLED modules are `VCC, GND, SCL, SDA`.
4. **Read the ESP's boot message.** Connect only adapter GND → J11 GND and adapter RX → J11 TX. Open the port at **74880 baud** (for example `python3 -m serial.tools.miniterm /dev/ttyUSB0 74880`) and power on the Stargate. The first line includes `boot mode:(x,y)`:
   - `boot mode:(3,y)`: a normal boot from flash. If the OLED is still black, the problem is the firmware or the OLED.
   - `boot mode:(1,y)`: GPIO0 is held low. Check the PROGRAM ESP button.
   - Any other first number: GPIO2 or GPIO15 is at the wrong level. For GPIO2, check D4 and R37: use a modern LED, with 220R for blue and 470R for other colours. For GPIO15, check that R29 (10K to GND) is fitted.
   - Nothing at all: the ESP has no power, or the module has a bad solder joint.
