User-developed hardware which might be of interest to others, but which was not (and will not be in the near future) professionally designed/tested/documented.

These should be "production-level" designs, ie, boards you are happily using in your lab that have been well tested and documented. 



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
