# Overview

Kasli is low-cost FPGA carrier, capable of controlling 8 [Eurocard extension modules](https://github.com/m-labs/sinara/wiki/Eurocard-Extension-Modules). It can act as either an ARTIQ master, or as a slave connected to the master via DRTIO.


![obraz](https://cloud.githubusercontent.com/assets/4325054/21063771/b011c2aa-be57-11e6-86c1-e225ac9ae2b8.png)
(above) Mockup image. Image may not reflect latest specification (below). 

# Specification/initial design

Kasli is compatible with the Sinara [EEM standard](Eurocard Extension Modules). It's design is based on the discussion in [issue #129](https://github.com/m-labs/sinara/issues/129).

Front panel connections:
* 3 SPF connectors for DRTIO
* 1 micro USB for JTAG
* 1 SMA, used for: RTIO reference clock input in master/stand-alone mode; recovered DRTIO clock output in slave mode. Inputs are +10dBm, 50Ohm single-end sine or square-wave, outputs are ?.
* 1 SMA, used for either (selectable by jumpers and on-board mux): copy of first SMA (for daisy-chaining); or a second clock input that is sent to the backplane (if we decide to use one). 

Rear connections:
* Barrel connector for +12V power
* Optional DIN 96 con?

Internal connections:
* Hosts 8 EEMs using standard EEM headers
* 4 EEMs via backplane (+ clocks) ??
* 1 SATA connected to a transciever

General:
* Artix, a handful of transcievers, big enough to run a CPU, DRAM controller and a bunch of ARTIQ RTIO PHYs, maybe a 50T in FGG484
* DDR3, SPI flash, a few LEDs, USB FTDI JTAG + UART
* Same clocking/clock recovery/jitter cleaning as Sinara Metlino (SI5324 + oscillator + bootstrap oscillator)

## Mechanical

Kasli is 4HP wide.
