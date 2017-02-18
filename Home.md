# Welcome to the Sinara wiki!

Sinara is a hardware ecosystem originally designed for use in quantum physics experiments running the [ARTIQ](https://m-labs.hk/artiq/) control software.

Following the ARTIQ model, an experiment consists of an ARTIQ core-device (master) -- typically either a [Metlino](Metlino uTCA MCH) or [Kasli](Kasli) -- connected to multiple slave devices via optical fibre or copper links using ARTIQ's [distributed real-time IO](https://github.com/m-labs/artiq/wiki/DRTIO) (DRTIO) infrastructure. DRTIO provides both gigabit communication links and time distribution, allowing all devices to be synchronised deterministically and providing nano-second timing resolution. More information about time distribution inside Sinara can be found [here](SinaraClocking).

Sinara hardware currently uses two main form-factors: MicroTCA.4 (uTCA), and Eurocard-sized extension modules. 

MicroTCA.4 is the preferred form-factor for high-speed data converters requiring deterministic latency/phase control. Eurocard extension modules provide a platform for simpler hardware that requires real-time control, but does not need the performance provided by uTCA. They connect to a carrier, such as [Kasli](Kasli) or the [VHDCI carrier](VHDCI carrier), which provides power and DRTIO. While extension boards connect to the ARTIQ master with deterministic latency and nano-second timing resolution using DRTIO, they are generally not used for RF/microwave hardware requiring deterministic latency/phase control due to the complexity of the required hardware.

Currently, this hardware is all at the design or seeking funding stage. More detailed information about the current status of the various elements can be found [here](Status).

**To do: add diagram to explain this better, and improve wording! Need to make it clear how everything fits together (what connects to what etc) and which bits have deterministic latency (and why/how this is achieved)!**

## MicroTCA hardware

[_Metlino_](Metlino uTCA MCH) is the MicroTCA Carrier Hub (MCH) -- the controller for the rack. It can either be the ARTIQ master or a slave, connected to the master via DRTIO. 

uTCA hardware can interface with the extension modules either by connecting to a Kasli DRTIO slave, or by using the [VHDCI carrier](VHDCI carrier).

* [_Metlino_](Metlino uTCA MCH): uTCA MCH
* [_Sayma_](Sayma Smart Arbitrary Waveform Generator): Smart Arbitrary Waveform Generator
* [_Baikal_](Baikal Clock distribution module): clock distribution module
* [_?_](? Clock Mezzanine): clock mezzanine
* [Planned uTCA hardware](planned uTCA hardware)

## Kasli and extensions

* [Kasli](Kasli)
* [VHDCI carrier](VHDCI carrier)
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

* [10-channel RF PA](10-channel RF PA)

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