# BOlshaya Extension Module Backplane

To do: update from issue tracker... 

Bolysha is a backplane for ? racks. It allows up to 4 extension modules to a connect to a carrier without requiring ribbon cables.  It also allows for clock distribution without using the front panel SMA connectors and a separate fan-out device.

# Specification

* Star topology 
* Potential rack targets [small](http://schroff.pentair.com/en/schroff/Ratiopac-PRO/3074457345616862510) or 
[large 19 inch](http://schroff.pentair.com/en/schroff/Products/3074457345616862554)
* DIN 41612 C, 96 position connector
* 12V locking barrel connector?

# Carrier pin allocation
96 [available] = 4 [extensions]*(16 [lvds IO] + 2 [I2C] + 2 [lvds clock]) + 1 [3.3V management power] + 2 [12V carrier power] + 13 [GND]

Note that the 12V powers the carrier from the backplane and the 3.3V powers the backplane from the carrier.

# Extension pin allocation (the same for each slot)
96 [available] = 16 [lvds IO] + 2 [I2C] + 2 [lvds clock] + 1 [3.3V management power] + 2 [12V extension power] + 73 [GND]

