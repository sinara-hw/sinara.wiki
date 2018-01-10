Thermostat is a planned 2-channel temperature controller EEM based on the Thorlabs [MTD415T](https://www.thorlabs.com/thorproduct.cfm?partnumber=MTD415T) (itself likely based on the [MAX8521/2](https://datasheets.maximintegrated.com/en/ds/MAX8520-MAX8521.pdf)), capable of driving 6W (±1.5A at 4V compliance) into a TEC or resistive heater.

# Overview
- **Channel count**: 2
- **Sensor**: 10k NTC thermistor.
- **Output (heater/TEC) drive**: up to +-1.5A with 4V compliance (2.66 Ohm load for optimal performance)
- **Connectors**: Connects to 10k thermistor and peltier either via front-panel D-sub or via (internal) headers.
- **Programming interface**: UART accessible via either an RJ45 connector on the front panel or via an internal EEM connector. DIP switch to select between options?
- **Power supply**: +12V DC supplied either by a front-panel barrel connector or via EEM connector.
