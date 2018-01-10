Thermostat is a planned 2-channel temperature controller EEM based on the Thorlabs [MTD415T](https://www.thorlabs.com/thorproduct.cfm?partnumber=MTD415T) (itself likely based on the [MAX8521/2](https://datasheets.maximintegrated.com/en/ds/MAX8520-MAX8521.pdf)), capable of driving 6W (±1.5A at 4V compliance) into a TEC or resistive heater.

- **Channel count**: 2
- **Control interface**: SPI over RJ45 (cs used to select between the two channels) or over an EEM connector. DIP switch selects between options.
- **Power**: +12V DC supplied either by a front-panel barrel connector or via the EEM connector.
- **Connectors**: Connects to 10k thermistor and peltier either via front-panel D-sub or via (internal) headers.
- **Power**: up to +-1.5A, 4V compliance

Thoughts:
- Each channel should have two sensor inputs: 1 for feedback and 1 for diagnostics
- Must be very robust (e.g. any combination of pins shorted together indefinitely without damage)
- Autotuning via an ARTIQ experiment