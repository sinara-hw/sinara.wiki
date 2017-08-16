WPI...

High-speed, precision multi-channel DAC. Used for e.g. fast shuttling/splitting of ion chains.

Initial plan is to put the analog front-end (filters and amplifiers) on a separate board to the DACs. This board can be placed close to the load (ion trap). The DAC output will be a differential low-voltage (order 1V), probably directly from the output of the DAC. 

The motivation for this decision is that it's probably not a good idea to try to drive +-10V signals into a few meters of unterminated cabling capacitance -- power dissipation/drifts due to self-heating are likely to be a real problem if we do this! The main disadvantage of placing the AFE near the trap is likely to be the space and power consumed by the AFE (we don't want to dissipate too much power near our trap)...

DAC board specification/thoughts:
- **Form-factor**: Ideally, an AMC. Maybe an AMC + RTM if necessary.
- **Output**: something like +-10mA FS differential current output into 100Ohm load (~+-1V)?
- **Connector/cable**: Same HD68 pinout as Zotino. If cross-talk is an issue in standard SCSI cables, we can either buy custom cables with per-twisted-pair screening, or switch to something like using a bundle of cat-7 cables.
- **Noise floor**: close to ~1.5nV/rtHz Johnson noise floor for 100Ohm system.
- **Analog BW** >1MHz (>5MSPS, ideally more like 50MSPS)
- **Low-frequency noise/drift** - <10ppm rms (as Zotino)

We'll design a receiver board as well. Specification/thoughts:
- **Input**: 100Ohm differential receiver
- **Output connector**: pin header for board-to-board connection?
- **Gain**: up to +-10V outputs
- **Filter**: order tbd. 1nV/rtHz output in stop band for +-10V outputs. Example: 1MHz pass band, 1nV/rtHz by 4MHz.

Note that the noise floor for this will be roughly an order of magnitude worse than Zotino (~15nV/rtHz when amplified to give +-10V outputs). Thus, users will need to provide a front-end differential receiver board with high-order filters. This board should also be designed as part of this project. However, probably each user will want different population options for their particular cut-off frequency.