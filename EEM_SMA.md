# SMA DIO breakout extension

Extension module supplying 16 digital IOs via front-panel SMAs. This board connects to two Kasli extension headers.

The IOs are divided into two banks of 4, with per-bank ground isolation. The direction (input/output) and termination (high-Z/50R) is selectable on a per-channel basis via I2C or on-board switches. Outputs can supply 5V into 25Ohm, and can tolerate an indefinite short-circuit to ground.

Design files are located [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/Kasli/3U/PCB_3U_SMA).

![obraz](https://cloud.githubusercontent.com/assets/4325054/21063845/ffdacf98-be57-11e6-94d8-67db70c74e24.png)