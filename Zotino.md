Zotino is a  32-channel, 16-bit DAC EEM with an update rate of 1MSPS (divided between the channels). It was designed for low noise and good stability.

Design files are [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/Kasli/3U/PCB_3U_DAC) ([direct link to schematics](https://github.com/m-labs/sinara/blob/master/ARTIQ_ALTIUM/Kasli/3U/PCB_3U_DAC/3U_DAC.PDF)). Artiq docs/drivers link will be added once they are written!

![Zotino DAC PCB](https://github.com/m-labs/sinara/blob/master/Drawings/3U%20DAC%20photo%20top.jpg)

## Overview

- **Current hardware revision**: Rev 1.1 (first prototype)
- **Cost**: €500 (estimate)
- **Width**: 4HP
- **Channel count**: 32
- **Resolution**: 16-bit
- **Update rate**: 1MSPS, which may be divided arbitrarily between the channels
- **Analogue bandwidth**: 3rd-order Butterworth response with 75kHz cut-off; **?V/s slew-rate**
- **Output voltage**: ±10V
- **Output impedance**: 470Ohm in parallel with 2.2nF
- **DAC**: [AD5372BCPZ](https://www.analog.com/media/en/technical-documentation/data-sheets/AD5372_5373.pdf)
- **EEM connectors**: power and digital communication supplied by a single EEM connector.
- **Power consumption**: 3W without load, 8.7W with max load on all channels.

## Measurements and simulations

Temperature stability:
To do, but include self-heating. Worst-case OpAmp self-heating is about 25C. At 0.2ppm/C, this is 4ppm, which is fine!

**WIP -- will complete when measurements are made! **
- noise data...
- Add image of transfer function from schematics
- Add image of noise spectrum
- Add images of any measurements
