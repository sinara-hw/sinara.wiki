#  Urukul DDS extension

![Urukul Sketch Rendering](images/Urukul_v1.0_render_top.png)

Urukul is a 4 channel DDS-based frequency synthesizer for the EEM form factor.
It provides sub-Hz frequency resolution, controlled phase steps, and accurate
output amplitude control.

## Specification

### DDS
* Two variants of Urukul are availabel with different DDS chips:
  [AD9912](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9912.pdf)
  and
  [AD9910](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9910.pdf)
* Output frequency (-3 dB): 1 - 460 MHz (TBC)
* Frequency resolution: ~4 µHz (48 bit, AD9912), ~0.25 Hz (32 bit, AD9910, but seel also [#210](https://github.com/m-labs/sinara/issues/210) for an extension of the frequency resolution using the DRG)
* Frequency update rate using the single-width SPI bus: > 500 kHz burst
  aggregate, TBC
* Phase offset resolution: 14 bit (AD9912), 16 bit (AD9910)
* DAC full scale current resolution: 10 bit (AD9912), 8 bit (AD9910)
* DAC full scale current slew rate: ~100 ns/LSB (AD9912) [#205](https://github.com/m-labs/sinara/issues/205)
* Temporal resolution, FTW/POW/ASF updates: 1 ns (TBC)
* Digital amplitude (ASF) resolution: 14 bit (AD9910 only)
* OSK: not supported
* Profile (using the AD9910 PROFILE pins) selection is supported. The
  PROFILE pins are ganged across all four DDS.

### RF signal chain
* Nominal max output power (1dB compression from nominal attenuator setting): 10 dBm
* Digital step attenuator resolution: 0.5 dB
* Digital step attenuator range: 31.5 dB
* Temporal resolution RF switch: 1 ns (limited by FPGA OSERDES/ARTIQ TTLOut
  resolution)
* Jitter RF switch: < 10 ns, TBC
* RF switches controlled by dedicated LVDS lines on EEM1 and by shift register (logical OR)
* Anti-Aliasing: The [lowpass](https://ww2.minicircuits.com/pdfs/LFCN-320.pdf)
  can be replaced by a custom discrete filter. This allows usage of the second
  or third Nyquist zones.

### Noise/Stability
* Phase noise/stability: TBD
* Phase noise floor: < -100dBc/Hz (TBC)
* SFDR: > 50 dB (TBC)
* AM-to-PM coefficient: < 5 deg/dB (TBC)

* Amplitude temperature coefficient: < 0.01 dB/K TBC
* Amplitude noise/stability: TBD
* RF switch turn-on chirp: <0.1 deg/s (excluding the first ~µs)

### Reference
* Input frequency: 10 MHz to 1 GHz (TBC, depending on PLL/clocking configuration)
* Input power: 10 dBm nominal (TBD to TBD dBm)
* Source: External SMA, internal MMCX (from Kasli or Clocker), or on-board XO
* Selection between MMCX and XO: on board jumpers
* Selection between MMCX/XO and SMA: software
* Default design is 1 GHz DDS clock from 125 MHz or 100 MHz reference frequency input using the DDS PLLs

### Environmental
* Air flow: > 50cm/s (from thermal simulation), TBD
* Power consumption: ~10 W (from design estimate), TBD

### Front panel

* Each channel:
  * SMA RF output
  * Green LED indicating RF output enabled
  * Red LED indicating DDS sychronization/PLL error or software-controlled
* One SMA for the reference frequency input, up to 1 GHz.
* Red LED: over temperature
* Green LED: power good.

## Synchronization

Urukul has deterministic phase control in the sense that phase jumps are well
defined and deterministic in their jump size. To go further and to align the
output phase to (a) the RTIO timebase and (b) to the other DDSs on a card
different strategies will be evaluated:

### AD9912 RESET

DDS_RESET provides a way to deterministically reset all AD9912 DDS SYNC_CLK
divider (see a corresponding [ADI
discussion](https://ez.analog.com/docs/DOC-14472)). It remains to be seen
whether this also works when using the PLL. If it does not, the AD9912 variant
can only made absolutely synchronous when not using the PLL.

DDS_RESET needs to be well timed w.r.t. DDS SYSCLK. That requires determination
of (a) the time difference t_REF between the RTIO clock and DDS REFCLK and (b)
the delay t_UP of IO_UPDATE/DDS_RESET (at the FPGA) w.r.t. DDS REFCLK (at the
DDS). t_REF which will need to be measured manually, computed using cable
lengths and empirical offsets, or always found empirically. t_UP can then be
computed using a measurement of the round trip time with IO_UPDATE_RET.

### AD9910 active SYNC

Using the AD9910 SYNC circuitry, a marker signal (SYNC_OUT) is distributed to
all DDS that resets their SYNC CLK dividers. If SYNC originates from the FPGA
(Kasli/Sayma/Metlino), then the delay w.r.t. SYSCLK needs to be reproducibly
adjusted. This is done using the DDS-internal delays seeded with a persistently
stored initial value (start with last value, optimize it, and store it for next
optimization after reboot).

### AD9910 passive SYNC

In this mode SYNC would be driven by the first DDS and emitted from Urukul to
the FPGA. On the FPGA it would be used to re-time IO_UPDATE (or PROFILE) with
respect to SYNC CLK and thus SYSCLK. The requirement on reproducibly adjusting
the latency (from RTIO clock to DDS/SYNC domain) are similar to AD9910 active
SYNC with the exception that the FPGA needs to perform delay adjustment as well
now. This mode does not place the IO_UPDATE timing reproducibly w.r.t. RTIO
clock. It only ensures that IO_UPDATE/PROFILE always meets S/H w.r.t. DDS
SYNCCLK.

## Urukul CPLD

The IO and logic router on Urukul controls the SPI buses, multiplexes the
different chips, and implements the shift register for control of miscellaneous
functionality.

Its implementation and functionality are documented in the [CPLD source code](https://github.com/m-labs/urukul/blob/master/urukul.py).

## [Novo](Novo) to [Urukul](Urukul) servo

Urukul can be integrated with Novo to form a multi-channel, multi-profile
digitally controlled servo controller. See [NovoUrukulServo](https://github.com/m-labs/nu-servo) for details.

## Misc DDS links

* ![DDS chart](https://ez.analog.com/servlet/JiveServlet/showImage/102-2891-11-23504/Features+Chart+5.5.png)
* [Some AD9912 noise/stability measurements](http://www.rubiola.org/pdf-slides/2012C-IFCS-DDS.pdf)
