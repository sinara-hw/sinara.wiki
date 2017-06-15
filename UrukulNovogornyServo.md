# [Novogorny](Novogorny) to [Urukul](Urukul) servo controller

Provisional plans for using Novogorny as a low-bandwidth (up to 100 kHz loop bandwidth) feedback controller, generally servoing a Urukul DDS amplitude.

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
- There will be custom gateware optimized for maximum data rate out of
  Novogorny (8 channel synchronous sampling, source-synchronous data clock) and maximum update rate into Urukul (the (b) configuration with two
  IDC and quad-SPI)

### Profiles

- For each ADC-DDS channel, we have a fixed number (at least 4, up to 16 if "conveniently possible") of "profiles" on Kasli each with a user-programmed frequency, phase and amplitude as well as individual filter gains, set points and accumulators.
- Active profile for each channel is set via DRTIO.

### DDS (Urukul)

- DDSs are reprogrammed with settings from the active profile at a constant rate of ~1MSPS. Double buffer FTW+ASF(+POW) in gateware and perform continuous update of the DDSs.
- This restricts the configuration and usage of the DDS to **only** FTW/POW/ASF: fixed profile pins (single DDS register profile), no OSK (?), fixed IO_UPDATE schedule, no configurable DDS accu clear, "relative phase offset mode", no DRG (?), no DDS RAM (?), no fiddling with the DDS PLL, cos/sin...
- DDS updates occur at deterministic times, but do not all need to occur at the same time.
- Synchronous reset via DRTIO (AD9912) or specific SYNC sicruitry (AD9910) allow synchronisation of DDS update cycle with global RTIO clock.
- Precise timing resolution provided by RF switches (assume switches closed when switching active profile or updating the profile registers)
- Do FTW+ASF+POW updates in a single transaction (IO_UPDATE). Can not ditch POW for speed. AD9910 packages FTW/POW/ASF in one 64 bit profile register, need to update all three.
- RF switch timing resolution: 10ns (RTIO coarse).
- Estimate update interval for QSPI and 125 MHz RTIO coarse:
  `16 ns*(8 instruction + 64 FTW/POW/ASF) = 1.168 µs` plus some overhead.
- Expose FTW/ASF on moninj.

### ADC (Novogorny)

