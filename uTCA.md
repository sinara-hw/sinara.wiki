
MicroTCA (uTCA) is Sinara's preferred form-factor for hardware with high-speed data converters requiring deterministic phase control, such as the [_Sayma_](Sayma Smart Arbitrary Waveform Generator) 2.4GSPS smart arbitrary waveform generator (SAWG). Information about uTCA hardware, including a list of parts needed to build a Sinara uTCA crate can be found [here](uTCA). 

uTCA is a modular, open standard originally developed by the telecommunications industry. It allows a single master board -- the Micro TCA Carrier Hub (MCH) -- to control multiple slave boards, known as Advanced Mezzanine Cards (AMCs). uTCA chassis and backplanes are available commercially of the shelf (COTS). [_Metlino_](Metlino uTCA MCH) is Sinara's MCH. It can either be the ARTIQ master or a slave, connected to the master via DRTIO. 

We make use of the most recent extension to the uTCA standard, uTCA.4. Originating in the high-energy and particle physics (HEPP) community, uTCA.4 introduces rear-transition modules (RTMs) along with a second backplane for low-noise RF signals (RFBP). Each RTM connects to an AMC (one RTM per AMC). Typically, the AMCs hold FPGAs and other high-speed digital hardware, communicating with the MCH via gigabit serial links over the AMC backplane. The RTMs hold data converters and other low-noise analog components, controlled by the corresponding AMC. The RFBP provides low-noise clocks and local oscillators (LOs). The RTMs and RFBP are screened from the AMCs to minimise interference from the high-speed digital logic.

uTCA hardware interfaces with the extension modules either directly, using a [VHDCI carrier](VHDCI carrier), or indirectly, using a Kasli DRTIO slave.

To do:
* Add parts + suppliers lists here (take from the issues)
* Any more useful information?
* Some images to illustrate what uTCA systems look like
* Explain how Baikal etc fit in
* Add BP schematics that show what the connectivity is