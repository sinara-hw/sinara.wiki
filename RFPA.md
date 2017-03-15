# RF Power Amplifier

An 8-channel RF power amplifier, designed for low power consumption in a high-density rack mount format. 

## Specification

- **Channel count**: 8
- **Form-factor**: 19 inch rack module, 2U (includes fans + DC power supply)
- **Power supply**: mains, 120V/240V, 50/60Hz
- **Total efficiency**: >35% at 1dB saturation from mains to RF
- **Bandwidth**: 40MHz to 500MHz
- **P1db**: 36dBm
- **Gain**: 40dB (flatness +-2dB max)
- **Cross-talk**: < -60dB (ideally <-80dB)
- **Features**: 
  - Monitoring of average forward and reverse power for each channel via ethernet
  - Overload + reverse power protection, implemented by shutting down channels when faults occur
  - Remote shutdown of each channel via ethernet

## Pre-existing alternatives

The table below presents a comparison between this design and some Mini-Circuits amplifiers. The ZHL-5W-1+ amplifier is probably the most commonly used for this purpose. 

|                           | This design      | ZHL-03-5WF+      | ZHL-5W-1+ |
| ------------------------- |:----------------:|:----------------:|:---------:|
| Bandwidth (MHz)           | 40-500           | 60-300           | 50-500    |
| Gain (dB)                 | 40               | 30               | 40        |
| P1dB (dBm)                | 36               | 36               | 37        |
| Channel cost (EUR ex VAT) | 750              | 544              | 1120      |
| Power per channel         | <12W (>35% eff.) | 67W (2.8A/24VDC) | 80W (3.3A/24VDC) |
| Open-circuit/overload protection | Yes | No | No |
| Remote monitoring | Yes (ethernet) | No | No |

Note that the Mini-Circuit amplifiers do not come with power supplies, heat sinks or rack mount kits.