- ADCs sampled at same rate as DDS updates.
- Throttle the ADC sampling to the DDS updates.
- Deterministic ADC-sample to DDS-update delay should be possible. It is **not** required. The ADC inputs have a 2-pole low-pass filter at 250kHz to remove high-frequency signals, so small levels of timing jitter will not be a problem as long as they are (much) less than the loop bandwidth.
- Oversampling is not a requirement of this design.
- Novogorny PGIA gain and attenuators not touched by servo
- Expose data on moninj.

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
- No modulation/demodulation or auto-lock (assuming this is for intensity servos, rather than cavity locks etc)
- No "integrator reset"
- Smart linkage of Urukul RF switches and IIR action: servo for active channel/profile enabled when the RF switch is open. Configurable/fixed (~1-10 µs) delay between switch opening and servo activating to allow for transients, AOM propagation, photodiode settling etc.
- "Integrator hold" logic is: integrator active if profile active AND RF switch has been open for channel-specific delay AND (per-channel) integrator enabled bit set. **Integrator enabled bit must be settable in real time. Use case for this is lasers which must be on at the same time, and also share a photodiode. Need to servo one, then the other.**
- Non-real time readout and (less important) override of IIR filter output. Use cases for this and the integrator enable bit: diagnostics/debugging; setting the DDS output to a particular power for aligning AOMs/fibre coupling/etc.
- Setpoint, output/accumulator: 16 bit min, 18 bit internal
- Coefficient dynamic range: 16 bit min, 25 bit internal (to resolve minimum `k*f = 1e-4` (k: proportional gain; f: integrator corner divided by data rate)
- Expose setpoint, coefficients, active profile, ADC source, output on moninj.

### Interface/gateware implementation

- The PI logic could be multi-cycle **and** time-shared for channels and profiles, exploiting the ~128 ratio of of PI logic clock (RTIO coarse) and sample clock per channel. Use BRAMS for coefficients, setpoints, and IIR state and a sequencer to drive everything.
  * Can clock the multipliers at half rate for timing
  * 4 BRAMs `16 channels * 4 profiles x 36 bit`: FTW and IIR a1,b0,b1
  * 6 BRAMs `16 * 4 x 18 bit`: POW, setpoint, measured, IIR x1,y0,y1
- Timing should be constant and there should be no timing cross-talk. Disabled channels will not allow the others to run faster. The sequencer will just skip them.
- Since speed is allocated to support 16 concurrent channels per Kasli, we can do a single first order IIR engine with three double-width multipliers (25x(2x18)) and BRAMs for coefficients/states. There would be 8 coarse RTIO cycles left to do one IIR iteration.
- The IIR could even time-share a single multiplier and do each multiplication in two cycles, in a typical MAC architecture... Optimal structure TBD.
- Timing quirk: if the ADC channels are read out 0,2,4,6 and then 1,3,5,7 and the DDS are updated 0-7 in parallel, then, if DDS0 uses ADC7 as input, it can only run its IIR iteration after all ADCs have been read. I.e. **within one ADC-to-DDS cycle** there can be no overlap/pipeline accross channels. Also, if all DDS channels use ADC7, then we have to wait for the complete read-out before doing any IIR iterations and before doing any DDS update.
- For 125 MHz RTIO, the minimum delays will be 0.768 µs for ADC readout, 0.896 µs for all 16 IIR computations (with maximum sharing), and 1.168 µs for DDS updates. The pipeline would have three stages (ADC, IIR, DDS) and therefore the sample rate and throughput will be limited by DDS updates to ~0.856 MSPS. If ADC,IIR,DDS are done in sequence, the latency from input to output will be three times the stage latency (3.5 µs), resulting in a loop bandwidth of about 100 kHz (pi phase shift at 142 kHz). This does not include any delays in the analog filters.
- If resources/timing allow, pack the IIR and ADC into one pipeline stage and the DDS update into the other. This would increase the bandwidth by a third.
- Beating between the pipeline stages (if they are run at different rates) should be avoided.
- Since the ASF occupies the MSB of the 64 bit profile register on the AD9910, we could do LSB first, and overlap both ADC sample+transfer and IIR for all channels with the transfer of the previous ASF, IO_UPDATE, new FTW and new POW. In that case latency could be comparable to just one DDS update cycle. But this requires some serious pipeline and BRAM access planning.
- To "adjust lasers with PI filter off": use a profile with zero proportional gain, zero integrator corner and the IIR offset seed.

#### RTIO channels

Per DDS channel:
  - RF switch

System channels:
  - Urukul SRs for misc DDS pins, leds, attenuator settings
  - Novogorny SRs for PGIA

Global and serialized configuration channel across all channels (max one RTIO event
per 2 coarse RTIO cycles ~ 1/16ns, but ultimately all synchronized by IO_UPDATE)
  - Per channel:
    - Active profile: 4b
  - Per profile:
    - IIR active: 1b
    - ADC setpoint: 16 bit
    - FTW: 32 bit
    - POW: 16 bit

Over an out-of-band, slow, non-RT, configuration channel
  - Per profile:
    - ADC source: 4b
    - DDS RF switch to IIR activation delay (250 µs max, resolution 1 µs): 8b
    - IIR coefficients: a1, b0, b1: 3x24 bit

There needs to be a mechanism/API/information that allows the targeted scheduling of RTIO events over the global configuration channel to hit the same IO_UPDATE interval.

### API/UI/GUI

Provide an API for playing with/monitoring the IIR coefficients, ADC source, integrator enable, active profile, setpoint, output setting/readback, monitoring. FTW, POW. Implement and use [scalable moninj](https://github.com/m-labs/artiq/issues/676).

### TBD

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

2. With Novogorny: implement gateware to stream per channel over quad-LVDS, moninj support.
  * Demonstrate with explicit and independent read-out of streamed samples via input-RTIO.
3. With Urukul: implement gateware to stream FTW+POW+ASF updates over QSPI, moninj support.
  * Demonstrate RTIO functionality.
4. Single profile/single channel/fixed parameters PI loop.
  * Demonstrate on hardware.
  * Test-bench with HITL.
5. Complete multichannel/multiprofile/RTIO full integration.
  * Demonstrate on hardware.
  * Test-bench with HITL.
6. UI/applet for Servo tweaking and monitoring.


### Case study: laser intensity servo

![system block diagram](images/servo.png)

Block diagram, illustrating the servo's use as a laser intensity stabiliser.

* loop filter transfer function: H(s) = kp + Ki/s
* We treat the set-point/ADC value and DDS ASF as numbers in the range [0, 1]
* For unipolar signals, the closed-loop voltage at the ADC's input should be between [+1V, +10V] (otherwise the user is expected to change the PGIA gain). The ADC offset from mid-range (0.5) is thus between [0.05, 0.5]
* The closed-loop DDS ASF should be between [0.01, 1] (otherwise the user is expected to change the attenuator setting)
* Make the approximation that the system in linear in DDS amplitude. This is slightly dodgy because: AOMs non-linear, and often operated in saturation to maximise diffraction efficiency; and, even ignoring that, single-pass AOMs are linear in DDS power. However, in practice the assumption of linearity is usually good to a factor of a few.
* the DC open-loop (no loop filter) gain, G_ol, is typically in the range [0.05, 50]
* Assume that the system (modulator etc) is "fast", so that the only significant phase shifts are due to the ADC input filters, PGIA and servo latency. This is typically fine, since the digital delay (ADC reading + DDS programming) is ~2.4us, which should be large compared with factors like AOM propagation delay (<~500ns for a well setup AOM). To do: add a troubleshooting note in the documentation, reminding users to check the rise-time on their photodiodes in case of problems with loop stability.
* Assume that we always want to run the servo as fast as possible (e.g. we're not worried about noise due to the servo etc). > 20kHz unity-gain loop bandwidth is easily achievable (>~65deg phase margin) with current Novogorny filters, even assuming 1us of time delay in the AOM and max PGIA gain. With a fast AOM, and assuming we move the second Novogorny filter to 1MHz cut-off, 50kHz should be achievable with 45deg of phase margin.
* G_ol * ki/(2*pi*f0) = 1 => ki=2*pi*f0/G_ol => ki between [1e3, 1e7]
* Assume that the P gain is used to add a zero near f0 to improve the phase margin => kp = ki/(2*pi*f0) = 1/G_ol => kp between [0.05, 50]. This assumption is generally good to a factor of ~5 or so.
* kp*fz/fs = kp*ki/(2*pi*kp*fs) = ki/(2*pi*fs). For the parameters I investigated, this was always above 20kHz/(1MSPS*G_ol) = 0.02/G_ol >~ 4e-4