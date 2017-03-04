# Bolshaya Extension Module Backplane

The Bolshaya backplane is primarily intended for EEMs that require clock distribution, such as the [Urukul](Urukul) DDS, or high data-rate connections to the carrier. It is not a general purpose replacement of the IDCs for EEMs requiring dedicated LVDS links, such as the [BNC digital IO breakout](EEM_BNC).

## Features

* MLVDS bus with 16 data lines + 1 select line, distributed to all rack slots
* SPI over LVDS is the preferred protocol
* Power distiribtuion compatible with VME backplanes?
* Potential rack targets [small](http://schroff.pentair.com/en/schroff/Ratiopac-PRO/3074457345616862510) or 
[large 19 inch](http://schroff.pentair.com/en/schroff/Products/3074457345616862554)
* DIN 41612 C, 96 position connector


##  Carrier pin allocation

Note that the 12V powers the carrier from the backplane and the 3.3V powers the backplane from the carrier.

##  Extension pin allocation (the same for each slot)
96 [available] = 16 [lvds IO] + 2 [I2C] + 2 [lvds clock] + 1 [3.3V management power] + 2 [12V extension power] + 73 [GND]
