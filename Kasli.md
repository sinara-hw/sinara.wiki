# Overview and design philosophy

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

# Specification/initial design

Discussion of Kasli specification is [Issue #129](https://github.com/m-labs/sinara/issues/129).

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

