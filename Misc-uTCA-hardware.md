# Overview

Miscellaneous microTCA hardware, mainly test harnesses and adapters.

## Mordovia

Mordovia is a bare bones clock distribution board, used with [Metlino](Metlino uTCA MCH). It occupies MCH tongue 2. To do: explain what signals this passes, and why it's required.

The design files are located in [ARTIQ_ALTIUM/PCB_MCH_mordovia](https://github.com/m-labs/sinara/tree/master/ARTIQ_ALTIUM/PCB_MCH_mordovia), the schematic is [here](https://github.com/m-labs/sinara/blob/master/ARTIQ_ALTIUM/PCB_MCH_mordovia/MCH_mordovia.PDF).

## AMC-SATA adapter

Breakout adapter, connecting an AMC to ?xSATA (any other features?). Use for connectivity testing, and allows an AMC to be used stand-alone, without a uTCA rack.

## RTM loopback adapter

Test module for Sayma AMC GTX characterisation.
