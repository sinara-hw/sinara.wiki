- discussion about hardware status is tracked in Issue [#131](https://github.com/m-labs/sinara/issues/131)
- v0.1: WUT packing list [#97](https://github.com/m-labs/sinara/issues/97)
- v0.1: shopping list for labs testing hardware [#21](https://github.com/m-labs/sinara/issues/21)
- discussion of distribution of v1.0 hardware [#14](https://github.com/m-labs/sinara/issues/14)


|No  | Board name    | Board description | Board status/activity |  Execution date  | Next activity |
| ---| ------------- | ------------      | --------------        | --------------   | --------------|
| 1. | Sayma AMC | AMC module with Kintex US FPGA, FMC, RTM and 2 SFPs | proto production, delivery ~25 May |   May 2017 | testing|
| 2. | Sayma RTM | RTM module with 8x DAC, 8x ADC, 4 AFE + clock mezzanines| proto production, delivery ~25 May |  May 2017 | testing |
| 3. | Metlino | MCH Tongue 3&4 module with 3 SFPs, 2 VHDCI and Kintex US FPGA|  routing  |  May 2017 | review |
| 4. | Kasli | 3U stand-alone board with Artix FPGA and up to 8 extension modules| schematics done, funding in preparation | May 2017  | review |
| 5. | PCB_3U_BNC | 3U extension module for Kasli/VHDCI breakout with 8 BNC and LVTTL@50Ohm | tested [#187](https://github.com/m-labs/sinara/issues/187) | May 2017 | thermal tests |
| 6. | PCB_3U_DAC | 3U extension module for Kasli/VHDCI breakout - 40 channel +/- 12V DAC | Schematics & layout done | May 2017 | proto production |
| 7. | PCB_3U_RJ45 |3U extension module for Kasli/VHDCI breakout - 4x RJ45 connectors each with 4 LVDS bidir ports |  tested [#187](https://github.com/m-labs/sinara/issues/187) | March 2017 | thermal tests |
| 8. | PCB_3U_SMA | 3U extension module for Kasli/VHDCI breakout with 8 SMA and LVTTL@50Ohm | Schematics & layout done | May2017 | review |
| 9. | PCB_3U_VHDCI_ breakout | base module for Kasli extensions. Connects to Metlino via VHDCI | proto delivered | March 2017 | tests |
| 10. | PCB_3U_ADC |  3U extension module for Kasli/VHDCI breakout with multichannel ADC | Schematics & layout done | May 2017 | proto production |
| 11. | PCB_3U_DDS | 3U extension module for Kasli/VHDCI breakout with single channel 1 GS/s DDS |   funding in preparation |  | review |
| 12. | PCB_I2C_ switch |3U extension module for Kasli/VHDCI breakout with I2C switch |  |  | review |
| 13. | PCB_AMC_SATA | adapter between Sayma AMC and several SATA ports. For test purposes and stand-alone operation | proto delivered | March 2017 | tests |
| 14. | PCB_eRTM15_ Baikal | Clock distribution module for uRFB | schematics and layout done | May 2017 | review |
| 15. | PCB_MCH_ mordovia | simple adapter-spacer that connects Metlino with Tongue 1 MCH | proto delivered | March 2017 | delivery |
| 16. | PCB_mezzanine_ analog_allaki | AFE for Sayma RTM | schematics and layout done | May2017 | review|
| 17. | PCB_mezzanine_ analog_template | AFE template/test board for Sayma RTM | proto delivered | March 2017 | tests |
| 18. | PCB_mezzanine_ clock | clock module for Sayma RTM | not started | ?? | review |
| 19. | PCB_mezzanine_ clock_template | clock module template/test board for Sayma RTM | proto delivered | March 2017 | tests |
| 20. | PCB_RTM_ loopback | test module for Sayma AMC GTX characterisation | proto delivered | March 2017 | tests |
| 21. | 8 CH PA | 8 channel power amplifier with Ethernet interface | schematics done, firmware development | May 2017 | layout|