WIP...

High-speed, precision multi-channel DAC. Used for e.g. fast shuttling/splitting of ion chains.

Initial plan is to put the analog front-end (filters and amplifiers) on a separate board to the DACs. This board can be placed close to the load (ion trap). The DAC output will be a differential low-voltage (order 1V), probably directly from the output of the DAC. 

The motivation for this decision is that it's probably not a good idea to try to drive +-10V signals into a few meters of unterminated cabling capacitance -- power dissipation/drifts due to self-heating are likely to be a real problem if we do this! The main disadvantage of placing the AFE near the trap is likely to be the space and power consumed by the AFE (we don't want to dissipate too much power near our trap)...

AMC specification/thoughts:
- Maybe passive/just repeaters (route lines from BP to RTM directly)? Or, better to have a simple AMC with: FPGA, trigger SMA input (buffered, 5V tolerant, to protect FPGA); some SFPs; maybe an FMC?

RTM specification/thoughts:
- **DAC**: LTC-2000-16
- **Channel count**: 32
- **Front-end**: on separate mezzanine
- **External reference**: LTC6655 or similar low-drift reference
- **Clocking**: clock input options are: RF BP, front panel SMA, CDR clock (low phase noise LVDS mux to select). Low noise PLL, such as HMC830, to generate DAC clock.
- **Front end**: mounted as a mezzanine (with an optional receiver board).

RTM AFE mezzanine 1:
- **Use case**: to be used with a differential receiver board (see below).
- **Output**: differential driver to drive +-1V into 100ohm cable.
- **Filter**: basic anti-aliasing filter
- **Connector/cable**: Same HD68 pinout as Zotino. If cross-talk is an issue in standard SCSI cables, we can either buy custom cables with per-twisted-pair screening (or, plan B, switch to something like using a bundle of cat-7 cables).
- **Noise floor**: close to ~1.5nV/rtHz Johnson noise floor for 100Ohm system.

Differential receiver board:
- **Use case**: designed to be located as close to trap as possible
- **Output voltage range**: +-10V (ideally, +-20V)
- **Filter**: probably 3rd order (2 order active, 1 order passive). Note that each user will probably want different RC options
- **Output noise/drift*: should not degrade DAC noise/drift significantly
- **Load**: 10k in parallel with a few 10s of pf, single-ended
- **Output connector**: simple board-board connector, such as pin-header? (Each user will want to use a different connector). Or, should we pick a sensible connector here?
- **Slew-rate**: sufficient to drive FS sinusoids at 10MHz
- **Input**: HD68, with differential receiver.

AFE mezzanine 2:
- Basically, this will just be the differential receiver board, mounted as an AFE mezzanine on the RTM. i.e. amplifies and filters DAC signal, and produces a single-ended output. Probably still use an HD68 connector, and use CMCs to make it somewhat differential (e.g. as Zotino).

Notes:
- The specified stop band noise for Zotino is <5e-11 FS rms (<1nV/rtHz on +-10V). Noise for this DAC before filtering will be more like 1e-9 FS RMS (2nV/rtHz on +-1V). So, to get the same stop-band noise, we will need something like 30dB of filtering...