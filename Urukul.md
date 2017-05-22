#  Urukul DDS extension

Urukul is a low-cost 2 (?) channel DDS-based frequency synthesiser.

## Specification

* Like [Mirny Microwave Synthesiser](Mirny) (VCO/PLL-based) but with a DDS as the synthesizer (same RF signal chain minus the frequency double/tripler)
* For sub-Hz frequency resolution and controlled phase steps (no absolute phase control)
* External SMA reference frequency input.
* As many channels as reasonably possible on a 100x160mm Eurocard (i.e. two channels probably)
* DDS, e.g. [AD9912](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9912.pdf)

## Phase control

This will have deterministic phase control in the sense that phase jumps are well defined and deterministic.

There may be two non-deterministic features (if we can't get something like [this](https://ez.analog.com/docs/DOC-14472) to work): (a) the absolute phase and (b) the absolute timing of phase/frequency jumps (both w.r.t. to the reference clock/RTIO TSC/other DDS channels) will non-deterministic across power cycles. For the AD9912 there are four different possible values.

## Amplitude servo

Initial thoughts, very much a WIP.

- 1xKasli, connected to 1xNovogorny + 2xUrukul to give 8 channels from ?IDCs
- For each DDS, we have a fixed number of "profiles" -- collections of registers on Kasli --, each with a user-programmed frequency, phase and amplitude. The amplitude is scaled by the servo output to generate a DDS ASF. Active profile for each channel is set via DRTIO. 4 profiles is more than enough.
- DDSs are reprogrammed with settings from the active profile at a constant rate of ~1MSPS
- Synchronous reset via DRTIO allow synchronisation of DDS update cycle with global RTIO clock.
- Precise timing resolution provided by RF switches (assume switches closed when switching active profile or updating the profile registers)
- ADCs sampled at same rate as DDS updates.
- We could have a switch network to route between ADCs and servo inputs, but I think I'd be happy with a fixed routing.
- PI loop-filter used to rescale the programmed profile amplitude to generate an ASF. Adjustable gains and set-points and invididual accumulators for each channel.
- Limited to ASF  [0, 1] -- no programmable limiters required, users can set the attenuators appropriately to do that. Some kind of "railed" indicator when limiters active.
- Novogorny PGIA gain and attenuators not touched by servo
- Servo for active channel enabled when the RF switch is open. Fixed (?) delay between switch opening and servo activating to allow for photodiode settling etc.
- No modulation/demodulation or auto-lock (assuming this is for intensity servos, rather than cavity locks etc)
- One messy issue: the attenuators and PGIAs share SPI buses with the DDSs/ADCs. Have an override mode for that, which raises an error if any rf switch is open?
