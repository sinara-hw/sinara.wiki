# Overview

Clock mezzanines generate high-quality RF/microwave signals for use as data converter clocks and local oscillators (LOs) by phase-locking low-noise VCOs to a supplied reference source. They mount on a suitable carrier, such as [Baikal](Baikal Clock distribution module), which supplies global signals to all RTMs in a uTCA.4 rack, or to an individual RTM, such as [Sayma](Sayma Smart Arbitrary Waveform Generator), for local frequency generation.

## Features and specification

* Reference input from carrier PCB via 2xSMPs. Typical reference is 100MHz, 3V3 PECL square-wave.
* Two independent phase-locked loops (PLLs) generate outputs up to 5GHz (limited by clock-distribution network), for use as a data converter clock (CLK) and high-frequency reference/local oscillator (REF_LO). Outputs are AC coupled 3V3 PECL square-waves.
* Auxiliary converter clock input via 1xMMCX input on the top of the PCB. Switching between on-board PLLs and auxiliary input via TTLs using an integrated mux
* PLL lock indicators via TTLs
* Digital/power: see AFE specification

# Mezzanines

## Template mezzanine

Used for thermal and electrical testing of carriers, such as Sayma and Baikal, and as a template for designing clock mezzanines.

## Low phase noise clock mezzanine

Specification:

* Reference input: 100MHz, 3V3 PECL square-wave
* Converter clock & LO/HF_ref outputs: 3V3 PECL square-wave, AC coupled, up to 5GHz (limited by clock distribution network) frequency selected by VCO choice
* VCOs: Crystek CVCO55CC family of narrow-band VCOs

* PLL multiplication factors (output frequencies) readable via I2C
Comments/to do:
* Up to 5GHz, limited by clock distribution network
* Not adjustable
* upload schematics
* Loop filter components for various output frequencies


