# Eurocard Extension Modules

Eurocard Extension Modules (EEMs) is a Sinara standard for low-cost, low-bandwidth peripherals that are controlled by ARTIQ DRTIO. The design philosophy for EEMs is: _keep things as simple as possible_. 

Power and a digital interface (ARTIQ DRTIO) is supplied to EEM peripherals by IDC ribbon cables driven by an EEM Carrier board. 

# System mockups:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21064648/48c72d9c-be5c-11e6-8f8c-6f8e0ff250f1.png)
![obraz](https://cloud.githubusercontent.com/assets/4325054/21064680/738a649a-be5c-11e6-8420-a9e5e48165e5.png)

# EEM Mechanical

EEM peripheral PCBs are  
- 100 mm tall
- up to 160 mm long

# EEM Carriers

Carrier PCBs expose several IDC Electrical Interfaces (see below) that supply power and IO to EEM peripherals. Presently, Sinara includes support for two EEM Carrier boards:
- [Kasli Carrier](Kasli) can serve as a stand-alone ARTIQ Master that generates DRTIO signals
- [VHDCI Carrier](VHDCICarrier) interfaces with Sayma or Metlino boards that generate DRTIO signals

# EEM IDC Electrical Interface

Extension modules connect to the Carrier via an IDC ribbon cable (2x15 with 100 mil pin-to-pin spacing and 50 mils wire-to-wire spacing). 

Pin header:

| Function | Comment    | Pin(s) | pin designation if used for SPI | RJ45 SPI |
| -------- | ---------- | ------ | ------- | ----- |
| GND      |            | 1, 4, 7, 10, 13, 16, 19, 22, 25 | | |
| +12V     | 2A max (5A max for all EEM+Kasli/VHDCI together) | 28, 29 | | |
| +3V3     | 20mA max, managmenet power for EEPROMs etc | 30 | | |
| I2C      | 3V3 LVCMOS | 26 (SDA), 27 (SCL) | | |
| LDVS_1    | LVDS, bi-directional | 2 (P), 3 (N) | SCLK0, clock-capable | SCLK0, clock-capable |
| LDVS_2    | LVDS, bi-directional  | 5 (P), 6 (N) | MOSI | MOSI0 |
| LDVS_3    | LVDS, bi-directional  | 8 (P), 9 (N) | MISO | MISO0 |
| LDVS_4    | LVDS, bi-directional  | 11 (P), 12 (N) | CS0 | CS0 |
| LDVS_5    | LVDS, bi-directional | 14 (P), 15 (N) | CS1 | SCLK1 |
| LDVS_6    | LVDS, bi-directional | 17 (P), 18 (N) | | MOSI1 |
| LDVS_7    | LVDS, bi-directional | 20 (P), 21 (N) | |MISO1 |
| LDVS_8    | LVDS, bi-directional | 23 (P), 24 (N) | | CS1 | 

LVDS is compatible with 1.8V, 2.5 and 3.3V bank supply.
Metlino utilises 1.8V FPGA bank supply, while Kasli utilises 2.5V supply.

Each EEM peripheral has an EEPROM on its I2C bus for identification.

# IDC Connector Protocol

Two digital IO protocols are supported for the LVDS lines on each IDC cable. See [Issue #164](https://github.com/m-labs/sinara/issues/164) for discussion. Protocol choice is baked-in when the ARTIQ Master FPGA's bitstream is compiled. 
  * SERDES-TTL
  * TTL or SPI selectable at runtime.

The following extension types are supported for each IDC cable:
  1. 8x SERDES-TTL
  2. 4x TTL/SPI + 4x SERDES-TTL
  3. 4x TTL/SPI + 4x TTL/SPI

SPI Phys have the pin assignment: SCLK, MOSI, MISO, CS in that order.

Likely configuration:
- Metlino: 8 EEMs all 8x SERDES-TTL
- Sayma: 4 EEMs with 4x TTL/SPI + 4x SERDES-TTL each on the FMC-VHDCI 
  - sufficient to support Novo, Zotino, Mirni, and Urukul
- Kasli: 4 EEMs with 8x SERDES-TTL and 4 EEMs with 4x TTL/SPI + 4x SERDES-TTL

# EEM Chassis/Enclosures
EEM PCBs are designed to mount either in a stand-alone enclosure, or in a 19'' rack. If in a rack,
- pitch is 12 HP ("wide") or 4 HP ("narrow") wide. 

Suitable enclosures:
* Standard frame enclosures [like this one](http://schroff.pentair.com/en/schroff/plug-in-units---frame-type---kits/3074457345616861429)
* <https://www.amazon.com/1455N-Silver-Aluminum-Sized-Guide/dp/B004RIKZ6A>
* <http://pixustechnologies.com/products/custom-chassis-solutions-4/instrumentation-cases/versatile-series/>
* <http://uk.farnell.com/vero/114-52008l/case-eurocard-3u-6hp/dp/1277439>
* <http://www.srs-products.co.uk/netcase.htm>
* <http://uk.rs-online.com/web/p/rack-panels/1866766/>

Suitable racks:
* [small](http://schroff.pentair.com/en/schroff/Ratiopac-PRO/3074457345616862510)
* [large 19 inch](http://schroff.pentair.com/en/schroff/Products/3074457345616862554)



# Backplane

Following is a summary of a proposed backplane. Note that presently there is no officially supported EEM backplane (only the IDC connectors). 

 * [Backplane design discussion, issue #129](https://github.com/m-labs/sinara/issues/129)
 * [Second backplane discussion, issue #168](https://github.com/m-labs/sinara/issues/168)

The 96 position DIN 41612 or 170(stacked 340) position AMC connector from Kasli  should be used to supply
backplane-compatible EEMs. Supporting the backplane from an EEM is optional.
Depending on electrical simplicity an EEM could opt to support IDC _and_
backplane signaling as a runtime alternative, or as a fixed design choice.

The equivalent of four EEMs is supplied from Kasli through the backplane.
Whether these four backplane EEMs are in addition to the eight IDC EEMs or mutually exclusive with them remains TBD. The backplane is passive.

  * 1 pin: 3.3 V management power
  * 2 pins: 12 V
  * 3 pins: GND
  * 4x2 (1 pair per EEM): provide a reference clock signal to EEMs
  * 4x2 (2 per EEM): I2C
  * 4x2x8 (8 LVDS pairs per EEM)
  * 10 pins remaining for more power/GND

The signals are star-routed to several EEM DIN 41612 connectors in a barrel-shifted way so that a single EEM can claim up to four EEM links. The EEM connector pinout should be the same as Kasli. The four CLK/I2C/LVDS groups should be assigned in two different ways.

If the unused LVDS and clock stubs are not a problem, the backplane layout
could be a very flexible routing (where 4-link EEMs can be plugged into any slot) or a more fixed routing (but with no stub problems).

## Fixed backplane links

  * 0: 0, 1, 2, 3 (Kasli)
  * 1: 0, 1, 2, 3 (up to quad-link EEM)
  * 2: 1, 2, 3    (up to triple-link EEM)
  * 3: 2, 3       (up to double-link EEM)
  * 4: 3          (single-link EEM)

The EEM pitch should such that a 19 inch subrack can be filled.
Then if e.g. a single-link EEM is pliugged into slot 1, it will claim only
link 1 and all slots to the right (2-4) can be used. A double-link EEM plugged into slot 3 would claim links 2 and 3 and slot 4 can not be used.
An N-link EEM requires that the N-1 slots to the right of it are empty.

## Flexible backplane link routing


  * 0: 0, 1, 2, 3
  * 1: 1, 2, 3, 0
  * 2: 2, 3, 0, 1
  * 3: 3, 0, 1, 2
  * 4: 0, 1, 2, 3
  * 5: 1, 2, 3, 0
  * 6: 2, 3, 0, 1
  * etc.

The pitch between connectors on the backplane can e.g. be 4 HP.
If e.g. Kasli is plugged into slot 0, it drives all four groups from there.
Then if e.g. a single-link EEM is pliugged into slot 1, it will claim only
link 1. A double-link EEM plugged into slot 6 would claim links 2 and 3.
An N-link EEM requires that the N-1 slots to the right of it are empty.


## IDC-to-DIN mezzanine

To clean up the wiring in the rack, one could design a simple mezzanine for Kasli (or the VHDCI carrier) that plugs into its IDC-EEM connectors (four or 8) and then routes them through another (or two) DIN connectors to the backplane.
The backplane would then do all the wiring for EEMs significantly reducing the ribbon rats nest.
