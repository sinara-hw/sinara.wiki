# Sayma Smart Arbitrary Waveform Generator 

Sayma is a smart arbitrary waveform generator, providing 8 channels of 1.2 GSPS 16-bit DACs (2.4 GHz DAC clock) and 125 MSPS 16-bit ADCs. It consists of an AMC, providing the high-speed digital logic, and a RTM, holding the data converters and analog components.

The design files are located in [ARTIQ_EE/PCB_Sayma_AMC](https://github.com/m-labs/sinara/tree/master/ARTIQ_EE/PCB_Sayma_AMC) and [ARTIQ_EE/PCB_Sayma_RTM](https://github.com/m-labs/sinara/tree/master/ARTIQ_EE/PCB_Sayma_RTM) and, the AMC schematic is [here](https://github.com/m-labs/sinara/blob/master/ARTIQ_EE/Sayma_AMC.pdf) and the RTM schematic is [here](https://github.com/m-labs/sinara/blob/master/ARTIQ_EE/Sayma_RTM.pdf).
The PCBs are double width, mid height AMC module. 
Sayma AMC
![](https://github.com/m-labs/sinara/blob/master/Drawings/Sayma%20top.PNG)

Sayma RTM
![](https://github.com/m-labs/sinara/blob/master/Drawings/Sayma%20rtm%20top%20with%20moodules.PNG)

## Features

* May be used in a uTCA rack or stand-alone operation with fibre-based DRTIO link
* Analog input and output front-ends provided by plug-in [analog front-end modules](SaymaAFE) (eg BaseMod) for maximum flexibility.
* Extremely flexible [clocking options](SinaraClocking)
* Flexible feedback to SAWG parameters planned. Specification [here](Servo).

## Key AMC Components
* **FPGA**: XCKU040-1FFVA1156C Kintex Ultrascale, 520 I/O, 530K Logic Cells, Speed Grade 1, 20 GTH transceivers (up to 16.3 Gb/s) -- motivation for this FPGA choice is [here](https://github.com/m-labs/sinara/wiki/artiq_hardware#recommendation)
* **DRAM**: MT41K256M16TW-107:P, DDR3, 32 MB x 16 x 8 banks = 4 GB
* **clock recovery**: Si5324 is a precision clock multiplier and jitter attenuator

## Key RTM Components
* **DAC**: AD9154 4-channel high-speed data converter 
    * data rate is 1.2 GS/s at 16-bit
    * clock is up to 2.4 GHz (1x, 2x, 4x and 8x interpolating modes)
    * supports mix-mode to emphasize power in 3rd Nyquist Zone
    * interface is 8-lane JESD204B (subclass 1)
    * power consumption is 2.11 W
    * each Sayma has 2 AD9154 
* **ADC**: AD9656 is a 4-channel high-speed digitizer
    * data rate is 125 MS/s at 16-bit
    * clock is up to 125 MHz
    * 650 MHz analog bandwidth
    * interface is 8-lane, 8 Gb/s per lane, JESD204B (subclass 1)
    * each Sayma has 2 AD9656 
* **clock generation**: (summarized [here](SinaraClocking))
    * Sayma has several distinct clock domains
        * DAC, JESB204B output clock
        * ADC, JESD204B input clock
        * LO for analog mezzanines
    * These clocks may be generated using a low phase noise [Clock Mezzanine](ClockMezzanines) PCB. A single Clock Mezzanine can be shared by several Sayma in a uTCA crate using [Baikal] PCB and an RTM RF backplane. Alternately, each Sayma can have its own distinct Clock Mezzanine (local generation).
* **clock distribution** 
    * HMC7043 SPI 14-Output Fanout Buffer for JESD204B
    * HMC830 SPI fractional-N PLL
* **calibration ADC**: AD7194BCPZ is a 20-bit ADC for monitoring/calibration 

## Transceiver/connector usage

* SFP1: DRTIO downstream
* SFP2: DRTIO downstream
* SATA1: DRTIO upstream (different bitstream probably)
* SATA2 (swapped): DRTIO downstream
* FAT_PIPE1 (FABRICD): DRTIO upstream
* FAT_PIPE2 (FABRICE): not used
* FMC:
  * LA: FMC DIO32: TTL IO

## Configuration

### MMC
Module Management Controller is  [Open MCC](https://github.com/lnls-dig/openMMC) is used.
- Serial console: 115200, 8, n, 1 (4th of the four ports exposed by FTDI chip)
- Press front-panel button to trigger MMD to dump to serial console
- SCANSTA control is automatic - when you unplug RTM, MMC detects it and reconfigures SCANSTA.
- updating firmware on MMC
    - Install FlashMagic
    - Attach serial port
    - set LPC1776, 8MHz oscillator, select hex file and press start.

### Debugging
Sayma_AMC and Sayma_RTM have several RF debug ports. Use low-profile 90-deg adapters for debugging in chassis. 
* __U.FL__: U.FL to  SMA adapter like the L-COM CA-UFLSBQC20. 
* __SMP__: SMP to SMA adapter like CentricRF C574-086-12. 
* __clock__: 1.2 GHz differential clock LVPECL