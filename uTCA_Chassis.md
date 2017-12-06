List of MicroTCA chassis for use with Sinara hardware. Work in progress...

## Full 19'' chassis with RF backplane

Add parts list and links etc here for this rack.

Features:
- Room for MCH, eRTM15 and 12AMCs (?)

## Single-unit uTCA.4 chassis

Compact, low-cost rack for a single AMC + RTM, connected to an external MCH via DRTIO.
Brief specification:
- dimensions: width 10U, length = RTM+AMC, heigth: tbd
- supply: 12V external with DIN jack, there are plenty of suitable COTS AC/DC supplies
- Power switch

Interfaces:
- 4 SFPs for fat pipe and 2 SFPs for Port0 and Port 1.
- 2x RJ45 would be either RS232 ( routed to LVDS signals) or LVDS. They are mutually exclusive so using resistor placement variant we can have one or another.
- 1x RJ45 with management Ethernet port implementing IPMI. 
- LPC1764FBD100 for management. Can be not mounted for completely passive operation
- JTAG header
- 2x SMA with baluns routed to TCLKA and TCLKB
- 1x SMA routed to clock mux which selects between SMA or 100MHz internal clock. Connected to FCLK
- 2x eSATA (port 2, port 3)
- Small 4x10 LCD display connected to AMC I2C.
- The design will be based on http://creotech.pl/en/produkt/dual-amc-box-2/ with reduced functionality, weight and cost. Mechanically it would look similar, only height will be reduced by almost 50%

AMC box render: 
![](https://user-images.githubusercontent.com/4325054/33516408-a32756f6-d772-11e7-8753-f1995c0d94cd.jpg)

Real photo
![](https://github.com/m-labs/sinara/blob/master/Drawings/AMC_box_front.jpg)
   
  
