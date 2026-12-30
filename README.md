# ESP32 Controller for XPA125B Amplifier with IC-705 via Bluetooth CI-V

Many thanks go out to the originator who did the initial heavy work behind 
this project.  This fork was created to hold my desired customizations, 
documentation updates, and ensure it's future availability.

Original can be found at https://github.com/lucidnx/XPA125B-Control

## Overview

This project uses an ESP32 microcontroller as an interface between an Icom IC-705
transceiver (via BlueTooth) and a Xiegu XPA125B linear amplifier. It provides automatic
band switching of the amplifier based on the radio's frequency and will key up/down the
amplifier based on the radio's actual transmit status. Communication betwen the interface
and the radio is via CI-V over Bluetooth.

The original version included optional support for an external PTT input to the ESP32, however
many variants of the ESP32 don't provide an a settable internal pull-up resistor on I/O pins.
During initialization the interface will check the status of the external PTT input pin and
if it is not HIGH will disable this feature.

## Features

*   **Automatic Amplifier Band Switching**
*   **Amplifier PTT Control**
*   **Bluetooth Connectivity**
*   **Safety Timers**
*   **Serial Monitor**

## Not supported

* Automatic amplifier tuning
This is not possible via either the XPA125B ACC or comm/civ ports. Adding this would require
connecting wiring to the ATU Tuning button /and/ a way to detect when tuning succeeded.

* Detection of poor amplifier SWR
The XPA125B doesn't provide SWR data via ACC or comm/civ ports.

* Changing amplifier operational modes between amp enabled or in bypass mode.

* Without tapping into the internals of the XPA125B the only I/O supported are:
  - band detection and switching
  - PTT switching
  - ALC feedback

## Hardware Requirements

* Icom IC-705 Radio
* Xiegu XPA125B Amplifier
* ESP32 module
  - tested on ESP-WROOM-32, by author of original project
  - tested on ESP32 Dev Kit board, by author of this fork
  - likely compatible with many other variants
* NPN transistor: 2N2222 used by author
* resistors: 1k0, 10k0, & 2k0 ohm
* ceramic capacitor: 0.1 µF
* wire & solder for making connectons
* mini-DIN 6 pin female connector
* power supply for the ESP32, needs to be stable to ensure consistent DAC voltages

* Optional, but recommended
    - small perf board to hold components
    - and/or ESP32 breakout-board
    - box to hold the completed interface

* Optional
    - foot or other momentary switch if external PTT desired

## Notes

* Not all ESP32 models provide the ability to set an internal pull-up resistor on the GPIO port
    - EG the ESP32 Dev Kit, which means that the optional external PTT switch would need additional components for this

## LICENSE

This derivative work uses the GPL v3, original work indicates no licensing guidelines.
https://www.gnu.org/licenses/gpl-3.0.en.html

## Disclaimer

Use this code and hardware setup at your own risk. Incorrect wiring or
configuration could potentially damage your radio or amplifier. Ensure proper
grounding and verify PTT timing and sequencing are appropriate for your
equipment, especially on faster modes.

