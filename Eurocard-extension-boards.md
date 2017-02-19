# Overview

Eurocard extension modules provide a lower-cost, simpler platform than uTCA for hardware that requires real-time control, but does not need the performance provided by uTCA. In particular, DDSs and other data converters on extension modules generally _do not_ offer deterministic phase control due to the complexity of the required hardware (TTLs are real-time though!).

Extension modules connect to a carrier, such as [Kasli](Kasli) or the [VHDCI carrier](VHDCI carrier), which provides power and DRTIO. They are designed to be mounted either in stand-alone enclosures, or in a rack with a carrier. When operated stand-alone, they connect to the carrier via ribbon cable. When mounted in a rack, extension modules can optionally connect to a backplane. More details about the extension module standard can be found [here](Extension modules).

System mockups:
![obraz](https://cloud.githubusercontent.com/assets/4325054/21063771/b011c2aa-be57-11e6-86c1-e225ac9ae2b8.png)
![obraz](https://cloud.githubusercontent.com/assets/4325054/21064648/48c72d9c-be5c-11e6-8f8c-6f8e0ff250f1.png)
![obraz](https://cloud.githubusercontent.com/assets/4325054/21064680/738a649a-be5c-11e6-8420-a9e5e48165e5.png)
# Electrical interface

Extension modules can connect to the carrier in two ways: ribbon cable connected to a 100 mil pin-header, or via a suitable backplane.

## Headers

* 15x2 polarized box headers, 2.54mm pitch 
* 8x LVDS differential pairs (bidir, 1.8V)
* I2C (LVCMOS, 3.3V)
* GND (9 conductors)
* +12V power (2 conductors)
* +3.3V, 20mA management power - for EEPROM and other I2C management devices
* Each extension has an EEPROM on its I2C bus for identification.

## Backplane

See [_Bolshaya_](Bolshaya backplane) for information about extension module backplane connectivity.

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