# Overview

Sinara is an open-source hardware ecosystem originally designed for use in quantum physics experiments running the [ARTIQ](https://m-labs.hk/artiq/) control software. It is licensed under ?

Following the ARTIQ model, an experiment consists of a core-device (master) -- typically either a [Metlino](Metlino uTCA MCH) or [Kasli](Kasli) -- controlling multiple slave devices in real time using ARTIQ's [distributed real-time IO](https://github.com/m-labs/artiq/wiki/DRTIO) (DRTIO) protocol. DRTIO provides both gigabit communication links and time distribution over copper cable or optical fibres. It synchronises all device clocks, ensuring they have deterministic phase relationships, and enables nanosecond timing resolution for input and output events across all devices in the experiment. More detailed information about time distribution inside Sinara can be found [here](SinaraClocking).

Sinara has been developed by a collaboration including (please complete this list!) NIST, ARL, The University of Oxford (UO), M-Labs and Warsaw University of Technology (WUT). The majority of the hardware was designed by WUT. The work was funded by .

_Currently, much of this hardware is at the design or seeking funding stage._ Information about the current status of the various hardware projects making up Sinara can be found [here](Status). Information on how to buy Sinara can be found [here](Purchasing hardware).


# The hardware

## MicroTCA hardware

MicroTCA (uTCA) is Sinara's preferred form-factor for hardware with high-speed data converters requiring deterministic phase control, such as the [_Sayma_](Sayma Smart Arbitrary Waveform Generator) 2.4GSPS smart arbitrary waveform generator (SAWG). 

uTCA is a modular, open standard originally developed by the telecommunications industry. It allows a single master board -- the Micro TCA Carrier Hub (MCH) -- to control multiple slave boards, known as Advanced Mezzanine Cards (AMCs). uTCA chassis and backplanes are available commercially of the shelf (COTS). [_Metlino_](Metlino uTCA MCH) is Sinara's MCH. It can either be the ARTIQ master or a slave, connected to the master via DRTIO. 

We make use of the most recent extension to the uTCA standard, uTCA.4. Originating from the high-energy and particle physics (HEPP) community, uTCA.4 introduces rear-transition modules (RTMs) along with a second backplane for low-noise RF signals (RFBP). Each RTM connects to an AMC (one RTM per AMC). Typically, the AMCs hold FPGAs and other high-speed digital hardware, communicating with the MCH via gigabit serial links over the AMC backplane. The RTMs hold data converters and other low-noise analog components, controlled by the corresponding AMC. The RFBP provides low-noise clocks and local oscillators (LOs). The RTMs and RFBP are screened from the AMCs to minimise interference from the high-speed digital logic.

More information about uTCA.4, including a list of parts needed to build a Sinara uTCA crate can be found [here](uTCA).

uTCA hardware interfaces with the extension modules either directly, using a [VHDCI carrier](VHDCI carrier), or indirectly, using a Kasli DRTIO slave.

* [_Metlino_](Metlino uTCA MCH): uTCA MCH
* [_Sayma_](Sayma Smart Arbitrary Waveform Generator): 2.4GSPS Smart Arbitrary Waveform Generator
* [_Baikal_](Baikal Clock distribution module): clock distribution module
* [_?_](? Clock Mezzanine): clock mezzanine
* [Planned uTCA hardware](planned uTCA hardware)

## Kasli and extensions

Eurocard extension modules provide a lower-cost, simpler platform than uTCA for hardware that requires real-time control, but does not need the performance provided by uTCA. In particular, DDSs and other data converters on extension modules generally _do not_ offer deterministic phase control due to the complexity of the required hardware (TTLs are real-time though!).

Extension modules connect to a carrier, such as [Kasli](Kasli) or the [VHDCI carrier](VHDCI carrier), which provides power and DRTIO. They are designed to be mounted either in stand-alone enclosures, or in a rack with a carrier. When operated stand-alone, they connect to the carrier via ribbon cable. When mounted in a rack, extension modules can optionally connect to a backplane. More details about the extension module standard can be found [here]().

### Carriers & backplanes

* [Kasli](Kasli)
* [VHDCI carrier](VHDCI carrier)
* [?]:() Backplane

### Extension modules

* [BNC DIO breakout](BNC DIO breakout)
* [SMA DIO breakout](SMA DIO breakout)
* [RJ45 LVDS breakout](RJ45 LVDS breakout)
* [_Zotino_](Zotino 32-channel DAC): 32-channel DAC
* [_Novogorny_](Novogorny 8-channel ADC): 8-channel ADC
* [_Koster_](Koster Camera Link): Camera Link
* [_Mirny_](Mirny Microwave Synthesiser): microwave synthesiser
* [_Urukul_](Urukul DDS): DDS
* [_Sary_](Sary SPI Hub): SPI hub
* [_Berdenish_](Berdenish I2C hub): I2C hub

## Support hardware

Other supporting hardware, often not requiring real-time control from the ARTIQ master:

* [10-channel RF PA](10-channel RF PA)
* [Digital photodiode receivers](Digital photodiode receivers)

# Administration and Logistics

## Meeting Minutes
* [20160914](Minutes20160914)
* [20160921](Minutes20160921)
* [20160928](Minutes20160928)
* [20161007](Minutes20161007)
* [20161014](Minutes20161014)
* [20161021](Minutes20161021)

## Design Review
* [Sayma RTM](ReviewSaymaRTM)
* [Schematics Review Checklist](SchematicsReviewChecklist)
* [PCB Review Checklist](PCBReviewChecklist)

## Testing/Characterization
* [HardwareTestCharacterization](HardwareTestCharacterization)

## Team
* [Team](Team)