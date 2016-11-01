<!--
# Usage instructions
* Use this wiki page to perform the review so we can track changes (not possible for a single issue comment).
* Add yourself to the reviewers list below.
* Add your review items to the list below.
* Do the review. Use [SchematicsReviewChecklist](SchematicsReviewChecklist) as a guide
* Create issues for larger problems or when you foresee a longer discussion or when you would like to be notified of changes. Reference them here.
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
* Commit ID: [fabc55eb](https://github.com/m-labs/artiq-hardware/tree/fabc55ebf321e2c9af1e2351ea5713ab1f1bd08f)
* Schematics PDF:
  * [Sayma_RTM.pdf](https://github.com/m-labs/artiq-hardware/raw/fabc55ebf321e2c9af1e2351ea5713ab1f1bd08f/ARTIQ_EE/Sayma_RTM.pdf)
  * [Sayma_AMC.pdf](https://github.com/m-labs/artiq-hardware/raw/fabc55ebf321e2c9af1e2351ea5713ab1f1bd08f/ARTIQ_EE/Sayma_AMC.pdf)
<!-- * Layout PDF: []() -->
<!-- * BOM PDF: []() -->
* Date started: 2016-11-01
* Date finished:

## Reviewers

* [gkasprow](https://github.com/gkasprow)
* [jordens](https://github.com/gkasprow) ([work in progress](ReviewSaymaRTM-jordens))

## Schematics

### Schematics pages

#### ALL
  * ! Basic metadata missing from schematics, make href boxes invisible [#44](../issues/44) (jordens)

#### ADC inputs (pages 2 and 23)

  * ! Add input filters and clipping [#38](../issues/38). (jordens)

#### Clocking (page 5)
  * ! Driving the HMC7044: implement [#40](../issues/40) regarding OSCIN. CLKIN0/RFSYNCIN can stay that way. CLKIN1/FIN needs to be the GHz clock output from the clock mezzanine, not 100 MHz. (jordens)
  * ! Make sure that SYSREF is matched to **its** CLK (a.k.a. DEVICECLK) to better than 100 ps. (jordens)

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