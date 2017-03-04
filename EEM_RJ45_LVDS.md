# RJ45 LVDS breakout extension

Extension module supplying 16 digital IOs via 4 front-panel RJ45 connectors. This board connects to up to two Kasli extension headers.

Each RJ45 supplies 4 3V3 LVCMOS DIOs. The direction (input/output) is individually selectable for each signal via I2C or on-board switches. Outputs are intended to drive 100Ohm loads (TODO comment on short-circuit protection), inputs are 100Ohm terminated. 

Design files are located [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/Kasli/3U/PCB_3U_SMA).

![obraz](https://cloud.githubusercontent.com/assets/4325054/21064550/ae72ab90-be5b-11e6-8713-9faafc6f8b40.png)