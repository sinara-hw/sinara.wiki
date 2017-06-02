#  Urukul DDS extension

Urukul is a low-cost 4 channel DDS-based frequency synthesiser.

* Like [Mirny Microwave Synthesiser](Mirny) (VCO/PLL-based) but with a DDS as the synthesizer (same RF signal chain minus the frequency double/tripler)
* For sub-Hz frequency resolution and controlled phase steps (absolute phase control is a goal but not a requirement)
* External SMA reference frequency input.
* As many channels as reasonably possible on a 100x160mm Eurocard
* DDS, e.g. [AD9912](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9912.pdf), [AD9910](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9910.pdf)

**[Current Urukul issues](https://github.com/m-labs/sinara/labels/area%3Aurukul)**

## Specification

### OptIclock requirements

* Lowest output frequency: 1 MHz
* Highest output frequency (first Nyquist zone): 200 MHz
* Reference frequency input: 100 MHz (front panel)
* Frequency resolution: 1 mHz

* Nominal output power 10 dBm (DDS DAC full scale current 20 mA, attenuators
  open, switches open)
* Output power range -20 dBm to 10 dBm
* Attenuator step resolution 0.5 dB
* Preferably at least 3 dB well resolved (< 0.01 amplitude step) range from
  the DDS (ASF, FSC, or VVA+DAC)
* AM stability: 0.1 dB (from Hz to MHz)
* AM temperature coefficient: < 0.01 dB/K

* Phase offset resolution: 14 bit
* 0,90,180,270 deg phases accurate to 0.12 mdeg (~LSB of 14 bit POW)
* AM-to-PM coefficient: 5 deg/dB (desirable goal) over some reasonable range
* RF switch turn-on transients: 0.1 deg/s during pulses (excluding the first ~µs)
* Phase noise floor: -100dBc/Hz
* SFDR: 50 dB

* Temporal resolution, FTW/POW updates: 100 ns
* Temporal resolution RF switch: 100 ns
* Jitter RF switch: 10 ns

* Frequency/phase update rate:
* Power/amplitude update rate:


## Front panel

* 4xSMA for the RF outputs
* 1xSMA for the reference frequency input, up to 1 GHz.
* LEDs, if there is space:
  * the four RF switches' positions
  * four further LEDs controlled by the shift register
  * overtemperature/power good.


## DDS requirements

![DDS chart](https://ez.analog.com/servlet/JiveServlet/showImage/102-2891-11-23504/Features+Chart+5.5.png)

* Requirements and options:
  * optIclock: 48 bit FTW, >= 400 MHz, desirable: 1 GHz, ASF: AD9910 (if the
    DRG can be used to extend the FTW), AD9912, AD9956, AD9914
  * Oxford: 32 bit FTW, >= 1 GHz, ASF: AD9910, AD9914
* The AD9914 is pricey and a power hungry beast (but with lots of features).
  In power down mode is uses as much as the AD9956 in full power mode.
  But it does have > 2 GHz, wide ASF and 48 bit FTW. It may be supported as
  a population alternative on the back side of Urukul.
* The AD9912 does not have an ASF but a DAC full-scale current register that
  supports 8-31 mA with 10 bit granularity, i.e. more than 10 dB. That's
  sufficient as the rest of the dynamic range can be handled by the
  digital attenuator. Since the register is not double-buffered and not
  synchronized via IO_UPDATE only the low 8 bits can be adjusted in a "clean"
  fashion. [#205](https://github.com/m-labs/sinara/issues/205).
* Using the digital ramp generator in the AD9910, the FTW can be extended.
  Discussion and test in [#210](https://github.com/m-labs/sinara/issues/210).
  With a strictly power-of-two ramp step, smaller than `2*pi/256` phase steps,
  and DRG step interval counter values from `1*4 ns` to `0xffff*4ns`, that will
  allow for a 7 µHz resolution everywhere below the 0.2 Hz basic 32 bit FTW
  resolution. In that mode, the explicit control over the phase offset using
  the register is inoperative.
* There appear to be potential workarounds for both cases: construct an ASF
  using the DAC FSC in the AD9912, and using the DRG to extend the FTW in the
  AD9910. Urukul will be built for both chips.
* OSK, the profile pins, DRCTL, DRHOLD for the AD9910 should be supported.
  There are no wires on the IDC but even exposing them via the hardware shift registers is beneficial.

## Clock/phases

Clock (DDS REFCLK, 10 MHz-1 GHz) should be able to come from the front panel
SMA, or from a coax connector on the board (from the Kasli fan-out internal to
the rack), or from a crystal XO on the board. The selection can be done using a
solder bridge.

REFCLK should be distributed with a delay-matched fan-out to DDS0:REF_CLK-DDS3:REF_CLK. IO_UPDATE should also be delay-matched.

### Synchronization

Some thought should go into synchronizing at least the four DDS
chips on one Urukul, if not the DDS chips w.r.t. DRTIO reference clock/time.

Urukul will have deterministic phase control in the sense that phase jumps are well defined and deterministic.

There may be two non-deterministic features (a) the absolute phase and (b) the absolute timing of phase/frequency jumps (both w.r.t. to the reference clock/RTIO TSC/other DDS channels) will non-deterministic across power cycles. For the AD9912 there are four different possible values.

For the AD9912 we will implement [this](https://ez.analog.com/docs/DOC-14472) mechanism to reset the internal SYNC_CLK dividers w.r.t. RTIO. The RESET should be gated by SW0-3 and thus be per DDS.

For the AD9910 implement the multichip clock synchronization scheme from [AD9910 Figure 53](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9910.pdf#page=47): delay-matched (passive?) fan-out from "IDC1:SYNC or DDS0:SYNC_OUT" (solder bridge selectable) to DDS0:SYNC_IN-DDS3:SYNC_IN. Provide test-points for SYNC_SMP_ERR.

## RF switches

* One LVDS line on IDC1 per RF switch with **defined state** when no IDC1 is plugged in
* XORs the SW0-3 with the corresponding shift register outputs to control the RF switches


## IDC usage

We envisage two ways of controlling Urukul from Kasli: the "compact" (basic) method and the "high-bandwidth" method. Can these be selected between using a DIP switch and some gates?

### (a) Compact case for optIclock

Operates from 1 or 2 IDCs using standard Kasli gateware, with all DDSs sharing a single SPI bus. The RF switches may be controlled either from this bus for single IDC operation, or from dedicated LVDS lines on the second (optional) IDC for best timing resolution.

#### IDC0:

Single SPI bus providing control of all 4 DDSs, attenuators (daisy chained) and RF switches (shift registers).

* CLK
* MOSI
* MISO
* CS0
* CS1
* CS2
* RESET
* IO_UPDATE (all DDS)

CS decoder assignment:

0. None, driven by CS0-2 pull downs
1. SR0 (4x RF switch SW0-3 XOR, 4x3 DDS0-3:PROFILE[2:0]): 16 bit
2. SR1 (4x front panel LEDs, 1x clock sel, 1x RESET, 1xIO_RESET, 4x EXT_PWR_DOWN, 4x DRCTL, 4x DRHOLD, 4x OSK): 24 bit
3. ATT0-3 daisy chain
4. DDS0
5. DDS1
6. DDS2
7. DDS3

#### IDC1 (optional)

* SYNC_OUT0 from DDS0
* SYNC_CLK0 from DDS0
* SYNC_IN to DDS0-3
* OSK (all DDS XOR)
* SW0
* SW1
* SW2
* SW3

### (b) Wide bandwidth case for Oxford

Requires 2 IDCs and custom gateware, such as the proposed servo (see below). Allows all DDSs to be programmed simultaneously via a quad SPI bus for maximum update rate, and provides high timing resolution control of the RF switches.

This wiring could allow (with 12 EEM IDC slots, 8 on Kasli and 4 on the backplane) a fast 16 DDS channel setup:

* 1 x Kasli
* 2 x Novogorny
* 4 x Urukul
* 2 x other EEM, such as BNC or Zotino

#### IDC0

Quad SPI bus providing control of all 4 DDSs.

* CLK
* MOSI0
* MISO 
* CS_DDS (all DDS selected at the same time)
* MOSI1
* MOSI2
* MOSI3
* IO_UPDATE (all DDS)

The four DDS SDI are connected to the four MOSI lines. All DDS SDO connected to MISO. Let's hope the AD9910 behaves as shown in [http://www.analog.com/media/en/technical-documentation/data-sheets/AD9910.pdf#page=51](Figure 56) and is high-Z when not reading. Alternatively let's hope it is high-Z when the configured for 2-wire mode (bidirectional SDIO) and not reading. The datasheet indicates that it is.

#### IDC1

SPI bus provides daisy-chained control of the attenuators, and individual LVDS lines controlling the RF switches.

* CLK (independent of IDC0:CLK)
* MOSI (for ATT0-3 and SR0-1, independent of IDC0:MISO0-3)
* CS0 (the lowest two bits of the CS decoder: [None, SR0, SR1, ATT0-3])
* CS1
* SW0
* SW1
* SW2
* SW3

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
