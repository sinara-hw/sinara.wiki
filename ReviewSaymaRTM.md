<!--
# Usage instructions
* Use this wiki page to perform the review so we can track changes (not possible for a single issue comment).
* Add yourself to the reviewers list below.
* Add your review items to the list below.
* Do the review. Use [[SchematicsReviewChecklist]] as a guide
* Create issues for larger problems or when you foresee a longer discussion or when you would like to be notified of changes. Reference them here. Add labels to the issues. Assign them to somebody.
* Keep each item here **really** short.
* You may mark items by priority/severity. Use these like like the issue priority labels.
  * !: critical
  * +: important
  * =: normal
  * -: low
  * ?: question
  * ~: note
* The schematics editor/author may reply to items here indenting his reply one level.

```
  * ! Add a 150 V power supply [#44](../issues/44) (jordens)
    * But that conflicts with µTCA/µRTM standard (gkasprow)
      * Ok then not. (jordens)
```
*** -->


# Design Review: Sayma RTM

* Tracking issue: [#45](../issues/45)
* [Milestone](../milestone/6)
* Commit ID: [06928c87](../tree/06928c87)
* Schematics PDF:
  * [Sayma_RTM.pdf](../raw/06928c87/ARTIQ_EE/Sayma_RTM.pdf)
  * [Sayma_AMC.pdf](../raw/06928c87/ARTIQ_EE/Sayma_AMC.pdf)
<!-- * Layout PDF: []() -->
<!-- * BOM PDF: []() -->
* Date started: 2016-11-01
* Retargetted: (fabc55eb->06928c87): 2016-11-07
* Date finished:

## Reviewers

* [gkasprow](/gkasprow)
* [jordens](/jordens) ([[work in progress|ReviewSaymaRTM-jordens]])
* [harty](/hartytp)

## Schematics

### Schematics pages

#### ALL
  * ! Basic metadata missing from schematics, make href boxes invisible [#44](../issues/44) (jordens)

#### ADC inputs (pages 2 and 23)

  * ! Add input filters and clipping [#38](../issues/38). (jordens)

#### Clocking (page 6)
  * ! Driving the HMC7044: implement [#40](../issues/40) regarding OSCIN. CLKIN0/RFSYNCIN can stay that way. CLKIN1/FIN needs to be the GHz clock output from the clock mezzanine, not 100 MHz. (jordens)
  * ! Make sure that SYSREF is matched to **its** CLK (a.k.a. DEVICECLK) to better than 100 ps. (jordens)
  * + RFB reference clock connections [#53] (harty)
  * + EXT_100M_REF_IN connections  [#54] (harty)
  * + 100MHz clock mux [#55] (harty)
  * - Clock network RF test points for debugging [#56] (harty)

#### Analog mezzanine power supplies (page 11)

  * ! Power decoupling caps [#37](../issues/37) (jordens)

### BOM

## Layout

### Power planes

### Clocks

### High speed lines

### FPGAs

### IOs

### Rest of layout