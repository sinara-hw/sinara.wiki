# [Novogorny](Novogorny) to [Urukul](Urukul) servo controller

## Feedback controller

Provisional plans for using Novogorny as a low-bandwidth feedback controller, generally servoing a DDS amplitude over DRTIO.

There are no current plans to write custom gateware or firmware to accelerate the feedback loops. Instead, we will make use of DRTIO and do the maths on the core device or host PC, using one of the following schemes:

* integer math on the core device (run a couple dozen PI cycles in integer math every few experiments). Expect this to take TBD per loop (SPI ADC access TBD, DRTIO ADC read ~3us, PI maths ~1us, DRTIO DDS reprogram ~8us).
* maths on moninj from the host, completely without kernels.
* experiment kernels broadcasting measurements as datasets, running the PI loop on the host, and then the kernels applying the updates again.

## Amplitude servo

Initial thoughts, very much a WIP.

- Kasli connected to Novogorny and Urukul to provide as many RF channels as possible given the IDCs (inc backplane) and FPGA resources available. Any unused IDCs should be configured in a sensible arrangement of our "standard" configurations (SPI/TTL or SERDES).
- For each DDS, we have a fixed number (4 is plenty) of "profiles" on Kasli each with a user-programmed frequency, phase and amplitude as well as individual filter gains, set points and accumulators. 
- Active profile for each channel is set via DRTIO.
- DDSs are reprogrammed with settings from the active profile at a constant rate of ~1MSPS. Double buffer FTW/ASF/POW in gateware and round-robbing streaming them to the DDSs.
- DDS updates occur at deterministic times, but do not all need to occur at the same time. 
- Synchronous reset via DRTIO allow synchronisation of DDS update cycle with global RTIO clock.
- Precise timing resolution provided by RF switches (assume switches closed when switching active profile or updating the profile registers)
- ADCs sampled at same rate as DDS updates.
- **?** Throttling the ADC sampling to the DDS updates. ADC sequencer settings for that. Achievable update rate in that case. ADC clock from DRTIO?
- Deterministic ADC-sample to DDS-update delay is **not** required. The ADC inputs have a 2-pole low-pass filter at 250kHz to remove high-frequency signals, so small levels of timing jitter will not be a problem. Oversampling is not a requirement of this design.
- Tie the IIRs (filters, PI controllers) to the ADC inputs, then route their outputs to DDS amplitudes. If the crossbar fabric for the routing from IIRs to DDS is to costly then do fixed routing, with fixed EEM-IDC combinations.
- PI loop-filter (first order IIR) used to steer the programmed profile amplitude using ASF so that the ADC reaches the setpoint. Adjustable gains and set-points and individual accumulators (integrators) for each channel.
- The PI logic could be multi-cycle **and** time-shared for channels and profiles, exploiting the ~128 ratio of of PI logic clock (RTIO coarse) and sample clock per channel. Use BRAMS for coefficients, setpoints, and IIR state and a sequencer to drive everything.
- Individual accumulators + set point + filter coefficients (gains) for each profile and channel.
- Limited to ASF  [0, 1] -- no programmable limiters required, users can set the attenuators appropriately to do that. Some kind of "railed" indicator when limiters active.
- Non-real time "railed" indicator that alerts the user when the limits are reached. 
- Novogorny PGIA gain and attenuators not touched by servo
- Servo for active channel enabled when the RF switch is open. Fixed (?) delay between switch opening and servo activating to allow for photodiode settling etc.
- No modulation/demodulation or auto-lock (assuming this is for intensity servos, rather than cavity locks etc)
- One messy issue: the attenuators and PGIAs share SPI buses with the DDSs/ADCs. Have an override mode for that, which raises an error if any rf switch is open?
- RTIO readback of current ADC values, DDS ASFs. Not part of the basic servo proposal: when input DMA lands, use this to implement "scope" functionality for tuning gians.
- Moninj support?

Questions:

- Should we support POW, or can we ditch it to increase the update speed?
- Should we do FTW + ASF updates in a single transaction (IO_UPDATE), or have an IO_UPDATE for each (gap between IO_UPDATES set by FTW write time as ASF is shorter)? The latter allows a faster servo time (as the servo only updates the ASF), but makes changing profiles (requires FTW + ASF reprogramming) slightly slower.
