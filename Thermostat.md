Thermostat is a planned 2-channel temperature controller EEM based on the Thorlabs [MTD415T](https://www.thorlabs.com/thorproduct.cfm?partnumber=MTD415T) (itself likely based on the [MAX8521/2](https://datasheets.maximintegrated.com/en/ds/MAX8520-MAX8521.pdf)), capable of driving 6W into a TEC or resistive heater.

# Overview
- **Channel count**: 2
- **Sensor**: 10k NTC thermistor
- **Load (heater/TEC) drive**: up to 6W (+-1.5A with 4V compliance, 2.66 Ohm load for optimal performance)
- **Output connectors**: Sensor and load connect via either a D9 connectors (1 connector per channel) on the front panel or via internal 100mil pin-header.
- **Programming interface**: UART (1 per channel) accessible via either an RJ45 connector on the front panel or via an internal EEM connector. DIP switch to select between options?
- **Power supply**: +12V DC supplied either by a front-panel barrel connector or via EEM connector.
