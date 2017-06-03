# [Novogorny](Novogorny) to [Urukul](Urukul) servo controller

Provisional plans for using Novogorny as a low-bandwidth (up to 100 kHz loop bandwidth) feedback controller, generally servoing a Urukul DDS amplitude.

This wiring could allow (with 12 EEM IDC slots, 8 on Kasli and 4 on the backplane) a fast 16 DDS channel setup:

* 1 x Kasli
* 2 x Novogorny
* 4 x Urukul
* 2 x other EEM, such as BNC or Zotino


## Simple approach: software

The first iteration will use the standard EEM PHYs, i.e. TTL and simple SPI. The
interface will be native, i.e. no multi-line SPI, standard SPI read-back.

There would be no need to write custom gateware or firmware to accelerate the feedback loops. Instead, we will make use of DRTIO and do the maths on the core device or host PC, using one of the following schemes:

1. integer math on the core device (run a couple dozen PI cycles in integer math every few experiments). Expect this to take TBD per loop (SPI ADC access TBD, DRTIO ADC read ~3us, PI maths ~1us, DRTIO DDS reprogram ~8us).
2. maths on moninj from the host, completely without kernels.
3. experiment kernels broadcasting measurements as datasets, running the PI loop on the host, and then the kernels applying the updates again.

## Advanced approach: gateware

### Goal and scope

- Kasli connected to Novogorny and Urukul to provide as many RF channels as possible given the IDCs (inc backplane) and FPGA resources available. Any unused IDCs should be configured in a sensible arrangement of our "standard" configurations (SPI/TTL or SERDES).
- This wiring could allow (with 12 EEM IDC slots, 8 on Kasli and 4 on the backplane) a fast 16 DDS channel setup:
  * 1 x Kasli
  * 2 x Novogorny
  * 4 x Urukul
  * 2 x other EEM, such as BNC or Zotino
- There will be cusstim gateware optimized for maximum data rate out of
  Novogorny (8 channel synchronous sampling, source-synchronous data clock) and maximum update rate into Urukul (the (b) configuration with two
  IDC and quad-SPI)

### Profiles

- For each ADC-DDS channel, we have a fixed number (4 is plenty) of "profiles" on Kasli each with a user-programmed frequency, phase and amplitude as well as individual filter gains, set points and accumulators. 
- Active profile for each channel is set via DRTIO.

### DDS (Urukul)

- DDSs are reprogrammed with settings from the active profile at a constant rate of ~1MSPS. Double buffer FTW+ASF(+POW) in gateware and round-robbing streaming them to the DDSs.
- This restricts the configuration and usage of the DDS to fixed profile pins (single DDS register profile), no OSK (?), fixed IO_UPDATE schedule, no DDS accu clear, "relative phase offset mode", no DRG (?), no DDS RAM (?)...
- DDS updates occur at deterministic times, but do not all need to occur at the same time. 
- Synchronous reset via DRTIO allow synchronisation of DDS update cycle with global RTIO clock.
- Precise timing resolution provided by RF switches (assume switches closed when switching active profile or updating the profile registers)
- Should we support POW, or can we ditch it to increase the update speed?
  - **AD9910 packages FTW/POW/ASF in one 64 bit profile register, need to update all three**
- Should we do FTW + ASF updates in a single transaction (IO_UPDATE), or have an IO_UPDATE for each (gap between IO_UPDATES set by FTW write time as ASF is shorter)? The latter allows a faster servo time (as the servo only updates the ASF), but makes changing profiles (requires FTW + ASF reprogramming) slightly slower.
  - **AD9910 packages FTW/POW/ASF in one 64 bit profile register, need to update all three**
- Estimate update interval for QSPI and 125 MHz RTIO coarse:
  `16 ns*(8 instruction + 64 FTW/POW/ASF) = 1.168 µs` plus some overhead.


### ADC (Novogorny)

- ADCs sampled at same rate as DDS updates.
- Throttle the ADC sampling to the DDS updates.
- Deterministic ADC-sample to DDS-update delay should be possible. It is **not** required. The ADC inputs have a 2-pole low-pass filter at 250kHz to remove high-frequency signals, so small levels of timing jitter will not be a problem as long as they are (much) less than the loop bandwidth.
- Oversampling is not a requirement of this design.
- Novogorny PGIA gain and attenuators not touched by servo

### Filter

