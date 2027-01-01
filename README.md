# Open Smart Speaker

<p align="center">
  <img src="RGB_Clock/KALLSUP-RGB.gif" width="420" alt="The speaker with the optional clock ring around the grille">
</p>

An open-hardware smart speaker in the housing of an IKEA KALLSUP Bluetooth speaker, a cube with 70 mm sides. It is meant
for many uses: music, a clock, timers, a doorbell, a signal light or a device of your own.

The speaker keeps its housing, loudspeaker, Li-ion cell, keys and front panel. Its electronics give way to a new main
board with an ESP32-S31 or ESP32-S3 module, two microphones, a microSD card and an amplifier with
[1.5 times the power](#sound-power) of the original one. An optional ring of 72 RGB LEDs around the speaker grille shows
the time, a timer or a signal.

All design files are here, and the firmware will be open source too. You can change the boards and the firmware, and use
another loudspeaker or housing.

Project page with videos, ideas for use and a request form: https://firmwarius.eu/

## What it can be

| Use | What the boards have for it |
| --- | --- |
| Music speaker, internet radio | Wi-Fi, Bluetooth Classic (A2DP, with the ESP32-S31), microSD card, class-D amplifier |
| Clock, alarm, kitchen timers | Clock ring, loudspeaker, keys, Li-ion cell for a power cut |
| Doorbell | Input for a wired bell push, loudspeaker, clock ring, Wi-Fi for messages to a phone |
| Announcements and voice commands | Two microphones, loudspeaker |
| Signal for a machine, an order or the noise in a room | Clock ring, loudspeaker, microphones, Wi-Fi |
| Part of a smart home | Wi-Fi. Planned: Home Assistant finds the speaker over MQTT |
| A device of your own | [Open design files](#what-you-can-change), optional USB host port, touch buttons and motion sensor |

There is no firmware yet. It will be open source and developed continuously: the speaker, the doorbell and the other uses
side by side.

| In the kitchen, with music | Next to the computer (no sound) |
| --- | --- |
| https://github.com/user-attachments/assets/d655c729-b633-4afe-81fc-71a776610f44 | https://github.com/user-attachments/assets/21901f0f-1a34-4126-9025-845eafcbb8d8 |

As a doorbell: somebody rings, the speaker chimes and the clock ring flashes.

https://github.com/user-attachments/assets/2bb23956-d032-4fd1-90c4-f8b9cce0386e

The players start muted, so turn the sound on. The films are renders of the CAD model: the lights and the sound show the
idea.

## What you can change

- **Boards.** KiCad 10 projects, schematics in PDF, Gerber files, BOM, placement files and STEP models.
- **Firmware.** It will be open source. Your own version is loaded through the USB-C port J101, without a programmer.
- **Module.** One footprint takes the ESP32-S31-WROOM-1 or, with two 0 ohm jumpers fitted, the ESP32-S3-WROOM-1.
- **Options.** Clock ring, wired bell push, second USB-C port for an external device, touch buttons, motion sensor. The
  main board works without them.
- **Loudspeaker and housing.** The amplifier drives loudspeakers of 4 to 8 Ω. The [housing model](Enclosure/README.md)
  is in FreeCAD and STEP.

The licence, [CERN-OHL-S-2.0](LICENSE), allows you to use, change, make and sell the boards. If you pass on a changed
version, share its design files under the same licence.

## Sound power

| | Original board | This board |
| --- | --- | --- |
| Amplifier | ANT8817S | AW88298QNR |
| Largest power at 1 % distortion | 3.5 W into 4 Ω | 5.2 W into 8 Ω, 5.35 W into 6 Ω, about 5.3 W into 4 Ω by calculation |

That is about 1.5 times the power, or +1.8 dB. All figures except the calculated one come from data sheets. Nothing has
been measured yet.

- **With the KALLSUP loudspeaker,** 4 Ω and rated at 3 W, the firmware has to keep the average power within 3 W. The rest
  is headroom for short peaks, so the speaker will not be much louder than the original.
- **With a stronger loudspeaker** of 4 to 8 Ω in another housing all of the power can be used.
- The full power needs a USB supply. On the 750 mAh cell the firmware has to set a lower limit.

The settings are in the [main board README](ESP32S3_Board/README.md).

## Features

- **Sound.** Music and melodies from a microSD card (4-bit SDMMC), over Wi-Fi or Bluetooth, through the speaker's own
  4 Ω, 3 W loudspeaker. AW88298 class-D amplifier with a built-in boost converter, so it is loud on battery too.
- **Phone.** Control over Wi-Fi. With the ESP32-S31 module the phone can also play music over Bluetooth Classic (A2DP),
  as on an ordinary speaker. Both modules have Bluetooth LE.
- **Microphones.** Two PDM MEMS microphones, 42 mm apart, on a strip behind the top wall of the housing.
  They meet Espressif's ESP-SR requirements for microphones and microphone pairs.
- **Power.** USB-C input with USB PD 12 V (designed for the IKEA SJÖSS 20 W charger) or plain 5 V from any
  USB port. With its original 14500 Li-ion cell the speaker also works without USB power; the charger and the
  protection of the cell are on the board.
- **Controls.** The original keys of the speaker press two buttons on the board; an RGB status LED sits
  under the light guide of the housing.
- **Bell push (optional).** Dry-contact input for a wired push (terminal J301, not fitted by default). A draft of a
  wireless [BLE bell push](BLE_Button/README.md) is in the repository, but it is not developed further.
- **Clock ring (optional).** 60 + 12 SK6805-EC14 LEDs around the grille, powered and driven by the main
  board through a three-wire cable.
- **USB host (optional).** A second USB-C port, J102, supplies 5 V up to 1.5 A to an external USB device.
- **Helper MCU.** A CH32V003 drives the status LED and the clock ring data, measures the input and cell
  voltages and reads the charger status, and talks to the ESP module over I2C.
- **Touch buttons (optional).** With the ESP32-S31, wires from four pads lead to pieces of copper foil behind the
  plastic of the housing.
- **Motion sensor (optional).** An LSM6DS3TR-C accelerometer and gyroscope for gestures: turn the cube on its
  side, pick it up, rotate it or knock on it. It can wake the board from sleep through the helper MCU.

## Boards

| | Board | What it is |
| --- | --- | --- |
| <img src="ESP32S3_Board/ESP32S3_Board_F.png" width="150" alt="Main board, side F"> <img src="ESP32S3_Board/ESP32S3_Board_B.png" width="150" alt="Main board, side B"> | [**Main board**](ESP32S3_Board/README.md), rev 0.9 | 6-layer board in the slots of the speaker housing. ESP32-S31-WROOM-1 or, with two 0 ohm jumpers fitted, ESP32-S3-WROOM-1. Side F is meant for factory assembly; 20 parts on side B are soldered by hand. The microphone strip hangs on the front edge and is broken off after bring-up. KiCad 10 project, schematic PDF, STEP, Gerber, BOM and placement files. |
| <img src="RGB_Clock/RGB_Clock_F.png" width="150" alt="Clock ring, front"> | [**Clock ring**](RGB_Clock/README.md), rev 0.2 | Optional two-layer ring around the speaker grille with 72 RGB LEDs, JST PH cable to J303 of the main board. 1:1 fitting template, production files and an [interactive simulator](RGB_Clock/KALLSUP-RGB.html) (download it and open it in a browser; it works offline). |
| <img src="Mic_Strip/Mic_Strip_F.png" width="310" alt="Microphone strip"> | [**Microphone strip**](Mic_Strip/README.md), rev 0.1 | Fallback: the same microphone strip as a separate 0.8 mm board, 47.4 x 6.5 mm. Needed only if the 1.6 mm strip broken off the main board is too thick for the housing. |
| <img src="BLE_Button/BLE_Button_F.png" width="150" alt="BLE bell push board"> <img src="BLE_Button/BLE_Button_housing.png" width="150" alt="BLE bell push in its enclosure"> | [**BLE bell push**](BLE_Button/README.md), rev 0.1 | Wireless bell push: PB-03F Bluetooth LE module and a CR2450 cell in a Hammond 1551F enclosure, with a lid drilling template. Draft, not developed further. |

## Housing

The [Enclosure](Enclosure/README.md) folder holds a FreeCAD and STEP model of the KALLSUP housing,
measured from a real speaker, with the main board, the microphone strip and the cables of the strip and
the clock ring in place. The openings that the lid and the top wall need are in the model.

<p align="center">
  <img src="Media/inside.png" width="860" alt="Translucent view from the back with the names of the boards and connectors: USB for charging, USB for external devices, place for an external button connector, microphones, radio module, clock ring, loudspeaker, battery">
</p>

## Assembly

The speaker is opened from below: two screws hold the back cover. Its keys, loudspeaker and cell stay where they
are, only the old board comes out. You need a small screwdriver, a drill with 1.5 mm and 2 mm bits, a burr or a knife
for the windows and ribs, a soldering iron, a crimping tool for the plug of the clock ring and double-sided tape.

The whole assembly in a minute and a half:

https://github.com/user-attachments/assets/c7ce2c93-0cdd-4ba2-ad66-b1231f688bcf

<p align="center">
  <img src="Media/assembly-steps.jpg" width="860" alt="Assembly in 16 steps, from the original speaker to the finished one">
</p>

The film and the pictures are renders of the CAD model. Nobody has built a unit this way yet. The dimensions of the
holes, windows and cables are in the [Enclosure](Enclosure/README.md) folder.

The design files are made with KiCad 10 and FreeCAD 1.1.

## Status

The main board, the clock ring and the microphone strip are designed. Nothing has been tested on hardware yet, and
there is no firmware yet.

- [ ] Main board: bring-up, firmware for the ESP module and for the CH32V003 helper MCU
- [ ] Amplifier: measure the power next to an original board, set the limit for the loudspeaker
- [ ] Microphone strip: check that the keys clear it, break it off after bring-up
- [ ] Clock ring: check the cable fit, LED orientation, shutdown current and regulator temperature

## License

The hardware design files are licensed under the
[CERN Open Hardware Licence Version 2 - Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0).

IKEA, KALLSUP and SJÖSS are trademarks of Inter IKEA Systems B.V. This project is not affiliated with
or endorsed by IKEA.

