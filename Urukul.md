#  Urukul DDS extension

Urukul is a low-cost 2 (?) channel DDS-based frequency synthesiser.

## Specification

* Like [Mirny](Mirny Microwave Synthesiser) (VCO/PLL-based) but with a DDS as the synthesizer (same RF signal chain minus the frequency double/tripler)
* For sub-Hz frequency resolution and controlled phase steps (no absolute phase control)
* External SMA reference frequency input.
* As many channels as reasonably possible on a 100x160mm Eurocard (i.e. two channels probably)
* DDS, e.g. [AD9912](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9912.pdf)

## Phase control

This will have deterministic phase control in the sense that phase jumps are well defined and deterministic.

There may be two non-deterministic features (if we can't get something like [this](https://ez.analog.com/docs/DOC-14472) to work): (a) ahe absolute phase and (b) the absolute timing of phase/frequency jumps (both w.r.t. to the reference clock/RTIO time/other DDS channels) will non-deterministic accross power cycles. For the AD9912 there are four different possible values.
