A

Aptina

IMAGING

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor Serial Bus Description

Analog offset = Bit[8:0] x 1 LSB

The 1 LSB value in the formula is an estimate amount. It deviates from 1 LSB with process variation.

## Black Level

R0x49

Digital offset is applied such that the average black level of a frame in a resulting image equals the value of this register. This adjustment happens after black level calibration.

## Reset

This register is used to reset the sensor registers to their default, power-up state. To reset the MT9T031, first write a "1" into bit 0 of this register to put the MT9T031 in reset mode, then write a "0" into bit 0 to resume operation.

Another way to reset the sensor is through the RESET# (pin 10) – by pulling the RESET# signal to 0V.

The reset operation is an asynchronous reset and the sensor remains in reset as long as RESET# signal = 0V. In both methods of reset, the sensor register settings returns to their default states.

## Standby Control and Chip Enable

There are two steps required to put the sensor in standby mode:

1. Through the two-wire serial interface program R0x07 Bit[1] = 0. This stops the sensor readout and powers down analog circuitry of the sensor. The sensor stays in standby mode until the user reprograms R0x07 Bit[1] = 1.
2. Set STANDBY (pin 7) to HIGH.

## Serial Bus Description

Registers are written to and read from the MT9T031 through the two-wire serial interface bus. The MT9T031 is a serial interface slave and is controlled by the serial clock (SCLK), which is driven by the serial interface master. Data is transferred into and out of the MT9T031 through the serial data (SDATA) line. The SDATA line is pulled up to 3.3V off-chip by a 1.5KΩ resistor. Either the slave or master device can pull the SDATA line down—the serial interface protocol determines which device is allowed to pull the SDATA line down at any given time.

## Protocol

The two-wire serial defines several different transmission codes, as follows:

- a start bit
- the slave device 8-bit address
- a(n) (no) acknowledge bit
- an 8-bit message
- a stop bit

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.