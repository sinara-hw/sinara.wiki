# Community contributed hardware

This page is a stub for community-developed hardware which might be of interest to others. These should be "production-level" designs, ie, boards you are happily using in your lab that have been vetted/tested. The end goal is for easy integration into the ARTIQ ecosystem, but it's understood existing designs won't be fully plug & play.

Depending on interest, @gkasprow and colleagues might adopt the design, tweak for improvements/ARTIQ integration, and coordinate purchasing.

General ideas for ARTIQ support, from discussion with @jordens and @sbourdeauducq:

  * expose test pads; method for self-test (ideally implemented in firmware?)
  * write and document firmware if needed
  * write ARTIQ drivers

## Hardware list and interest

(to judge potential popularity of a given design, vote for how many you might want to order)

Also, add your designs/descriptions below! Example, @jordens -- I remember you saying PTB(??) had a custom SRS shutter driver they might be willing to contribute?

|                                               | QUARTIQ | Freiburg | Oxford | ARL | NIST | Duke | JQI/NP | JQI/LogiQ |
|-----------------------------------------------|---------|----------|--------|-----|------|------| -------|  -------- | 
[HV Piezo Driver](#hv-piezo-driver)             |         |          |        |     |      |      |        |           |
[Diode current controller](#current-controller) |         |          |        |     |      |      |        |           |


## Detailed hardware descriptions

### HV piezo driver

CAD files: https://github.com/JQIamo/hv-piezo-driver

Paper: https://arxiv.org/abs/1609.03607

  * 0-250V output in present design, higher voltages with minor modification.
  * < 100uV RMS (1 Hz - 100kHz)
  * high-bandwidth unity gain analog input (+/- 10V about DC operating value, > 1MHz BW unloaded; 100kHz into 1uF load)
  * Low power; could easily adapt for several channels on single eurocard.

Existing design has onboard MCU which handles frontpanel interactions (pushbutton rotary encoder; SPDT switch; LCD display). I2C exposed on backplane.

Possible modifications for ARTIQ integration:

  * remove MCU and control DAC directly over SPI (AD5663R; 16bit) or swap for better DAC.
  * Add onboard fast DAC to drive analog modulation input
  * Add more channels
  * ...

[[PICTURE]]


### Current controller

Low-noise current controller for (low-power) laser diodes. This is an iteration of the Libbrecht-Hall design, via Dallan Durfee (https://arxiv.org/abs/0805.0015).

CAD files: https://github.com/jqiamo/current-controller/tree/v2-updates (branch needs to be rolled back into master)

* Current feed-forward from [piezo driver](#hv-piezo-driver)
* Existing MOSFET supports 0-180mA; modifications might be necessary depending on diode voltage. Overlapping footprints for higher current MOSFETS (untested, but on the list of things to do).
* digital control, i2c exposed on backplane, frontpanel control via encoder/switch/lcd
* ~ 10MHz analog modulation bandwidth summed onto output

Update notes:

* https://arxiv.org/abs/1604.00374 (reduce noise when operating near current rail)
* low-frequency 1/f noise from voltage reference temperature instability -> use different reference.

[[PICTURE]]
