Non-real time hardware projects planned for the future. The plan is to have these boards professionally designed, simulated, tested and documented, for example by WUT, and stocked by a supplier such as Creotech/Technosystem.

In most cases, these boards will be:
- Eurocard size
- Controlled via ethernet: RJ45 jack on front panel; microprocessor (same rust/smoltcp stack as IonPack?); simple, SCPI-like text-based interface
- Same power connector/power supply as Kasli (connector on front panel)
- Same EEPROM as EEMs for serial number, etc

# Temperature Controller

- Probably two channels
- Target 1mK stability in standard lab conditions (this will require a sensor front-end with extremely good RFI/CM rejection)
- Drive standard 10W Peltier or a power resistor
- Low EMI (so can be in same rack as EEMs, and so peltier driver/cabling doesn't radiate noise)
- Sensor probably a 10k thermistor
- Decent screened connectors for peltier + sensors such as D9 (not screw terminals!)
- Each channel should have two sensor inputs: 1 for feedback and 1 for diagnostics
- Must be very robust (e.g. any combination of pins shorted together indefinitely without damage)
- Firmware may support autotuning

# Temperature Logger

- Maybe combine with temperature controller board
- what kind of sensor: 10k thermistor? PT100? DS1820
- What accuracy/stability?
- 4+ inputs

# Laser diagnostics

- Port Oxford WaND to Kasli. (Old version here https://github.com/ljstephenson/wand/)
- Multi channel laser diagnostics 
- Multiple lasers connected via a multi-mode fiberised optical switch (switch controlled via ethernet by Kasli)
- Digitises Optical Spectrum Analyser outputs (OSA)
- Logs wavelength on wavemeter
- Simple feedback loops to lock laser to wavemeter
- Nice GUI
- Detect lasers starting to go multi-mode?

# Current Stabilisation Loop

- Version of Oxford high-current stabilisation loop, but do loop filter with DSP.
- Link to paper when published