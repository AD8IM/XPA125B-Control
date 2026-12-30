# Setup

## Initial functional validation

1. Plug the interface into the XPA125B ACC DIN port

2. Verify that the IC-705 antenna port is connected to the XPA125B
   and that the XPA125B is connected to the desired antenna or 50 ohm test load.

3. Power on the IC-705, then XPA125B and the ESP32 interface.

4. On XPA125B ensure Band selection is set to 'Automatic', and PA is off/bypassed.

5. On the IC-705, under settings you will want to set `Serial Port Function` to `CI-V (Echo Back OFF)`.

6. On the IC-705, go to Settings -> Bluetooth -> device pairing.
   Look for and pair to `XPA125B Control` (or other name if you changed it)

- **NOTE:** Once the pairing is complete neither the radio nor amp should be in TX mode.
            If either is in TX mode than review the circuitry, and then software if circuit is verified good.

7.  On the IC-705, confirm auto-band switching:
    - select any of the HF bands
        - The amplifier should automatically switch to that band.
    - Repeat for all of HF bands to confirm this functionality fully

8.  On the IC-705, confirm TX/RX functionality.
    - select any of the HF bands
    - double check that the XPA125B is still set for PA off/bypassed
    - set to a modulation that doesn't have a carrier (EG SSB)
    - activate the PTT button on the radio
        - the amp should go into TX mode
    - release the button
        - the amp should go into RX mode
    
If anything seems odd you can monitor the ESP32 serial output for status messages.

## Tuning setup

Since the XPA125B does NOT have built-in tuning you should pre-tune on each band at the 
frequency you are most likely to use there initially.  Depending on your antenna characteristics
you may repeat this when you change frequencies on a given band.

1. On the XPA125B ensure that PA off/bypassed

2. On the IC-705 select the desired HF band
    - set the desired frequency
    - set to a modulation that has a carrier (EG RTTY or CW)
    - if you have tuner attached to the IC-705 you should disable it
        - if using the Icom AH-705 tuner, double check that auto-tune is off
    - set TX to 50% power
    - activate the PTT button on the radio
        - while the PTT button is still pressed, push and hold the TUNE button on the XPA125B
        - hold both the PTT & TUNE buttons until the XPA125B finds a suitable tuning and stops clicking
    - let go of PTT for a second or two, press again for a moment to review the SWR values on the front of the amp

    When returning to this band the XPA125B will automatically reset to this tuning

    - repeat this for all HF bands you might work with the amplifier enabled

## Usage

At this point you can set PA to on/active and perform test transmissions using your desired mode of operation.
Note that you should send no more than 5 watts of RF power into the XPA125B.  If operating the IC-705 on external
power this means you should be using no more than 50% power. Exceeding 5 watts may adversely impact signal
quality, and may result in excessive heating during a multi-minute transmission. This over-heating may result
in reduced power reaching the antenna, which sounds similar to a fading signal from QSB.

## **IMPORTANT REMINDERS**

* Ensure RF GAIN is set to ensure no more than 5 watts is provided to the amplifier
* Amplifier SWR is only available via the front display
* Changing frequencies may require retuning (which is a manual process)
* Digital modes may have high duty cycles that can lead to overheating
* Be mindful of any maximum allowed PEP regulations when using directional antennas
