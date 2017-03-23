# Eurocard Extension Modules

Eurocard Extension Modules (EEMs) provide a lower cost, simpler platform than uTCA for hardware that requires real-time control, but not the performance and complexity of the uTCA hardware. They fit within the standard 3U Eurocard format, so that all boards are 100mm wide and a maximum of 160mm deep. They are typically either 12HP ("wide") or 4HP ("narrow") wide. But since (and if) the interconnections are IDC ribbons, the width is flexible.

Extension modules connect to a carrier, such as [Kasli](Kasli) or the [VHDCI carrier](VHDCICarrier), which provides power and DRTIO PHYs. They are designed to be mounted either in stand-alone enclosures, or in a rack with a carrier, and connect to the carrier via ribbon cable.

The design philosophy for extension modules is: _keep things as simple as possible_. So, don't aim for very high density on the board or front panel in designs; it's generally better to use multiple simple modules than a single overly complicated monster! Prefer low-density connectors (DB, SMA, BNC), over higher density alternatives like VHDCI, which need further breakout. Where possible, avoid fans and moving parts.

System mockups:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21064648/48c72d9c-be5c-11e6-8f8c-6f8e0ff250f1.png)
![obraz](https://cloud.githubusercontent.com/assets/4325054/21064680/738a649a-be5c-11e6-8420-a9e5e48165e5.png)

# Electrical interface

2x15 100mil pin header:

| Function | Comment    | Pin(s) |
| -------- | ---------- | ------ |
| GND      |            | 1, 4, 7, 10, 13, 16, 19, 22, 25 |
| +12V     | 100mA max  | 28, 29 |
| +3V3     | 20mA max, managmenet power for EEPROMs etc | 30 |
| I2C      | 3V3 LVCMOS | 26 (SDA), 27 (SCL) |
| LDVS_0    | LVDS, bi-directional | 2 (P), 3 (N) |
| LDVS_1    | LVDS, bi-directional | 5 (P), 6 (N) |
| LDVS_2    | LVDS, bi-directional | 8 (P), 9 (N) |
| LDVS_3    | LVDS, bi-directional | 11 (P), 12 (N) |
| LDVS_4    | LVDS, bi-directional | 14 (P), 15 (N) |
| LDVS_5    | LVDS, bi-directional | 17 (P), 18 (N) |
| LDVS_6    | LVDS, bi-directional | 20 (P), 21 (N) |
| LDVS_7    | LVDS, bi-directional | 23 (P), 24 (N) |


Extension modules connect to the carrier via ribbon cable connected to a 15x2 100 mil pin-header.

Each extension has an EEPROM on its I2C bus for identification.

Carriers should be powered using a reasonably clean +12V supply, such as a wall wart, and should include basic power line filters. Galvanic isolation is provided by the power supply where required. Power is supplied using standard 2.5mm barrel connectors. *CUI PJ-102BH* to be used on the carrier PCBs. NB *We should aim to keep the VHDCI carrier supply requirements the same as Kasli to avoid confusion/accidental damage. Currently VHDCI only supports +12V, so let's specify Kasli for +12V (not, say, +12V to +24V).*

# Protocol interface

Changing PHYs at runtime is limited. [issue #164](https://github.com/m-labs/sinara/issues/164)

It looks like we can plan to support two different (bitstream compile time) types of IO:

  * SERDES-TTL
  * TTL or SPI selectable at runtime.

Then, we could plan to support the following extension types (bitstream compile time):

  1. 8x SERDES-TTL
  2. 4x TTL/SPI + 4x SERDES-TTL
  3. 4x TTL/SPI + 4x TTL/SPI

Metlino would probably go with 8 EEM all 8x SERDES-TTL. Sayma may start with 4 EEM with 4x TTL/SPI + 4x SERDES-TTL each on the FMC-VHDCI to support e.g. Novogorny, Zotino, Mirni, and Urukut. Kasli may do 4 EEM with 8x SERDES-TTL and 4 EEM with 4x TTL/SPI + 4x SERDES-TTL.

# Mechanical

Extension boards are designed to mount either in a stand-alone enclosure, or in a 19'' rack.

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
