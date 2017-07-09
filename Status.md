- v0.1: WUT packing list [#97](https://github.com/m-labs/sinara/issues/97)
- v0.1: shopping list for labs testing hardware [#21](https://github.com/m-labs/sinara/issues/21)
- discussion of distribution of v1.0 hardware [#14](https://github.com/m-labs/sinara/issues/14)


|No  | Board name    | Board description | Board status/activity |  Execution date  | Next activity |
| ---| ------------- | ------------      | --------------        | --------------   | --------------|
| 1. | Sayma AMC | AMC module with Kintex US FPGA, FMC, RTM and 2 SFPs | [testing #224](https://github.com/m-labs/sinara/issues/224) |   June 2017 | assembly of remaining 8|
| 2. | Sayma RTM | RTM module with 8x DAC, 8x ADC, 4 AFE + clock mezzanines| [testing #224](https://github.com/m-labs/sinara/issues/224) |  August 2017 | assembly of remaining 8 |
| 3. | Metlino | MCH Tongue 3&4 module with 3 SFPs, 2 VHDCI and Kintex US FPGA|  routing  |  June 2017 | review |
| 4. | Kasli | 3U stand-alone board with Artix FPGA and up to 8 extension modules| schematics done, funding in preparation | August 2017  | review |
| 5. | PCB_3U_BNC | 3U extension module for Kasli/VHDCI breakout with 8 BNC and LVTTL@50Ohm | tested [#187](https://github.com/m-labs/sinara/issues/187) | June 2017 | production |
| 6. | PCB_3U_DAC (Zotino) | 3U extension module for Kasli/VHDCI breakout - 40 channel +/- 12V DAC | testing [#227](https://github.com/m-labs/sinara/issues/227) | June 2017 | tests |
| 7. | PCB_3U_RJ45 |3U extension module for Kasli/VHDCI breakout - 4x RJ45 connectors each with 4 LVDS bidir ports |  tested [#187](https://github.com/m-labs/sinara/issues/187) | June 2017 | production |
| 8. | PCB_3U_SMA | 3U extension module for Kasli/VHDCI breakout with 8 SMA and LVTTL@50Ohm | proto delivered | June 2017 | tests |
| 9. | PCB_3U_VHDCI_ breakout | base module for Kasli extensions. Connects to Metlino via VHDCI | 100% tested [#187](https://github.com/m-labs/sinara/issues/187) | June 2017 | production |
| 10. | PCB_3U_ADC (Novogorny) |  3U extension module for Kasli/VHDCI breakout with multichannel ADC | testing [#226](https://github.com/m-labs/sinara/issues/226) | June 2017 | tests |
| 11. | PCB_3U_DDS (Urukul) | 3U extension module for Kasli/VHDCI breakout with single channel 1 GS/s DDS |   schematic review |  | review |
| 12. | PCB_I2C_ switch |3U extension module for Kasli/VHDCI breakout with I2C switch |  |  | review |
| 13. | PCB_AMC_SATA | adapter between Sayma AMC and several SATA ports. For test purposes and stand-alone operation | 95% tested | June 2017 | tests |
| 14. | PCB_eRTM15_ Baikal | Clock distribution module for uRFB | schematics and layout done | August 2017 | proto production |
| 15. | PCB_MCH_ mordovia | simple adapter-spacer that connects Metlino with Tongue 1 MCH | proto delivered | August 2017 | tests |
| 16. | PCB_mezzanine_ analog_allaki | AFE for Sayma RTM | schematics and layout done | August 2017 | proto production|
| 17. | PCB_mezzanine_ analog_template | AFE template/test board for Sayma RTM | testing [#216](https://github.com/m-labs/sinara/issues/216) | June 2017 | tests |
| 18. | PCB_mezzanine_ clock | clock module for Sayma RTM | Oxford project completed | September 2017 | layout |
| 19. | PCB_mezzanine_ clock_template | clock module template/test board for Sayma RTM | proto delivered | June 2017 | tests |
| 20. | PCB_RTM_ loopback | test module for Sayma AMC GTX characterisation | proto delivered | May 2017 | tests |
| 21. | 8 CH PA | 8 channel power amplifier with Ethernet interface | schematics done, firmware development, mechincal design | June 2017 | layout|