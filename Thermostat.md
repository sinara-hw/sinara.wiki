Thermostat is a planned temperature controller EEM capable of driving both thermoelectric chillers (TECs) and resistive heaters. It will be based on a [MTD415T](https://www.thorlabs.com/thorproduct.cfm?partnumber=MTD415T).

- **Channel count**: 2
- **Control interface**: SPI over RJ45 (cs used to select between the two channels) or over an EEM connector. DIP switch selects between options.
- **Power**: +12V DC supplied either by a front-panel barrel connector or via the EEM connector.
- **Connectors**: Connects to 10k thermistor and peltier either via front-panel D-sub or via (internal) headers.
- **Power**: up to +-1.5A, 4V compliance

Thoughts:
- Each channel should have two sensor inputs: 1 for feedback and 1 for diagnostics
- Must be very robust (e.g. any combination of pins shorted together indefinitely without damage)
- Autotuning via an ARTIQ experiment