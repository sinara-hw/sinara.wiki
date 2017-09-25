# Novo ADC extension

Multi-channel ADC, codenamed *Novo*. This is intended to be a medium-performance design, targeting slow feedback loops and data-logging applications. It will not aim for anything particularly ambitious in terms of noise/drift/speed/channel count; "cheap and simple" is the goal here.

Draft specification below, based on the discussion at [#153](../issues/153):
- **Current hardware revision**: Rev 1.1 (first prototype)
- **ADC**: [LTC2335-16](http://www.linear.com/docs/47653)
- **Channel-count**: 8-channel
- **Connectors**: insulated BNCs, front panel layout based on 3U_BNC module
- **Resolution**: 16-bit, with RMS noise and drift in a +-1K "typical lab environment" <~ a few LSB.
- **Sample rate**: >100kSPS for a single channel (aiming at 1 MSPS)
- **Input range**: several gain/range settings. Provisionally: +-100mV, +-1V, +-10V.
- **Front-end**: basic common-mode + differential-mode filters to minimise RFI issues in a lab environment. Filter cut-off chosen to avoid compromising ADC bandwidth too much. Suitable protection diodes (eg so 10V can be connected to the input when the board is not powered)
- **Grounding**: 10k between input grounds and circuit ground. Either keep grounds for all inputs isolated from each other (preferred) or tie input grounds together, and add suitable common mode chokes.
- **Input termination**: ...

Specification to add:
- Small-signal bandwidth
- Step response
- NSD/integrated noise with terminated inputs
- cross-talk

### Testing/Performance
- [rev1](../issues/226)

## Fast Novo

- **ADC**: [LTC2320-16](http://cds.linear.com/docs/en/datasheet/232016fb.pdf)

IDC1:
  * SCK-LVDS to ADC
  * unused
  * SDOA+- LVDS ADC
  * CNV+- LVDS ADC
  * SCK to PGIA-SR
  * MOSI to PGIA-SR
  * MISO from PGIA-SR
  * CS just PGIA-SR

IDC2:
  * CLKOUT+- LVDS (on a clock capable Kasli pin)
  * SDOB+- LVDS
  * SDOC+- LVDS
  * SDOC+- LVDS
  * unused
  * unused
  * unused
  * unused

We need to make sure that CLKOUT+- lands on a clock-capable pin on
Kasli/Sayma/Novo. Preferrably on all IDC connectors. Or at least every
second.

#  Tests and characterisation

Tests done using Novo Rev 1.1 prototype hardware. see [issue 226](https://github.com/m-labs/sinara/issues/226) for detail.

## Harmonics

- 200kHz ADC clock
- Input termination on
- Apply 25kHz signal
- Test with PGIA G=1
- Measure amplitude of second harmonic (50kHz) as a function of input signal level

Input level | Second harmonic 
--- | ---
0.1Vpp (-48dBFs) | -51dBc
1Vpp (-28dBFs) | -69dBc
10Vpp (-8dBFs) | -58.8dBc

# [Novo](Novo) to [Urukul](Urukul) servo

See [NovoUrukulServo](NovoUrukulServo).

![bare PCB](https://github.com/m-labs/sinara/blob/master/Drawings/3U%20ADC%20top.jpg)
![PCB with shields](https://user-images.githubusercontent.com/4325054/27971587-87c2d018-6353-11e7-93d5-d11cb0cf230c.jpg)