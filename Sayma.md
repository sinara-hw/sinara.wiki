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
* Analog input and output front-ends provided by plug-in [analog front-end modules](SaymaAFE) (eg Allaki) for maximum flexibility.
* Extremely flexible [clocking options](SinaraClocking)
* Flexible feedback to SAWG parameters planned. Specification [here](Servo).

## Transceiver/connector usage

* SFP1: DRTIO downstream
* SFP2: DRTIO downstream
* SATA1: DRTIO upstream (different bitstream probably)
* SATA2 (swapped): DRTIO downstream
* FAT_PIPE1 (FABRICD): DRTIO upstream
* FAT_PIPE2 (FABRICE): not used
* FMC:
  * LA: FMC DIO32: TTL IO
