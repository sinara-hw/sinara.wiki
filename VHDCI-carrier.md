This carrier provides an adapter to allow 8 [Eurocard extension modules](Eurocard extension boards) to be driven from 2 VDHCI connectors. It is designed to be the primary breakout board for [Metlino](Metlino) DIO, but can also be used with [Sayma](Sayma) AMC and other hardware with FMCs via the [AMC-FMC carrier](http://www.ohwr.org/projects/fmc-dio-32chlvdsa/wiki/Wiki).

The design files are located [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/PCB_3U_VHDCI_Baseboard).

## Specification

This carrier is compatible with the Sinara [EEM standard](Eurocard Extension Modules).

Front panel connections:
* Two VHDCI connectors, each routed to 4 extension headers. One VHDCI additionally routes to the backplane connector (?)
* I2C from each VHDCI routed to TCA9548 8-ch multiplexer - one channel to each of the 4 extension headers and one to an EEPROM

Rear connections:
* Barrel connector for +12V power supply
* Optional backplane connector (?)

Internal connections:
* 8 extension headers

## Mockup:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21063737/7fe97eba-be57-11e6-9f20-85538f8e58cf.png)
