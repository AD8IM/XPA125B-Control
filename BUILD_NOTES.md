# Build notes

## Hardware

The heart of this radio-amplifier interface is an ESP32 module, in particular for my build I used
an ESP32 Dev Kit board (ESP-WROOM-32) on a breakout board from Osoyoo. I would expect many variants
of the ESP32 which provide BlueTooth would be entirely adequate. I already had a couple of these on
hand that I picked up for a few bucks each at a radio swap meet. A relatively small piece of perf
board should be entirely sufficient to assemble the few components used here.  I chose to use a 
breakout board for convenience of supplying power from the solar setup that powers my shack, and
facilitate future enhancements to this project. In particular, directly integrating to the amplifier
to implement SWR detection and add true automatic tuning that this amplifier lacks.

For the mini-DIN connector I just the double-ended one that came with the amplifier in half.
When I first assembled the circuit I discovered that I had connected the pins in a mirror of 
what was needed, hopefully this information will save someone else from making the same blunder.

For the DIN-6 used on the XPA125B, pin numbers are:
  Looking into the SOCKET, pin 1 is bottom right, pin 6 is top left

```text
     6   o  ||  o   5
     4  o   ||   o  3
     2     o  o     1
```

When looking at the PLUG male end it will be mirrored, pin 1 bottom left, pin 6 top right

Wire color coding for the DIN-6 to DIN-6 cable that came with my XPA125B

```text
pin - wire color - use
---   ----------   ---
1   -  white  -    N/C
2   -  blue   -    PTT signal input: set low/gnd for Tx, float or max 3.2V for Rx
3   -  green  -    band voltage select input
4   -  yellow -    ALC input
5   -  black  -    N/C
6   -  red    -    GND
```

As listed in the README.md you'll also need:

* NPN transistor: 2N2222 used by author
* resistors: 1k0, 10k0, & 2k0 ohm
* ceramic capacitor: 0.1 µF
* wire & solder for making connectons
* a stable power supply for the ESP32, to ensure consistent DAC voltages

* Optional, and a good idea:
    - box to hold the completed interface
    
## Pinout (ESP32 Side)

*   **GPIO 26:** Amplifier PTT Output -> Connect to XPA125B ACC PTT input (Active HIGH for TX)
*   **GPIO 25:** Band DAC Output      -> Connect to XPA125B ACC Band Data input
*   **GND:**     Common Ground        -> Connect to XPA125B ACC GND, PTT switch GND, and ESP32 Power Supply GND.

I chose to skip the optional external PTT switch since my ESP32 doesn't have internal pull-up resistors
so it would need to be added externally. Without the pull-up the interface default to PTT in TX and will stick
there until the safety timout in the code activated, so the software was hacked to detect if this is the case
at start up. If so, it disables the optional external PTT functionality.

Start the project by building out and validating the hardware first
- ensure DIN was not wired in mirror of required
- ensure grounds are good
- ensure power-supply connections are good
- double check that passives are connected to correct pins

## TODO - create fresh image of schematics

![schematics](https://github.com/user-attachments/assets/9c88de5a-8f9e-437e-92f0-efc036906c2f)


## Software

1.  Development environment: Arduino IDE was used, but use whatever you prefer

2.  Libraries:
    * `BluetoothSerial.h` (likely was included with ESP32 Arduino Core)
    * `Regexp.h` (install via Arduino IDE Library Manager or as appropo for your env)

3.  Configuration:
    Adjustable configs are hard-coded in the sketch rather than a separate config file.
    The default should be sane, however they are near the top if you wish to tweak them.

4.  Flashing: Compile and upload the sketch (`.ino` file) to your ESP32 board.

## Software functionality

1.  The ESP32 advertises a BlueTooth connection that you will pair & connect from the IC-705's Bluetooth [SERIAL PORT] function.

2.  The ESP32 periodically polls the IC-705 for its current frequency. The appropriate band is determined and if it has
    changed the voltage needed to set that band is sent to the amplifier via the DAC band pin. The amplifier will then
    switch to the desired band.

3.  The ESP32 also periodically polls the IC-705 for the current PTT TX/RX status. If this has changed since the previous
    polling the amp PTT pin will be set high/low to match the TX/RX status. A safety timer is implemented to prevent
    run-away transmissions from a stuck PTT key.

4.  The ESP32 displays on-going activity to the serial port, which can be monitored to confirm desired behavior.


## Serial Monitor Commands

Connect to the ESP32 via USB and open the Serial Monitor at 115200 baud.

*   `help`: provides summary of available commands
*   `status`: display current connection status, frequency, band, PTT states, and timers.
*   `setcivdebug <true|false>`: enable/disables detailed CI-V message logging.
*   `restart` or `reboot`: Restarts the ESP32.

## TO-DO

* Add max RF GAIN safety to ensure the transceiver is set to no more than 5 watts
* Provide option for using WiFi connectivity instead of BlueTooth
* Provide option for WiFi connections and API server providing status info
* Add support for status displays on ESP32s that provide displays
* Add troubleshooting/debugging guideilnes

## LICENSE

This derivative work uses the GPL v3, original work indicates no licensing guidelines.
https://www.gnu.org/licenses/gpl-3.0.en.html

## Disclaimer

Use of this code and/or hardware setup is entirely at your own risk. Incorrect wiring
or configuration could potentially damage your equipment. Ensure proper grounding and
verify PTT timing and sequencing are appropriate for your equipment, especially on faster modes.



