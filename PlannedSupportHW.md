Non-real time hardware projects planned for the future.

In most cases, these boards will be:
- Eurocard size
- Controlled via ethernet: RJ45 jack on front panel; microprocessor (same rust/smoltcp stack as IonPack?); simple, SCPI-like text-based interface
- Same power connector/power supply as Kasli (connector on front panel)
- Same EEPROM as EEMs for serial number, etc

# Temperature Controller

- Probably two channels
- Target 1mK stability in standard lab conditions (this will require a sensor front-end with extremely good RFI/CM rejection)
- Drive standard 10W Peltier or a power resistor
- Low EMI (so can be in same rack as EEMs)
- Sensor probably a 10k thermistor
- Decent screened connectors for peltier + sensors such as D9 (not screw terminals!)

# Temperature Logger

# Laser diagnostics

# Current Stabilisation Loop