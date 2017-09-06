# Zotino 32 channel DAC extension

Zotino is a 32 channel 16-bit DAC EEM, with an update rate of 1MSPS divided between the channels. It is based on an

<table class="image">
<tr><td><img src="https://github.com/m-labs/sinara/blob/master/Drawings/3U%20DAC%20photo%20top.jpg" align="left" alt="bare PCB"></td></tr>
<tr><td class="caption">Zotino PCB with screening cans removed.</td></tr>
</table>
<a href="url"><img src="https://user-images.githubusercontent.com/4325054/27971566-744a3ea4-6353-11e7-92e9-8da6a648442a.jpg" align="right" alt="shielded PCB"></a>

## Key info

- **Channel count**: 32 channels from a single 32 channel DAC
- **update rate**: 10 channels simultaneously  at >~100kSPS (assume SPI running at 50MHz)
- **Outputs**: +-12V
- **Resolution**: 16 bits
- **Bandwidth**: 
  - differential: Butterworth response with 100kHz cut-off 
  - common-mode: suitable chokes and common-mode filter to keep worst-case channel-channel cross-talk <-60dB when driving 1MHz sine into a high-impedance load using a 5m cable.
   - Recommendation should also be made for common-mode/differential mode Rx filter as part of this design (will be required for testing).
- **Output drive**: the outputs should be a able to drive ~5m of SCSI cable with a 100kHz full-scale sinusoid without significant degradation of bandwidth, SFDR etc.
- **Low-frequency noise**: 0.1Hz - 1kHz noise < 10ppm RMS
- **Integrated noise** - 10Hz to 20MHz integrated noise < 30ppm RMS. 
- **Noise density** -  <1nVrtHz for all frequencies >=1MHz (includes both white noise and output spurs due to SMPSs, DAC clocks, etc.)
- **Drift**: <10ppm over 24 hours in a +-1K "lab" environment
- **Connectors**: 
  1. 1xHD68 (SCSI III) connector on front panel. 32 twisted pairs used for the DACs (1 conductor of each pair is GND), 2 pairs used for +-15V, GND.
  2. 4 10x2 100mil header on the PCB, each providing 8 DAC channels, +-15V. (If room, also add unregulated +12V to this header).
  3. We additionally design a 3U passive (straight through) BNC breakout board. Up to 4 of these can be connected to the headers to break the DAC channels out onto BNCs for low-density applications. It is anticipated that the HD68 will be DNP when these boards are used.
- **DIO**: "Standard" Kasli extension board connections (I2C, 8xLVDS, power, etc) from pin header. 5xLVDS lines used for DAC SPI bus: CLK, MOSI, MISO, SYNC, LDAC
- **Thermal**: ideally, this board should be designed to operate (and meet drift specification) without forced air cooling (e.g. suitable heat-sinks and choice of lowish power OpAmps). If not possible, add suitable fans/etc.
- **Screening**: as required to ensure noise specifications are met in a realistic EMI environment (e.g. adjacent Kasli etc).
- **Misc**: EEPROM etc per Kasli extension standard


PCB design files are [here](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/Kasli/3U/PCB_3U_DAC).

