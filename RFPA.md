# RF Power Amplifier

A 10-channel RF power amplifier, designed for low-cost and low power consumption. _This project is currently at the "preliminary design discussions/seeking funding" stage._

## Preliminary specification

- **Form-factor**: 19 inch rack module, 2U-4U (inc low-noise fans)
- **Channel count**: 10
- **Power supply**: mains, 120V/240V, 50/60Hz
- **Total efficiency**: >30% at 1dB saturation
- **Bandwidth**: <=40MHz to >=400MHz
- **P1db**: 36dBm
- **Cross-talk**: < -60dB (ideally <-80dB)
- **Stability**: Stable/no damage with load VSWR of 10:1 (all phase angles). Ideally, tolerant of full reverse power.

Additional "wish-list" features:
- Per-channel monitoring of forward + reverse average power (via ethernet)
- Monitoring board temperature via ethernet (per-channel temperature monitoring probably overkill)