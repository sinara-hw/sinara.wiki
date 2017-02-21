# Overview

Sinara is an open-source hardware ecosystem originally designed for use in quantum physics experiments running the [ARTIQ](https://m-labs.hk/artiq/) control software. It is licensed under CERN OHL v1.2.

Following the ARTIQ model, an experiment consists of a core device (master) -- typically either a [Metlino](Metlino uTCA MCH) or [Kasli](Kasli) -- controlling multiple slave devices in real time using ARTIQ's [distributed real-time IO](https://github.com/m-labs/artiq/wiki/DRTIO) (DRTIO) protocol. DRTIO provides both gigabit communication links and time distribution over copper cable or optical fibres. It synchronises all device clocks, ensuring they have deterministic phase relationships, and enables nanosecond timing resolution for input and output events across all devices in the experiment. More detailed information about communication between devices and time distribution inside Sinara can be found [here](SinaraClocking).

Sinara is currently developed by a [collaboration](team) including M-Labs, Warsaw University of Technology (WUT), US Army Research Laboratory (ARL), the University of Oxford, the University of Maryland and NIST. The majority of the hardware was designed by WUT. The work was funded by ARL, Duke University, and the University of Oxford.

_Currently, much of this hardware is at the design or seeking funding stage._ Information about the status of the various hardware projects making up Sinara can be found [here](Status). Advice about purchasing Sinara hardware can be found [here](Purchasing hardware).

# The hardware

Sinara uses two main form-factors for hardware requiring real-time control: microTCA (uTCA) and Eurocard Extension Modules.

MicroTCA (uTCA) is Sinara's preferred form-factor for hardware with high-speed data converters requiring deterministic phase control, such as the [_Sayma_](Sayma Smart Arbitrary Waveform Generator) 8 channel 16-bit 2.4GSPS smart arbitrary waveform generator (SAWG). Information about uTCA hardware, including a list of parts needed to build a Sinara uTCA crate can be found [here](uTCA). 

Eurocard extension modules provide a lower cost, simpler platform than uTCA for hardware that requires real-time control, but not the performance and complexity of the uTCA hardware.

Extension modules connect to a carrier, such as [Kasli](Kasli) or the [VHDCI carrier](VHDCI carrier), which provides power and DRTIO. They are designed to be mounted either in stand-alone enclosures, or in a rack with a carrier. When operated stand-alone, they connect to the carrier via ribbon cable. When mounted in a rack, they can use ribbon cable or a suitable [backplane](Bolshaya backplane). More details about the extension module standard can be found [here](Eurocard extension modules).

uTCA hardware interfaces with the extension modules either directly, using a [VHDCI carrier](VHDCI carrier), or indirectly, using a Kasli DRTIO slave.

To do: add diagrams showing example hardware configurations to give prospective users an idea of how it all works.  e.g:

1. Simple Kasli rack
2. Simple uTCA rack
3. More complex system with uTCA + Kasli. 

## MicroTCA hardware

MicroTCA (uTCA) is Sinara's preferred form-factor for hardware with high-speed data converters requiring deterministic phase control, such as the [_Sayma_](Sayma Smart Arbitrary Waveform Generator) 2.4GSPS smart arbitrary waveform generator (SAWG). Information about uTCA hardware, including a list of parts needed to build a Sinara uTCA crate can be found [here](uTCA). 



* [_Metlino_](Metlino uTCA MCH): uTCA MCH (rack master device)
* [_Sayma_](Sayma Smart Arbitrary Waveform Generator): 8 channel 2.4GSPS Smart Arbitrary Waveform Generator
* [_Baikal_](Baikal Clock distribution module): rack clock distribution module
* [Clock generation mezzanines](Clock generation mezzanines)
* [RF front-end mezzanines](RF front-end mezzanines for Sayma)
* [uTCA misc](Misc uTCA hardware): mainly adapters and test harnesses
* [Planned uTCA hardware](planned uTCA hardware)

## Kasli and extensions



### Carriers & backplanes

* [Kasli](Kasli)
* [VHDCI carrier](VHDCI carrier)
* [_Bolshaya_](Bolshaya backplane): backplane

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

# Project structure and development

Development discussions take place on two forums: the GitHub issue tracker for well-defined actionable items; and the [ARTIQ mailing list](https://ssl.serverraum.org/lists/listinfo/artiq) for more vague questions, general brainstorming, new hardware proposals, discussions about funding, and so forth. Project milestones are listed [here](https://github.com/m-labs/sinara/milestones). 


Two main CAD tools are used for PCB design within Sinara: _Mentor Graphics Xpedition Enterprise_ and _Altium Designer_. Xpedition is preferred for more complex designs, such as the uTCA hardware. Altium is used for simpler designs, in particular those intended to be modifiable by the users (physicist). 

Individual hardware projects are organised into directories, sorted first by the CAD tool used and then by the project hierarchy. Projects developed in Xpedition are stored in the ARTIQ_EE directory, while Altium projects are stored in the ARTIQ_ALTIUM directory. **(Is this really a sensible way of organising things? Wouldn't it be better to just sort by the project?)**

# Administration and Logistics

Can we delete some of this now (e.g. meeting minutes)?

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