# Eurocard Extension Modules

Eurocard Extension Modules (EEMs) provide a lower cost, simpler platform than uTCA for hardware that requires real-time control, but not the performance and complexity of the uTCA hardware. They fit within the standard 3U Eurocard format, so that all boards are 100mm wide and a maximum of 160mm deep. They are typically either 12HP ("wide") or 4HP ("narrow") wide. But since (and if) the interconnections are IDC ribbons, the width is flexible.

Extension modules connect to a carrier, such as [Kasli](Kasli) or the [VHDCI carrier](VHDCICarrier), which provides power and DRTIO PHYs. They are designed to be mounted either in stand-alone enclosures, or in a rack with a carrier, and connect to the carrier via ribbon cable.

A rack backplane using DIN 41612 connectors with 96 positions is planned to
enable easier assembly of racks (no IDC conenctor pulling/routing/plugging) and further options.

The design philosophy for extension modules is: _keep things as simple as possible_. So, don't aim for very high density on the board or front panel in designs; it's generally better to use multiple simple modules than a single overly complicated monster! Prefer low-density connectors (DB, SMA, BNC), over higher density alternatives like VHDCI, which need further breakout. Where possible, avoid fans and moving parts.

System mockups:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21064648/48c72d9c-be5c-11e6-8f8c-6f8e0ff250f1.png)
![obraz](https://cloud.githubusercontent.com/assets/4325054/21064680/738a649a-be5c-11e6-8420-a9e5e48165e5.png)

# Electrical interface

2x15 100mil pin header:

| Function | Comment    | Pin(s) |
| -------- | ---------- | ------ |
| GND      |            | 1, 4, 7, 10, 13, 16, 19, 22, 25 |
| +12V     | 500mA max  | 28, 29 |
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

Metlino would probably go with 8 EEM all 8x SERDES-TTL. Sayma may start with 4 EEM with 4x TTL/SPI + 4x SERDES-TTL each on the FMC-VHDCI to support e.g. Novogorny, Zotino, Mirny, and Urukul. Kasli may do 4 EEM with 8x SERDES-TTL and 4 EEM with 4x TTL/SPI + 4x SERDES-TTL.

A SPI Phy has the pin assignment: SCLK, MOSI, MISO, CS in that order.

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

# Backplane

 * [Backplane design discussion, issue #129](https://github.com/m-labs/sinara/issues/129)
 * [Second backplane discussion, issue #168](https://github.com/m-labs/sinara/issues/168)

The 96 position DIN 41612 connector from Kasli should be used to supply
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
