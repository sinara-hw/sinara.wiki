Breaks out 2 VHDCI connectors into a [Kasli](Kasli)-style carrier, capable of driving 8 [Eurocard extension modules](Eurocard extension boards). This is designed to be the primary breakout board for [Metlino](Metlino) DIO, but can also be used with [Sayma](Sayma) AMC and other hardware with FMCs via the [AMC-FMC carrier](http://www.ohwr.org/projects/fmc-dio-32chlvdsa/wiki/Wiki).

The design files are located [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/PCB_3U_VHDCI_Baseboard).

## Specification

* Two VHDCI connectors, each routed to 4 extension headers
* I2C from each VHDCI routed to TCA9548 8-ch multiplexer - one channel to each of the 4 extension headers and one to an EEPROM
* Backplane connection for DIO and power
* Barrel connector for power supply to the back
* +3.3V, 100mA management power supply via each VHDI connector - 20mA for Carrier and 20mA for each extension

## Mockup:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21063737/7fe97eba-be57-11e6-9f20-85538f8e58cf.png)
