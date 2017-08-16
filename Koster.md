# Koster camera link extension

Koster is a Camera Link extension module.

## Specification

Discussed in Issue <https://github.com/m-labs/sinara/issues/156> and
<https://github.com/m-labs/artiq/issues/595>.

Target would be somthing like the [Andor iXon Ultra/Life EMCCD 888/897](http://www.andor.com/pdfs/specifications/Andor_iXon_ULTRA_EMCCD_Specifications.pdf).

Or [Andor X3](https://www.nikoninstruments.com/content/download/14521/329658/file/Andor_iXon3_EMCCD_BrochureA.pdf).

See also Andor Technical Note [iXon Ultra Camera Link Output for Direct Data
Access](http://www.andor.com/LearningPdf.aspx?id=133).

**Note** that on the Andor cameras the serial control link is not implemented.

The interface would be 3-tap (a.k.a. *Base*) Camera Link with SDR-26 (Shrunk D
Ribbon) or MDR-26 (Miniature Delta Ribbon) depending on what that camera
actually has. Connector on the dumb adapter board could be chosen for space as there are plenty of adapter cables (MDR-SDR from 3M) available.

Signal standard is already LVDS.
The extension module should be dumb adapters.

## EEM mapping

Base CameraLink Will consume one EEM (EEM-A) and needs IOSERDES and CC on one pin.
Medium and Full CameraLink would require one more EEM (EEM-B and EEM-C) each.

* XCLK (EEM-A-0)
* X0 to X3 (EEM-A-1 to 4)
* Control 0-2 (EEM-A-5 to 7)

* YCLK (EEM-B-0)
* Y0 to Y3 (EEM-B-1 to 4)
* Tx/Rx: maybe Serial UART (EEM-B-5 and 6)
* Control 3 (EEM-C-7)

* ZCLK (EEM-C-0)
* Z0 to Z3 (EEM-C-1 to 4)
* EEM-C-5 to 7 unused

## Gateware concept

* ROI engines
* TBD

## TBD

* Frame format recognition or metadata synchronization with camera.
* RTIO input design/data availability
* Any need for full-frame data
