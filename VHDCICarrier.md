# VHDCI Carrier Overview 

This carrier is an adapter to allow 8 [EEM](https://github.com/m-labs/sinara/wiki/Eurocard-Extension-Modules) to be driven from 2 VDHCI connectors. 

## ARTIQ PCBs with VHDCI 
__[PCB_Metlino](Metlino)__ serves as the ARTIQ Core Device in uTCA crates. Metlino has a pair of VHDCI connectors on its front panel that are driven directly by the Metlino FPGA (low latency). The VHDCI Carrier permits breakout of Metlino IO for use EMM peripherals.  

__[PCB_Sayma_AMC](Sayma)__ has an LPC FMC connector. There exist FMC-VHDCI adapters such as [AMC-FMC carrier](http://www.ohwr.org/projects/fmc-dio-32chlvdsa/wiki/Wiki).

## VHDCI Carrier Specification

The design files are located [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/PCB_3U_VHDCI_Baseboard).
This carrier is compatible with Sinara [EEM](https://github.com/m-labs/sinara/wiki/Eurocard-Extension-Modules) peripherals.

Front panel connections:
* Two VHDCI connectors, each routed to 4 extension headers. One VHDCI additionally routes to the backplane connector (?TODO?) 
* I2C from each VHDCI routed to TCA9548 8-ch multiplexer - one channel to each of the 4 extension headers and one to an EEPROM

Rear connections:
* Barrel connector for +12V power supply
* Optional backplane connector (?TODO?)

Internal connections:
* 8 IDC connectors for [EEM](https://github.com/m-labs/sinara/wiki/Eurocard-Extension-Modules)

## Mockup:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21063737/7fe97eba-be57-11e6-9f20-85538f8e58cf.png)
