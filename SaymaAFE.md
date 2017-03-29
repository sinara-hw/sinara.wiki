# RF Front-end Mezzanines

Mezzanines providing analogue front-ends (AFEs) for the ADCs and DACs on Sayma. 

# Available AFEs

## Test/Template

Simple mezzanine designed for thermal and connectivity testing, and to serve as a template for other mezzanine designs.

To do: add image and description of functionality.

Design files are [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/PCB_mezzanine_analog_template), the schematic is [here](https://github.com/m-labs/sinara/blob/master/ARTIQ_ALTIUM/PCB_mezzanine_analog_allaki/Project%20Outputs%20for%20allaki_mezzanine/allaki_mezzanine.PDF).

## Allaki

Allaki is a base-band input/output mezzanine. Design files are [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/PCB_mezzanine_analog_allaki), the schematic is [here](https://github.com/m-labs/sinara/blob/master/ARTIQ_ALTIUM/PCB_mezzanine_analog_template/AFE_mezzanine.PDF)

To do: add image

### Outputs

Allaki provides two independent RF outputs, featuring:

- Bandwidth: 10MHz - 4GHz (upper frequency is limited by several different components)
- Max output power ?dBm (limited by ?).
- Output filters: either 3 Mini-Circuits FV1206 series filters, or a user-definable discrete 9-pole discrete-element filter using 0402 components.
- Low phase noise amplifier (Mini-Circuits ERA-4XSM+): 14.2dBm gain at 1GHz.
- Digitally controllable attenuator (HMC542BLP4E): 0dB to 31.dB in 0.5dB steps; controllable in real-time.
- Fast, high-isolation RF switch (HMC349LP4C): 67dB isolation at 1GHz; controllable in  with real-time control.
- Power detector (AD8363ACPZ) on switch "off" port for monitoring and power levelling.
- Output grounds can optionally be isolated to avoid ground loops by fitting capacitors and washers.

### Inputs

Allaki provides two independent inputs, each of which can be configured (component placement) as:

1. Direct feed to ADC via ADA4927-1 buffer for maximum bandwidth
2. Low-noise programmable gain instrumentation amplifier (AD8253) front-end
  - **Bandwidth**: DC-300kHz
  - **Input ranges**: ±0.1V, ±1V, ±10V
  - **Fully differential inputs**: 100k between each input signal and ground and the circuit ground
  - **Filters**: Common-mode and differential mode filtering of RF interference for optimum DC precision
  - **Input protection**: diodes between each input and the supply rails for maximum ruggedness

* Supports both high-speed input directly coupled into a high-speed pre-amp, and low-frequency inputs using a variable-gain instrumentation amplifier (choice by component selection). Pull details from [#81](https://github.com/m-labs/sinara/issues/81)
* Instrumentation amp: gain, filters, etc.

## Nanoga

Nanoga is an up-converting mezzanine, using analogue IQ mixers to mix the input and output RF signals with a LO supplied by Sayma.

### Outputs

Nanoga provides a single RF output, produced by mixing two DAC channels with a LO supplied by Sayma using an IQ mixer to provide 2.5GHz - 3.5GHz of bandwidth. Other than the addition of the IQ mixer, the output signal-chain is identical to Allaki's.

The LO provided by Sayma should be a 3V3 PECL square-wave.

### Inputs

Nanoga's two inputs feed the ports of an IQ mixer, which mixes them with the LO to , or in down-conversion mode. In down-conversion mode, the input signals are mixed with the LO using an IQ mixer to provide base-band IQ channels. These may then be fe
Nanoga's inputs can be configured (component placement) to act either in base-band mode, for which they are identical to Allaki inputs
Allaki provides two independent inputs, each of which can be configured (component placement) as:

    Inputs: space allowing we will have 3 paths, with resistor jumpers to select between
        2 x InAmps as Allaki
        2 x direct inputs to ADC as Allaki
        1 x demodulated input to ADC, using IQ mixer (no InAmp for this path)
    Otherwise, design as close to Allaki as possible
    Codename TBD

# General Specification

## Mechanical

- Board size
- Mounting holes
- SMA locations and pns
- Connectors

## Electrical
* Signal levels etc
