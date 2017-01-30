# System design

* Kasli should be small enough that you could place it on the optical table right at the trap and connect 40-100 few-kHz DAC channels or SPI for in-vacuum DACs or miscellaneous front-end electronics to the apparatus.
* It should be (intended to be) used with just some random wall wart with barrel connector to the back.
* That wall wart power supply provides galvanic isolation.
* 3U, vertical PCBs, preferrably 100x160mm eurocards.
* No fans or moving parts inside if possible.
* Don't shoot for ridiculously high density. Neither on the front panel nor on the PCB.
* Don't use VHDCI connectors for the user-facing signals since that high density stuff needs to be broken out in different hardware again. Just do SMA, BNC, or D-sub.
* Really make this simple and cheap, not a monster. Requiring extensions to extensions to extensions seems unwise. Make it so simple and cheap that it is immediately preferable to use two Kaslis instead of one Kasli with an "extended" mixture of functionalities.
* Make this a simple platform. I.e. Kasli would be a carrier (FPGA, SFP, power supply, DRAM, SI5324, oscilltors, USB/JTAG) plus one or two extensions (16 TTL drivers *or* 40 DAC channels *or* CameraLink connector).


The modules can be combined in standard 3U crates or stand-alone boxes like this
![obraz](https://cloud.githubusercontent.com/assets/4325054/21064648/48c72d9c-be5c-11e6-8f8c-6f8e0ff250f1.png)

![obraz](https://cloud.githubusercontent.com/assets/4325054/21064680/738a649a-be5c-11e6-8420-a9e5e48165e5.png)

# Kasli Carrier

* Same clocking/clock recovery/jitter cleaning as Sinara Metlino (SI5324 + oscillator + bootstrap oscillator)
* SPI flash
* USB FTDI JTAG
* Artix, a handful of transcievers, big enough to run a CPU, DRAM controller and a bunch of ARTIQ RTIO PHYs, maybe a 35T or 50T in FGG484
* DDR3
* Two SFP cages to the front - provides DTRIO uplink
* Maybe two SATA to the front or inside
* Backplane connection for DIO and power
* Barrel connector for power supply to the back

Mockup:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21063771/b011c2aa-be57-11e6-86c1-e225ac9ae2b8.png)

# VHDCI Carrier

* Can be used instead of Kasli Carrier
* Connects to one or both VHDCIs on Metlino to allow use of Kasli extensions
* Can also be connected to one or two Sayma AMCs using an FMC-VHDCI board that already exists - [FMC DIO 32ch LVDS a](http://www.ohwr.org/projects/fmc-dio-32chlvdsa/wiki/Wiki)
* Two VHDCI connectors, each routed to 4 extension headers
* I2C from each VHDCI routed to TCA9548 8-ch multiplexer - one channel to each of the 4 extension headers and one to an EEPROM
* Backplane connection for DIO and power
* Barrel connector for power supply to the back
* +3.3V, 100mA management power supply via each VHDI connector - 20mA for Carrier and 20mA for each extension

Design here: <https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/PCB_3U_VHDCI_Baseboard>

Mockup:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21063737/7fe97eba-be57-11e6-9f20-85538f8e58cf.png)

# Extension Interfaces

## IDC Ribbon Cables

15x2 polarized box headers, 2.54mm pitch 
* 8x LVDS differential pairs (bidir, 1.8V)
* I2C (LVCMOS, 3.3V)
* GND (9 conductors)
* +12V power (2 conductors)
* +3.3V, 20mA management power - for EEPROM and other I2C management devices

## Backplane

* DIN 41612 C, 96 position connector
* Compatibility with existing backplane?

# Proposed Extensions

Each extension has an EEPROM on its I2C bus for identification.

## Isolated BNC TTL DIO

* 8x TTL on BNCs
* Two electrically isolated banks of 4
* Direction of each bank set with PCF8574 I2C IO extender or manual switch
* LEDs indicate set direction
* 5 V into 50 Ohm
* Short circuit proof

Design here: <https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/PCB_3U_BNC>

Mockup:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21063812/e2b76c28-be57-11e6-9c69-7113a3785e6c.png)

## Isolated SMA TTL DIO

As above but with SMAs and smaller panel.  

Mockup:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21063845/ffdacf98-be57-11e6-94d8-67db70c74e24.png)

## RJ45 LVDS DIO

* 4x4 LVDS diff pairs on 4x RJ45 connectors
* Can use one or two IDC connections (two RJ45s run off each)
* Direction of each LVDS pair set with PCF8574 I2C IO extender or manual jumpers
* LEDs indicate set direction

Design here: https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/PCB_3U_RJ45

Mockup:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21064550/ae72ab90-be5b-11e6-8713-9faafc6f8b40.png)

## DAC

* Slow, 32/40 channel, 16 bit. E.g. [AD5370](http://www.analog.com/media/en/technical-documentation/data-sheets/AD5370.pdf)
* Interface to Kasli/Metlino-breakout is SPI plus miscellaneous sync lines.
* +- 10 V outputs, <1 kOhm impedance
* 2x D-sub 25 or/and 2x 20 pin IDC

## Camera Link

https://github.com/m-labs/artiq/issues/595

Specification, color space, FPS, buffer length all TBC

## Synthesizer (AOM/EOM Driver) VCO/PLL-based

A low cost synthesiser for driving non-critical AOMs/EOMs.

* four channels per board if possible, two otherwise.
* No requirement for deterministic phase control or <kHz resolution.
* Pack four outputs onto a Kasli extension card.
* To be used with external power amp if required.
* Synthesizer ~40 MHz to ~4 GHz: e.g. [ADF4351](http://www.analog.com/media/en/technical-documentation/data-sheets/ADF4351.pdf) (like the [SynthNV](https://windfreaktech.com/product/rf-signal-generator-and-power-detector/)) or [HMC833](http://www.analog.com/media/en/technical-documentation/data-sheets/hmc833.pdf) (up to 6 GHz).
* Frequency reference from internal Quartz.
* Include the usual chain of (similar to Sayma AFE Allaki digital output):
  * user-mountable filters
  * pre-amp
  * attenuators
  * rf switch
  * user-mountable frequency doubler (to 8 GHz) or quadrupler (to 16 GHz)

## Synthesizer (AOM/EOM Driver) DDS-based

* Like the VCO/PLL-based Synthesizer but with a DDS as the synthesizer
* For sub-Hz frequency resolution and controlled phase steps (no absolute phase control)
* External SMA reference frequency input.
* As many channels as reasonably possible on a 100x160mm Eurocard
* DDS, e.g. [AD9912](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9912.pdf)

# Mounting

## Enclosures

Frame enclosures [like this one](http://schroff.pentair.com/en/schroff/plug-in-units---frame-type---kits/3074457345616861429) can be used for standalone operation.

Other examples:
* <https://www.amazon.com/1455N-Silver-Aluminum-Sized-Guide/dp/B004RIKZ6A>
* <http://pixustechnologies.com/products/custom-chassis-solutions-4/instrumentation-cases/versatile-series/>
* <http://uk.farnell.com/vero/114-52008l/case-eurocard-3u-6hp/dp/1277439>
* <http://www.srs-products.co.uk/netcase.htm>
* <http://uk.rs-online.com/web/p/rack-panels/1866766/>

## Subrack

Larger numbers of extensions can go into a subrack which can be [small](http://schroff.pentair.com/en/schroff/Ratiopac-PRO/3074457345616862510) or 
[large 19 inch](http://schroff.pentair.com/en/schroff/Products/3074457345616862554)