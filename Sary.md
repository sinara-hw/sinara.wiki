# Sary SPI hub

Sary is an SPI hub extension.
Status: idea. not funded.

## Specification

* Either with an actual SPI multiplexer/driver/extender (like they exist for I2C) or with a SPI-based CS decoder plus drivers, e.g. [PCA9502 8-bit I/O expander with I2C-bus/SPI interface](http://www.nxp.com/documents/data_sheet/PCA9502.pdf).
* Four-wire SPI only (no half-duplex)
* Connectors should be reliable, reasonably small, commercially available
* Connectors should power the frontend device.