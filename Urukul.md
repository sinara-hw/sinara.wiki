#  Urukul DDS extension

Urukul is a low-cost 4 channel DDS-based frequency synthesiser.

## Specification

* Like [Mirny Microwave Synthesiser](Mirny) (VCO/PLL-based) but with a DDS as the synthesizer (same RF signal chain minus the frequency double/tripler)
* For sub-Hz frequency resolution and controlled phase steps (absolute phase control is a goal but not a requirement)
* External SMA reference frequency input.
* As many channels as reasonably possible on a 100x160mm Eurocard
* DDS, e.g. [AD9912](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9912.pdf), [AD9910](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9910.pdf)

## Front panel

* 4xSMA for the RF outputs
* 1xSMA for the reference frequency input, up to 1 GHz.
* LEDs, if there is space:
  * the four RF switches' positions
  * four further LEDs controlled by the remaining lines from that 8 bit shift register
  * overtemperature/power good.


### DDS requirements

![DDS chart](https://ez.analog.com/servlet/JiveServlet/showImage/102-2891-11-23504/Features+Chart+5.5.png)


* optIclock: 48 bit FTW, >= 400 MHz, desirable: 1 GHz, ASF: AD9912, AD9956,
  AD9914
* Oxford: 32 bit FTW, >= 1 GHz, ASF: AD9912, AD9910, AD9914


* The AD9912 does not have an ASF but a DAC full-scale current register that
  supports 8-31 mA with 10 bit granularity, i.e. more than 10 dB. That's
  sufficient as the rest of the dynamic range can be handled by the
  digital attenuator.

* The AD9914 is pricey and a power hungry beast (but with lots of features).
  In power down mode is uses as much as the AD9956 in full power mode.
  But it does have > 2 GHz, wide ASF and 48 bit FTW. It may be supported as
  a population alternative on the back side of Urukul.

## IDC usage

We envisage two ways of controlling Urukul from Kasli: the "compact" (basic) method and the "high-bandwidth" method. Can these be selected between using a DIP switch and some gates?

### (a) Compact case for optIclock

Operates from 1 - 2 IDCs using standard Kasli gateware, with all DDSs sharing a single SPI bus. The RF switches may be controlled either from this bus for single IDC operation, or from dedicated LVDS lines on the second (optional) IDC for best timing resolution.

#### IDC0:

Single SPI bus providing control of all 4 DDSs, attenuators (daisy chained) and RF switches (shift register).

* CLK
* MOSI
* MISO
* CS0
* CS1
* CS2
* RESET (per DDS gated by the DDS CS, for SYNC clock divider reset)
* IO_UPDATE (all DDS)

CS decoder:

0. None, driven by CS0-2 pull downs
1. RF switch SR (4xRF switch, clock sel?, front panel LEDs)
2. ATT0123 daisy chain
3. all DDS
4. DDS0
5. DDS1
6. DDS2
7. DDS3

#### IDC1 (optional)

* SYNC_OUT0 from DDS0
* SYNC_CLK0 from DDS0
* SYNC (SYNC_IN0-SYNC_IN3 delay matched and driven either from this IDC1 signal or from DDS0:SYNC_OUT; selectable with 0R jumpers)
* unused
* SW0
* SW1
* SW2
* SW3


* One LVDS line per RF switch, overriding the SPI control provided by IDC0.
* Some **defined state** when no IDC is plugged in
* XORs with the RF switch shift register outputs control the RF switches
* implement the multichip clock synchronization scheme from [AD9910 Figure 53](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9910.pdf#page=47)
  * delay-matched fan-out from "IDC1:SYNC or DDS0:SYNC_OUT" to DDS0:SYNC_IN-DDS3:SYNC_IN
  * delay-matched fan-out from REF_CLK to DDS0:REF_CLK-DDS3:REF_CLK.


### (b) Wide bandwidth case for Oxford

Requires 2 IDCs and custom gateware, such as the proposed servo (see below). Allows all DDSs to be programmed simultaneously via a quad SPI bus for maximum update rate, and provides high timing resolution control of the RF switches.

This wiring could allow (with 12 EEM IDC slots, 8 on Kasli and 4 on the backplane) a 16 DDS channel setup:

* 1 x Kasli
* 2 x Novogorny
* 4 x Urukul
* 2 x other EEM, such as BNC or Zotino

#### IDC0

Quad SPI bus providing control of all 4 DDSs.

* CLK
* MOSI0
* MISO 
* CS_DDS (all DDS)
* MOSI1
* MOSI2
* MOSI3
* IO_UPDATE (all DDS)

The four DDS SDI are connected to the four MOSI lines. All DDS SDO connected to MISO. Let's hope the AD9910 behaves as shown in [http://www.analog.com/media/en/technical-documentation/data-sheets/AD9910.pdf#page=51](Figure 56) and has high-Z when not reading. Alternatively let's hope it is high-Z when the configured for 2-wire mode (bidirectional SDIO) and not reading.

#### IDC1

SPI bus provides daisy-chained control of the attenuators, and individual LVDS lines controlling the RF switches.

* CLK
* MOSI
* RESET (per DDS, gated by SW0-3 for SYNC clock divider reset)
* CS_ATT (daisy chain of all attenuators)
* SW0
* SW1
* SW2
* SW3

## Phase control

This will have deterministic phase control in the sense that phase jumps are well defined and deterministic.

There may be two non-deterministic features (if we can't get something like [this](https://ez.analog.com/docs/DOC-14472) to work): (a) the absolute phase and (b) the absolute timing of phase/frequency jumps (both w.r.t. to the reference clock/RTIO TSC/other DDS channels) will non-deterministic across power cycles. For the AD9912 there are four different possible values.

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
