WIP...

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
- **Clock**: use recovered DRTIO clock by default. Additional SMA for front-panel clock input (e.g. non-ARTIQ use)
- **Misc**: SFPs for DRTIO inputs when run "stand alone"; front-panel SMA input/output for e.g. use as a trigger line (this should be buffered to protect the FPGA).

AFE board specification/thoughts:
- **Input**: 100Ohm differential receiver
- **Output connector**: pin header for board-to-board connection?
- **Gain**: up to +-10V outputs
- **Filter**: tbd 3rd/4th order (2-pole active, followed by single-pole RC?)? It's likely that each user will need a different pass/stop band. Default configuration could be something like 1.5MHz 3dB bandwidth, -30dB by 3MHz.
- **Load**: 10k in parallel with 10s of pF?
- **Slew-rate**: not slew-rate limited for FS sinusoid at 1MHz?
- **Drifts/low-frequency noise**: <10ppm rms (n.b. this should include self-heating type effects)

Notes:
- The specified stop band noise for Zotino is <5e-11 FS rms (<1nV/rtHz on +-10V). Noise for this DAC before filtering will be more like 1e-9 FS RMS (2nV/rtHz on +-1V). So, to get the same stop-band noise, we will need something like 30dB of filtering...