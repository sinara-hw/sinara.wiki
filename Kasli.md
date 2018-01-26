# Overview

Kasli is low-cost FPGA carrier, capable of controlling at least 8 [Eurocard extension modules](EEM). It can act as either an ARTIQ master, or as a slave connected to the master via DRTIO.

[![Kasli v1.0 top](images/Kasli_v1.0_top_small.jpg)](images/Kasli_v1.0_top.jpg)

[Master thesis proposal talk](talks/pawel_kasli_mgr2.pdf) by Paweł.

# Specification/initial design

Kasli is compatible with the Sinara [EEM standard](EEM). Its design is based on the discussion in [issue #129](https://github.com/m-labs/sinara/issues/129).

Front panel connections:
* 3 SFP connectors for Ethernet (if Kasli is the master) and DRTIO (one upstream, two downstream).
  * SFP1: [Ethernet](https://github.com/m-labs/misoc/issues/54) in stand-alone (if Kasli is master), DRTIO upstream otherwise
  * SFP2: DRTIO downstream
  * SFP3: DRTIO downstream or special purpose.
* Remaining transceivers:
  * SATA1 ("host" pinout, not "disk"/"reversed"): DRTIO downstream or special purpose
* 1 micro USB for JTAG and serial console.
* 1 SMA to/from the clock recovery chip, function selectable by jumpers and/or on-board mux:
  * RTIO reference clock input in master/stand-alone mode (10 dBm sine/square)
  * recovered DRTIO clock output in slave mode (10 dBm square)
* 1 SMA:
  * DDS/PLL clock input that is sent to a clock fan-out.

EEM connectivity depending on pin count:
* If only 8 EEMs can be supported:
  * EXT0-3: backplane+IDC
  * EXT4-7: IDC
* If more than eight EEMs can be supported:
  * EXT0-3: IDC
  * EXT4-7: IDC
  * EXT8-...: backplane

* **A 50T in FFG484 has enough pins for 10 extension modules**
* **A 75T or 100T in FFG484 has enough pins to support 12 extensions modules.**

Rear connections:
* Barrel connector for +12V power, used for Kasli and passed through to the EEM IDCs. 12V power should be dimensioned to the EEMs (0.5 A for a single [Zotino](Zotino) and Kasli should not be a bottle neck). Preferrably a locking barrel connector.
* DIN 41612 96 position connector to backplane.
* DIN 41612/Barrel mechanical conlficts to be resolved.

Rack-internal connections:
* Hosts 8 EEMs using standard EEM headers
* Up to 4 EEMs via backplane (+ clocks). Either as an alternative connectivity to the first four EEM IDC connectors, or as an additional four EEMs (numbers 8-12)
* 1 SATA (wired as master/host) connected to a transciever
* Several SMA (or smaller) connectors from the clock fan-out if there is space. Single-ended.

General:
* FPGA: 7 Series Artix, a handful of transcievers, big enough to run a CPU, DRAM controller and a bunch of ARTIQ RTIO PHYs, maybe a 50T in [FGGA484](https://www.xilinx.com/support/documentation/data_sheets/ds180_7Series_Overview.pdf#page=3)
* If we run out of logic/DSP/BRAM, there are the 75T and 100T in the same pin compatible package.
* Some DDR3, 64-bit wide, SPI flash, a few (2-4) LEDs, USB FTDI JTAG + UART
* Same clocking/clock recovery/jitter cleaning as Sinara Metlino (SI5324 + oscillator + bootstrap oscillator)

Mechanical:
* Kasli should be 4HP wide.
* Two mechanical use-cases:
  * Kasli and a bunch of EEMs in a 3Ux19" Sub-Rack. Power supply in the back.
  * Kasli and a one (or a few) EEMs in some small enclosure. Distributed over the lab, small external wall-wart power supply.

Screening:
* TBD

Thermal:
* Should be able to operate without forced air or an on-board fan, i.e. rack convection should be sufficient.

# Accessories

## Standalone

* 1000BASE SFP module for Ethernet connection. One of the following:
  * 1000BASE-BX-U and 1000BASE-BX-D and LC-LC fiber and SFP slot in upstream switch port
  * 1000BASE-T GBIC, RJ45 and RJ45 connection (or another GBIC plus SFP slot) in upstream switch
  * Direct attach cable (twinax), and SFP slot in upstream switch
  * Pair of 1000BASE-LX modules plus LC-LC duplex fiber and SFP slot in switch
* Ethernet switch if not already present
* 12V Power supply, >=5A, with barrel connector, 5.5 mm OD, 2.5 mm ID, can be locking
* Several 30 pin IDC cables to connect EEM modules
* 3U Subrack/crate
* Computer and ARTIQ
