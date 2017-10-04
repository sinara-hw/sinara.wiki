Novo is an 8-channel, 16-bit ADC EEM with an update rate of up to 1.5MSPS on all channels simultaneously. It has low-noise differential front-end with a digitally programmable gain of 1, 10, 100 or 1000. 

Design files are [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/Kasli/3U/PCB_3U_DAC) ([direct link to schematics](https://github.com/m-labs/sinara/blob/master/ARTIQ_ALTIUM/Kasli/3U/PCB_3U_DAC/3U_DAC.PDF)). Artiq docs/drivers link will be added once they are written!

**Note that this page describes the forthcoming Novo v2.0, rather than the current (soon-to-be-obsolete) v1.0.**

## Modes of operation

Novo can either be operated in *basic* mode as a standard SPI EEM using a single [EEM connector](EEM#eem-connectors) (EEM0), or in *fast* mode via a source-synchronous LVDS interface and 2 [EEM connectors](EEM#eem-connectors) (EEM0-EEM1).

In *basic* mode, ADCs must be read out sequentially in increasing order. The maximum SPI clock is limited by the round-trip delay in the cabling used to connect Novo to the master. With a 20 MHz SPI read clock (25ns round trip plus setup), we get one sample one each channel per 6.9us (30ns tCONVH + 450ns tCONV + 8 channels * 16 bits * 50ns).

*Fast* mode allows all ADC channels to be read out simultaneously at 1.5MSPS via a source-synchronous interface. This is used in the Kasli-Novo-Urukul "[NU](NovoUrukulServo)" laser intensity servo.

## Overview

Designed to be used with [NovoUrukulServo](NovoUrukulServo).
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

Tests performed using Novo Rev 1.1 prototype hardware. See [issue 226](https://github.com/m-labs/sinara/issues/226) for further details. Further tests will be done on the Rev 2 hardware.

Unless stated otherwise, all measurements use:
- 200kHz ADC clock
- Input termination ON (50Ohm termination for signal, input ground shorted to circuit ground)
- Programmable-gain instrumentation amplifier (PGIA) gain of 1

## Bandwidth

- Drive an input (termination off) from a signal generator.
- Scan the signal frequency to measure the -6dB frequency on the ADC.
- The sample rate was 125kSPS, so the signal frequency was above the Nyquist frequency for most gain settings.

### Small-signal bandwidth
- Signal was nominally -28dBFS=1Vpp/G (there was a slight error due to the ADC reference gain being incorrect in this hardware revision).

Gain | Small-signal BW (kHz)
---  | --- 
1 |  206
10 | 207
100 | 195
1000 | 87

### Large-signal bandwidth

- We made the following measurements, which confirm that the large-signal bandwidth is the same as the small-signal bandwidth to within the measurement accuracy for gains of 1 and 10.
  - G=10, 1Vpp=-8.1dBFS: 213kHz
  - G=10, 2Vpp=-1.2dBFS: 212kHz
  - G=1, 10Vpp=-8.1dBFS: 214kHz

## Large-signal settling time

- This measurement is still "to do"; we didn't end up measuring the settling time, as we didn't have a sufficiently fast-settling voltage source to hand.
- Apply 1kHz, 50% duty-cycle square-wave to input
- Measure settling time as a function of input signal level

### G=1
Input level | to 0.1% (us) | to 1 LSB (us)
---|---|---
22mVpp | ? | ?
220mVpp | |
2.2mVpp | | 
10Vpp | | 

### G=1000
...

## Noise floor

- Sample rate for this measurement was 200kHz, measurement bin width was 3Hz (65k samples)
- We measured the noise spectrum both for a terminated input (0V input) and (using batteries as a low-noise voltage source) for signals close to full-scale. No significant difference observed between the two cases. Data below are all for terminated (0V) inputs.
- No spurs seen above the noise floor at any frequency (e.g. no SMPS spurs seen)
- Noise spectrum is white once DC offset was subtracted
- Measure noise floor as a function of gain

gain | LSB RMS | µV RMS | nV/rtHz
--- | --- | --- | ---
  1 | 0.3 | 105.0 | 234.7
 10 | 0.4 | 14.3 | 32.1
100 | 1.7 | 6.4 | 14.4
1000 | 9.7 | 3.7 | 8.3

## Channel-channel cross-talk

DC cross-talk measurement:
- Input A: apply +-17V DC, termination off. NB this voltage is clipped by the protection diodes, but was chosen to really stress-test the design.
- Input B: termination on measure signal level
- With input B G=1, voltage applied to input A makes <1LSB change in level measured at input B. DC cross-talk is thus <96dB.
- **To do**: re-measure DC cross-talk at G=1k

AC cross-talk measurement:
- Gain was the same on all channels.
- Apply 50kHz, 10Vpp (-8.8dBFS) signal to one channel. NB this saturates the PGIA for G>1!
- Measure signal on the adjacent channel as a function of PGIA gain
- Termination is on for the driven channel, but off for all other channels
- Note that the lack of dependence of the cross-talk on PGIA gain suggests that the cross-talk is dominated by pickup before the PGIA -- most-likely in the BNC connector.
Gain | Measured signal (dBFS) | Cross-talk (dBc)
---|---|---
1 | -87 | -79.2
10 |  -67 | -78.2
100 | -46 | -77.2
1000 | -29 | -81.2
 
- With the termination on for all channels, we find:

Gain | Measured signal (dBFS) | Cross-talk (dBc)
---|---|---
1 | <-130 | <-121
10 |  -111.5 | -123
100 | -93.7 | -124.9
1000 | -72.2 | -123.4

## Common-mode rejection ratio (CMMR)

- Short input ground and signal together for one channel
- Apply sinewave to input signal/ground
- Measure the signal level seen by the ADC

### G=1, signal ~2Vpp  (-22dBFS)

Freq [kHz] | measured signal level [dBFS] | CMRR (dB)
---   | --- | ---
0.01 | <-120 | >-98
0.1 | < -120 | >-98
1 | <-120 | >-98
10 | -109 | - 87
100 | -87 | -55
1000 | -105 | -83
10000 | -108 | -85

### G=100, signal ~2Vpp  (+18dBFS)

Freq [kHz] | measured signal level [dBFS]  | CMRR (dB)
---   | --- | ---
0.01 | <-110 |  >-118 | 
0.1 |-98 | -116
1 | -88 | - 106
10 | -70 | - 88
100 | -50 | - 68
1000 | -80 | - 98
10000 | <-100 | >-118

## Harmonics

- 25kHz signal applied to input
- measure the level of the second harmonic (50kHz) and third harmonic (75kHz) as a function of input signal level.

Input level | Second harmonic | Third harmonic
--- | --- | ---
0.1Vpp (-48dBFs) | -51dBc | 
1Vpp (-28dBFs) | -69dBc | 
10Vpp (-8dBFs) | -58.8dBc |

![bare PCB](https://github.com/m-labs/sinara/blob/master/Drawings/3U%20ADC%20top.jpg)
![PCB with shields](https://user-images.githubusercontent.com/4325054/27971587-87c2d018-6353-11e7-93d5-d11cb0cf230c.jpg)