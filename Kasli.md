# System design
Discussion of Kasli specification is [Issue #129](https://github.com/m-labs/sinara/issues/129).
* Kasli should be small enough that you could place it on the optical table right at the trap and connect 40-100 few-kHz DAC channels or SPI for in-vacuum DACs or miscellaneous front-end electronics to the apparatus.
* It should usable with just some random wall wart power supply (that is not excessively noisy) with barrel connector to the back.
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

# Kasli carrier

* Codename: *Kasli*
* Artix, a handful of transcievers, big enough to run a CPU, DRAM controller and a bunch of ARTIQ RTIO PHYs, maybe a 50T in FGG484
* DDR3, SPI flash, a few LEDs, USB FTDI JTAG + UART
* Same clocking/clock recovery/jitter cleaning as Sinara Metlino (SI5324 + oscillator + bootstrap oscillator)
* One SMA connector in the front panel for RTIO reference clock. Input to the SI5324 clock cleaner in stand alone mode or RTIO reference clock output in satellite mode.
* One SMA connector in the front panel to supply the reference clock to the backplane (DDS/VCO reference clock)
* Two SFP cages to the front - provides DRTIO uplink and downlink
* Maybe two SATA to the front or inside
* Backplane connection for four extension modules and power
* 8 IDC connectors for extension modules
* Barrel connector for power supply to the back, preferrably up to 24 V input.
* Locking barrel connectors (e.g. [connector](http://www.digikey.com/products/en?keywords=sc1472-nd) and [plug](http://www.digikey.com/product-detail/en/switchcraft-inc/761K/SC1148-ND/241919))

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

* Codename: *Bolshaya*
* DIN 41612 C, 96 position connector
* Compatibility with existing backplane: no
* Star topology for four extension modules.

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

## Multi-channel DAC

Multi-channel DAC, codenamed *Zotino*. Specification below, based on the discussion at [#142](../issues/142):
- **Channel count**: 32 channels from a single 32 channel DAC
- **update rate**: 10 channels simultaneously  at >~100kSPS (assume SPI running at 50MHz)
- **Outputs**: +-12V
- **Resolution**: 16 bits
- **Bandwidth**: 
  - differential: Butterworth response with 100kHz cut-off 
  - common-mode: suitable chokes and common-mode filter to keep worst-case channel-channel cross-talk <-60dB when driving 1MHz sine into a high-impedance load using a 5m cable.
   - Recommendation should also be made for common-mode/differential mode Rx filter as part of this design (will be required for testing).
- **Output drive**: the outputs should be a able to drive ~5m of SCSI cable with a 100kHz full-scale sinusoid without significant degradation of bandwidth, SFDR etc.
- **Low-frequency noise**: 0.1Hz - 1kHz noise < 10ppm RMS
- **Integrated noise** - 10Hz to 20MHz integrated noise < 30ppm RMS. 
- **Noise density** -  <1nVrtHz for all frequencies >=1MHz (includes both white noise and output spurs due to SMPSs, DAC clocks, etc.)
- **Drift**: <10ppm over 24 hours in a +-1K "lab" environment
- **Connectors**: 
  1. 1xHD68 (SCSI III) connector on front panel. 32 twisted pairs used for the DACs (1 conductor of each pair is GND), 2 pairs used for +-15V, GND.
  2. 4 10x2 100mil header on the PCB, each providing 8 DAC channels, +-15V. (If room, also add unregulated +12V to this header).
  3. We additionally design a 3U passive (straight through) BNC breakout board. Up to 4 of these can be connected to the headers to break the DAC channels out onto BNCs for low-density applications. It is anticipated that the HD68 will be DNP when these boards are used.
- **DIO**: "Standard" Kasli extension board connections (I2C, 8xLVDS, power, etc) either from pin header or backplane. Will require switching/jumpers to select BP & header. 5xLVDS lines used for DAC SPI bus: CLK, MOSI, MISO, SYNC, LDAC
- **Thermal**: ideally, this board should be designed to operate (and meet drift specification) without forced air cooling (e.g. suitable heat-sinks and choice of lowish power OpAmps). If not possible, add suitable fans/etc.
- **Screening**: as required to ensure noise specifications are met in a realistic EMI environment (e.g. adjacent Kasli etc).
- **Misc**: EEPROM etc per Kasli extension standard

## Multi-channel ADC

Multi-channel ADC, codenamed *Novogorny*. This is intended to be a medium-performance design, targeting slow feedback loops and data-logging applications. It will not aim for anything particularly ambitious in terms of noise/drift/speed/channel count, and is likely to be based on an IC like the [ADAS3022](http://www.analog.com/en/products/analog-to-digital-converters/ad-converters/adas3022.html#product-overview). "Cheap and simple" is the goal here.

Specification below, based on the discussion at [#153](../issues/153):
- **Channel-count**: 8
- **Connectors**: insulated BNCs, front panel based on 3U_BNC module
- **Resoultion**: 16-bit, with RMS noise and drift in a +-1K "typical lab environment" <~ a few LSB.
- **Sample rate**: >100kSPS for a single channel (1MSPS would be nice)
- **Input range**: +-10V max, ideally with several gain/range settings
- **Front-end**: basic common-mode + differential-mode filters to minimise RFI issues in a lab environment. Filter cut-off chosen to avoid compromising ADC bandwidth too much. Suitable protection diodes (eg so 10V can be connected to the input when the board is not powered)
- **Grounding**: 10k between input grounds and circuit ground. Either keep grounds for all inputs isolated from each other (preferred) or tie input grounds together, and add suitable common mode chokes.
- **Input termination**: 10k to input grounds. This is a low speed board, so 50R termination not required.

## Camera Link

* Codename: *Koster*

https://github.com/m-labs/artiq/issues/595
The extension module should be dumb adapters.
Will probably consume two extension connectors and needs IOSERDES.

## Synthesizer (AOM/EOM Driver) VCO/PLL-based

A low cost synthesiser for driving non-critical AOMs/EOMs.

* Codename: *Mirny*
* four channels per board if possible, two otherwise.
* No requirement for deterministic phase control or <kHz resolution.
* Pack four outputs onto a Kasli extension card.
* To be used with external power amp if required.
* SPI plus a couple TTL/CS for attenuators/RF switches.
* Synthesizer ~40 MHz to ~4 GHz: e.g. [ADF4351](http://www.analog.com/media/en/technical-documentation/data-sheets/ADF4351.pdf) (like the [SynthNV](https://windfreaktech.com/product/rf-signal-generator-and-power-detector/)) or [HMC833](http://www.analog.com/media/en/technical-documentation/data-sheets/hmc833.pdf) (apparently a convenient superset of the ADF4351).
* Frequency reference from internal Quartz.
* Include the usual chain of (similar to Sayma AFE Allaki digital output):
  * user-mountable filters
  * pre-amp
  * attenuators
  * rf switch
  * maybe: user-mountable frequency doubler (to 8/12 GHz) or tripler/quadrupler (to 16/18 GHz)

## Synthesizer (AOM/EOM Driver) DDS-based

* Codename: *Urukul*
* Like the VCO/PLL-based Synthesizer but with a DDS as the synthesizer (same RF signal chain minus the frequency double/tripler)
* For sub-Hz frequency resolution and controlled phase steps (no absolute phase control)
* External SMA reference frequency input.
* As many channels as reasonably possible on a 100x160mm Eurocard (i.e. two channels probably)
* DDS, e.g. [AD9912](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9912.pdf)

## SPI bus "Hub"

* Codename: *Sary*
* Drive several SPI buses/devices
* Either with an actual SPI multiplexer/driver/extender (like they exist for I2C) or with a SPI-based CS decoder plus drivers.
* Four-wire SPI only (no half-duplex)
* Connectors should be reliable, reasonably small, commercially available
* Connectors should power the frontend device

## I2C bus "Hub"

* Codename: *Berdenish*
* Like the Sary but for I2C.
* [TCA9548A](http://www.ti.com/lit/ds/symlink/tca9548a.pdf) or similar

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