# Novogorny ADC extension

Multi-channel ADC, codenamed *Novogorny*. This is intended to be a medium-performance design, targeting slow feedback loops and data-logging applications. It will not aim for anything particularly ambitious in terms of noise/drift/speed/channel count; "cheap and simple" is the goal here.

Specification below, based on the discussion at [#153](../issues/153):
- **Channel-count**: 8
- **Connectors**: insulated BNCs, front panel based on 3U_BNC module
- **Resoultion**: 16-bit, with RMS noise and drift in a +-1K "typical lab environment" <~ a few LSB.
- **Sample rate**: >100kSPS for a single channel (1MSPS would be nice)
- **Input range**: several gain/range settings. Provisionally: +-100mV, +-1V, +-10V.
- **Front-end**: basic common-mode + differential-mode filters to minimise RFI issues in a lab environment. Filter cut-off chosen to avoid compromising ADC bandwidth too much. Suitable protection diodes (eg so 10V can be connected to the input when the board is not powered)
- **Grounding**: 10k between input grounds and circuit ground. Either keep grounds for all inputs isolated from each other (preferred) or tie input grounds together, and add suitable common mode chokes.
- **Input termination**: 10k to input grounds. This is a low speed board, so 50R termination not required.

## Feedback controller

Provisional plans for using Novogorny as a low-bandwidth feedback controller, generally servoing a DDS amplitude over DRTIO.

There are no current plans to write custom gateware or firmware to accelerate the feedback loops. Instead, we will make use of DRTIO and do the maths on the core device or host PC, using one of the following schemes:

* integer math on the core device (run a couple dozen PI cycles in integer math every few experiments). Expect this to take TBD per loop (SPI ADC access TBD, DRTIO ADC read ~3us, PI maths ~1us, DRTIO DDS reprogram ~8us, DDS access TBD).
* maths on moninj from the host, completely without kernels.
* experiment kernels broadcasting measurements as datasets, running the PI loop on the host, and then the kernels applying the updates again.

## Notes

* We could consider using something like a [ADAS3022](http://www.analog.com/en/products/analog-to-digital-converters/ad-converters/adas3022.html#product-overview) for this design. Alternatively, we could just use a standard multi-channel ADC and provide a variable-gain InAmp front end, such as the one used in Kasli. This needs some thought during the design stage...