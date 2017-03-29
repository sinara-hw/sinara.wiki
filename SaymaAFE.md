# RF Front-end Mezzanines

Mezzanines providing analogue front-ends (AFEs) for the ADCs and DACs on Sayma. 

# Available AFEs

## Test/Template

Simple mezzanine designed for thermal and connectivity testing, and to serve as a template for other mezzanine designs.

To do: add image and description of functionality.

Design files are [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/PCB_mezzanine_analog_template), the schematic is [here](https://github.com/m-labs/sinara/blob/master/ARTIQ_ALTIUM/PCB_mezzanine_analog_template/AFE_mezzanine.PDF).

## Alaki

Alaki is a base-band input/output mezzanine. Design files are [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/PCB_mezzanine_analog_template), the schematic is [here](https://github.com/m-labs/sinara/blob/master/ARTIQ_ALTIUM/PCB_mezzanine_analog_template/AFE_mezzanine.PDF)

To do: add image

### Alaki RF outputs

- 
* 50MHz to 3.5GHz bandwidth
* ?dBm output power, provided by a low phase-noise ? pre-amp
* Fast RF switch, with real-time control
* 0 to 31.5dB digital step attenuator with 0.5dB steps 
* Isolated outputs to prevent ground loops

Input features:

* Supports both high-speed input directly coupled into a high-speed pre-amp, and low-frequency inputs using a variable-gain instrumentation amplifier (choice by component selection). Pull details from [#81](https://github.com/m-labs/sinara/issues/81)
* Instrumentation amp: gain, filters, etc.

## Nanoga

# Specification

# Mechanical

- Board size
- Mounting holes
- SMA locations and pns

* Connectors
* Signal levels etc