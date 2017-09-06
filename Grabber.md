# Grabber camera link extension

Grabber is a Camera Link extension module.

This project is currently being specified.

Lead is with Christian's Hannover/PTB group.

Time frame estimate is January 2018.

## Board drawing
![](https://github.com/m-labs/sinara/blob/master/Drawings/CamLink.PNG)

## Specification

Previously discussed in [#156](https://github.com/m-labs/sinara/issues/156) and
[#595](https://github.com/m-labs/artiq/issues/595).

Target would be somthing like:

* [Andor iXon Ultra/Life EMCCD 888/897](http://www.andor.com/pdfs/specifications/Andor_iXon_ULTRA_EMCCD_Specifications.pdf)
* [Andor X3](https://www.nikoninstruments.com/content/download/14521/329658/file/Andor_iXon3_EMCCD_BrochureA.pdf).

See also Andor Technical Note [iXon Ultra Camera Link Output for Direct Data
Access](http://www.andor.com/LearningPdf.aspx?id=133).

## Overview

[CameraLink](https://en.wikipedia.org/wiki/Camera_Link) is an output of digital cameras that emits the already digitized pixel data at high speed and low latency before it is transferred over USB or Ethernet.

A **Base** CameraLink has a clock, four data, four control and two serial
communications lines. The clock and data lines carry the frame data. They also
carry FVAL/DVAL/LVAL (frame, data, line valid flags to describe the shape of
the frame and validity of the data). Maximum clock frequency is 85 MHz, line rate on the data lines is 85 MHz * 7 = 595 MHz. We expect that this will survive at least 20 cm of ribbon wire and two IDC connectors.

Andor cameras only run at 40 MHz clock. That's a 270 MHz line rate and 40 MHz pixel clock (the 16 bits/pixel are just zero padded to 24 bits).

The control lines can be used for various purposes (e.g. triggering) and the serial
communication link can configure and monitor the camera.
The serial link could even be translated to I2C freeing up two more pins.

**Note** that on the Andor cameras the serial control link is not implemented and the use of the control lines is unknown.

**Medium** or **Full** CameraLinks use more clock and data lines. We could
support them transparently each level occupying one additional EEM connector.

The interface would be 3-tap (a.k.a. *Base*) Camera Link with MDR-26 (Miniature Delta Ribbon). There is also SDR-26 (Shrunk D Ribbon) with a smaller connector. If the space on the board is limited, one could choose SDR as there are MDR-SDR cables readily available.

Signal standard is LVDS.
The extension module should be a dumb adapter.

## EEM mapping

Base CameraLink Will consume one EEM (EEM-A) and needs IOSERDES and CC on one pin.
Medium and Full CameraLink would require one more EEM (EEM-B and EEM-C) each.

* EEM-A (Base minus Control 3 and Serial Comm)
  * XCLK (EEM-A-0)
  * X0 to X3 (EEM-A-1 to 4)
  * Control 0-2 (EEM-A-5 to 7)
* EEM-B (Medium and Control 3)
  * YCLK (EEM-B-0)
  * Y0 to Y3 (EEM-B-1 to 4)
  * Tx/Rx: Serial (EEM-B-5 and 6)
  * Control 3 (EEM-B-7)
* EEM-C (Full)
  * ZCLK (EEM-C-0)
  * Z0 to Z3 (EEM-C-1 to 4)
  * EEM-C-5 to 7 unused

**Note** Do not bother with EEM-C/Full if there are space constraints or if the
connector costs anything.

**Note** Do not bother with moving the serial comm link to I2C as there seems
to be little use given that it's dead on the cameras targetted.

**Note** Optionally make the choice what to put on the high 3 pins of EEM-A
(Rx/Tx/CTRL0 or CTRL0/CTRL1/CTRL2) configurable with 0R jumpers.

**Note** Do not bother with power over Camera Link.

## Gateware concept

* Needs 1:7 PLL on the clock input for the 1:7 SERDES.
* As this is a special mode of operation for an EEM port it will be either a "non-standard" bitstream or the CameraLink EEM will only be supported on one EEM port on the standard bitstream.
* The full frame data would be ~16 Mbit. We don't want to store that on FPGA nor
  do we want to build the DRAM writer for it. Full frame data is also readily
  available on the "standard" link (USB or Ethernet) through the computer and
  e.g. Andor SDK, and a good shim layer in Python (Oxford?). For alignment, ion finding and definition of the ROIs use the computer.
* The gateware will automatically discover the frame dimensions from
  FVAL/LVAL/DVAL and run/clear row/column coordinate counters accordingly.
* To process the data, it is streamed through and N>=32 "ROI engines" gate on the
  rectangular regions they describe and accumulate pixel values. The resulting
  N values are pushed as RTIO input events.
* The ROI engines sensitivity areas are configured through a single RTIO port
  (or even through slower non-RTIO/out-of-band means).
* The RTIO input submission is gated by the "frame gate", analogous to the TTL
  input gate. This allows suppression of spurious input events e.g.
  during alignment or cleaning frames.
* The kernel CPU can use the N values to perform the usual dark frame
  subtraction and otherwise handle the data.

