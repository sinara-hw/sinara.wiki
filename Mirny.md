# Mirny microwave synthesiser extension

Mirny is a low-cost PLL/VCO-based microwave frequency synthesiser, designed for non-critical applications such as driving AOMs/EOMs.

## Specification

* four channels per board if possible, two otherwise.
* No requirement for deterministic phase control or <kHz resolution.
* Pack four outputs onto a Kasli extension card.
* To be used with external power amp if required.
* SPI plus a couple TTL/CS for attenuators/RF switches.
* Synthesizer ~40 MHz to ~4 GHz: e.g. [ADF4351](http://www.analog.com/media/en/technical-documentation/data-sheets/ADF4351.pdf) (like the [SynthNV](https://windfreaktech.com/product/rf-signal-generator-and-power-detector/)) or [HMC833](http://www.analog.com/media/en/technical-documentation/data-sheets/hmc833.pdf) (apparently a convenient superset of the ADF4351).
* Frequency reference from internal Quartz.
* Include the usual chain of (similar to Sayma AFE Allaki digital output):
  * user-mountable filters
  * pre-amp
  * attenuators
  * rf switch
  * maybe: user-mountable frequency doubler (to 8/12 GHz) or tripler/quadrupler (to 16/18 GHz)
