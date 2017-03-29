# Metlino uTCA MCH

Metlino is a uTCA MCH (rack master) optimised for use in Sinara. It can be operated as either an ARTIQ master or slave, connected to the master via DRTIO. 

Metlino occupies MCH tongues (to do: explain what a tongue is somewhere) 3 & 4. To operate, it requires [Mordovia](uTCAMisc) to fill tongue 2 and [NAT-MCH-Base12-GbE](http://www.nateurope.com/products/NAT-MCH.html) to fill tongue 1. All three boards mount on a shared front-panel.

To do: comment on how this fits in with the RTMs, and what happens with all the clocks. Diagram?

Metlino provides 64 LVDS IOs, accessible through 2 VHDCI connectors, as well as ? FMCs. The VHDCIs are compatible with the [VHDCI carrier](VHDCICarrier) and [Eurocard extension modules](EEMs).

The design files are located in [ARTIQ_EE/PCB_Metlino](https://github.com/m-labs/sinara/tree/master/ARTIQ_EE/PCB_Metlino), the schematic is [here](https://github.com/m-labs/sinara/blob/master/ARTIQ_EE/Metlino_MCH.pdf).

## Specification
* FPGA is Kintex UltraScale KU040 speed grade -1 (p/n XCKU040-1FFVA1156C)
* Connectors
* RAM
* Etc

## Transceiver/connector usage

* SFP123: all DRTIO downstream
* FABRICD: all DRTIO downstream
* FABRICE: not used
* FMC:
  * DP0123: (FMC 4xSFP) DRTIO downstream
  * LA: FMC DIO32: TTL IO
