WPI...

High-speed, precision multi-channel DAC. Used for e.g. fast shuttling/separation of ion chains.

Specification/thoughts:
- **Form-factor**: Ideally, an AMC. Maybe an AMC + RTM if necessary.
- **Output**: something like +-10mA FS differential current output into 100Ohm load (~+-1V)?
- **Noise floor**: close to ~1.5nV/rtHz Johnson noise floor for 100Ohm system.
- **Analog BW** >1MHz (>5MSPS, ideally more like 50MSPS)
- **Low-frequency noise/drift** - <10ppm rms (as Zotino)

Note that the noise floor for this will be roughly an order of magnitude worse than Zotino (~15nV/rtHz when amplified to give +-10V outputs). Thus, users will need to provide a front-end differential receiver board with high-order filters. This board should also be designed as part of this project. However, probably each user will want different population options for their particular cut-off frequency.