- PI loop-filter (first order IIR) used to steer the programmed profile amplitude using ASF so that the ADC reaches the setpoint.
- Python support to generate IIR coefficients from PI "physicist parameters".
- Tie the IIRs to the DDS amplitude channels, then route the ADC matrix to their inputs. If the crossbar fabric for the routing from ADCs to the IIRs/DDSs is to costly then do fixed routing, with fixed EEM-IDC and ADC:IIR:DDS assignment.
- Support multiple DDS channels sharing the same ADC input.
- Adjustable gains and set-points and independent accumulators (integrators) for each channel and each profile.
- Anti-wind-up functionality (don't integrate further when output railed).
- Saturating behavior, no integer overflows/wrap-arounds.
- Limited to ASF [0, 1] -- no programmable limiters required, users can set the attenuators appropriately to do that.
- Non-real time "railed" indicator that alerts the user when a limit is reached.
- Smart linkage of Urukul RF switches and IIR action: servo for active channel/profile enabled when the RF switch is open. Configurable/fixed (~1-10 µs) delay between switch opening and servo activating to allow for transients, AOM propagation, photodiode settling etc.
- No modulation/demodulation or auto-lock (assuming this is for intensity servos, rather than cavity locks etc)
- No "integrator reset"
- "Integrator hold" logic is: integrator active if profile active AND RF switch open AND (per-channel) integrator enabled bit set. Integrator enabled bit can be non-real-time.
- Non-real time readout and (less important) override of IIR filter output. Use cases for this and the integrator enable bit: diagnostics/debugging; setting the DDS output to a particular power for aligning AOMs/fibre coupling/etc.
- Setpoint, output/accumulator: 16 bit min, 18 bit internal
- Coefficient dynamic range: 32 bit min, 35 bit internal

### Interface/gateware implementation

- The PI logic could be multi-cycle **and** time-shared for channels and profiles, exploiting the ~128 ratio of of PI logic clock (RTIO coarse) and sample clock per channel. Use BRAMS for coefficients, setpoints, and IIR state and a sequencer to drive everything.
  * Can clock the multipliers at half rate for timing
  * 4 BRAMs `16 channels * 4 profiles x 36 bit`: FTW and IIR a1,b0,b1
  * 6 BRAMs `16 * 4 x 18 bit`: POW, setpoint, measured, IIR x1,y0,y1
- Timing should be constant and there should be no timing cross-talk. Disabled
  channels will not allow the others to run faster. The sequencer will just
  skip them.
- Since speed is allocated to support 16 concurrent channels per Kasli, we can do a single first order IIR engine with three double-width multipliers (25x(2x18)) and BRAMs for coefficients/states. There are about 8 coarse RTIO cycles left per IIR iteration.
- The IIR could even time-share a single multiplier and do each multiplication in two cycles, in a typical MAC architecture... Optimal structure TBD.
- For 125 MHz RTIO, the minimum pipeline delays will be 0.768 µs for ADC readout, 0.896 µs for all 16 IIR computations (with maximum sharing), and 1.168 µs for DDS updates. The pipeline will have three stages (ADC, IIR, DDS) and therefore the sample rate and throughput will be limited by DDS updates to ~0.856 MSPS. Latency from input to output will be three times the stage latency (3.5 µs), resulting in a loop bandwidth of about 100 kHz (pi phase shift at 142 kHz). This does not include any delays in the analog filters. **If resources/timing allow, we would prefer it if the IIR and ADC were both done within the same 1.168us DDS update slot. This would increase the bandwidth by a third, at the expense of reducing the possibilities for IIR resource sharing.***
- Beating between the pipeline stages (if they are run at different rates) should be avoided.

#### RTIO

Per DDS channel:
  - Active profile (or none): fast/independent RTIO per channel, can drive the RF switch directly
  - Per profile (4x, serialized on one RTIO per profile/channel/Urukul/Kasli?):
    * ADC setpoint: 16 bit
    * IIR coefficients: a0, a1, b0, b1: 35 bit, 32 bit?
    * FTW: 32 bit
    * POW: 16 bit

* Global and serialized across all profiles/channels:
  - Urukul SRs for misc DDS pins, leds, attenuator settings
  - Novogorny SRs for PGIA
  - ADC to IIR-DDS map
  - DDS RF switch to IIR activation delay map

### TBD

- Which changes/actions need to be supported as synchronized/coincident updates across profiles and/or channels? FTW/POW/setpoint/config/profile/IIR. I.e. which parameters can be grouped onto the same RTIO channels?
- Coefficient dynamic range?
- RF switch timing resolution? What is easy to achieve here? Shortest pulse will be 1us, so 10ns is 1% accuracy, which is better than we need (better pulse area resolution available by tuning DDS amplitude if it's ever required).
- Timing quirk: if the ADC channels are read out 0-7 and the DDS are updated 0-7,then, if DDS0 uses ADC7 as input, it can only iterate its IIR after all ADCs have been read. Also, if all DDS channels use ADC7, then we have to wait for the complete read-out before doing any IIR iterations and before doing any DDS update.
- Initial configuration machinery (registers, SYNC) for the DDS?
- RTIO readback of current ADC values, DDS ASFs. Not part of the basic servo proposal: when input DMA lands, use this to implement "scope" functionality for tuning gains.
- Moninj support.


### Work plan

1. Resource usage and feasibility (without hardware, ASAP)

  * Sketch and prototype filter: first order IIR core with coefficients, anti-windup, saturation behavior, as per specification above.
    * Demonstrate in simulation, testbench.
    * Demonstrate PI coefficient dynamic range.
    * Demonstrate PI transfer function with testbench.
    * Demonstrate sufficiently small loop delay.
    * Synthesize mock-up for XC7A50T.
  * Profile and channel sequencer, IIR time-sharer, setpoint/coefficient/state
    storage.
    * Demonstrate full-rate, all channels, any profile in simulation.
    * Demonstrate sufficiently small loop delay.
    * Synthesize mock-up for XC7A50T.
  * Urukul QSPI interface, FTW/POW storage.
    * Demonstrate serializer in simulation, synthesize mock-up for XC7A50T.
    * Demonstrate sufficiently small delay.
  * Novogorny quad-LVDS interface.
    * Demonstrate deserializer in simulation, synthesize mock-up for XC7A50T.
    * Demonstrate sufficiently small delay.
  * Design RTIO interface to profiles/channels/sequencer/globals.
    * Determine resource usage, synthesize mock-up for XC7A50T, including ARTIQ
      core device gateware.

2. With Novogorny: implement gateware to stream per channel over quad-LVDS: demonstrate with explicit and independent read-out of streamed samples via input-RTIO or moninj.
3. With Urukul: implement gateware to stream FTW+POW+ASF updates over QSPI: demonstrate via RTIO.
4. Single profile/single channel/fixed parameters PI loop: Demonstrate on hardware.
  Test-bench with HITL.
5. Complete multichannel/multiprofile/RTIO full integration: Demonstrate on hardware.
  Test-bench with HITL.
