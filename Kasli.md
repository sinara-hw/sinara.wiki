# System design

* Kasli should be small enough that you could place it on the optical table right at the trap and connect 40-100 few-kHz DAC channels or SPI for in-vacuum DACs or miscellaneous front-end electronics to the apparatus.
* It should be (intended to be) used with just some random wall wart with barrel connector to the back.
* That wall wart power supply provides galvanic isolation.
* SFP for DRTIO uplink and whatever outputs/inputs to the (its!) front panel.
* It should be inside one of [these frame enclosures](http://schroff.pentair.com/en/schroff/plug-in-units---frame-type---kits/3074457345616861429)
* If one wants to pack multiple of them, those can still go into a subrack be it [small](http://schroff.pentair.com/en/schroff/Ratiopac-PRO/3074457345616862510) or 
[large 19 inch](http://schroff.pentair.com/en/schroff/Products/3074457345616862554)
* 3U, vertical PCBs, preferrably 100x160mm eurocards.
* No fans moving parts inside.
* If they are placed in a rack, they can power from the backplane (same single-supply voltage) break out to the backplane and then people can do what they want with those signals (e.g. several SPI and several digital lines).
* Don't shoot for ridiculously high density. Neither on the front panel nor on the PCB.
* Don't use VHDCI connectors since that high density stuff needs to be broken out in different hardware again. Just do SMA, BNC, or D-sub.
* Really make this simple and cheap, not a monster. Requiring extensions to extensions to extensions seems unwise. Make it so simple and cheap that it is immediately preferable to use two Kaslis instead of one Kasli with an "extended" mixture of functionalities.
* Make this a simple platform. I.e. Kasli would be a carrier (FPGA, SFP, power supply, DRAM, SI5324, oscilltors, USB/JTAG) plus one or two stacked mezzanines (16 TTL drivers *or* 40 DAC channels *or* CameraLink connector).


# Details

* Same clocking/clock recovery/jitter cleaning as Sayma metlino (SI5324 + oscillator + bootstrap oscillator)
* SPI flash
* USB FTDI JTAG
* Artix, a handful of transcievers, big enough to run a CPU, DRAM controller and a bunch of ARTIQ RTIO PHYs, maybe a 35T or 50T in FGG484
* DDR3
* generate the usual physicist voltages with good quality from a single flexible input
* two SFP cages to the front, maybe two SATA to the front or inside
* DIN 41612 C, 96 position to the back full with digital signals from/to FPGA and the power supplies generated
* barrel connector for power supply to the back
* 100 mil header for mezzanines full with digital signals from/to FPGA and power supplies generated