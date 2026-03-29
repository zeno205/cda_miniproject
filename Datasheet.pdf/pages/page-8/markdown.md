A

Aptina

IMAGING

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

General Description

![img-2.jpeg](img-2.jpeg)
Figure 3: 48-Pin CLCC

Table 3: Pin Descriptions

|  Pin Numbers | Symbol | Type | Description  |
| --- | --- | --- | --- |
|  7 | STANDBY | Input | Standby: activates (HIGH) standby mode, disables analog bias circuitry for power saving mode.  |
|  8 | TRIGGER | Input | Trigger: activates (HIGH) snapshot sequence.  |
|  10 | RESET# | Input | Reset: activates (LOW) asynchronous reset of sensor. All registers assume factory defaults.  |
|  13 | OE# | Input | Output enable: OE# when HIGH, places outputs DOUT[9:0], FRAME_VALID, LINE_VALID,PIXCLK,and STROBE into a tri-state configuration.  |
|  29 | EXTCLK | Input | Clock in: master clock into sensor (48 MHz maximum).  |
|  46 | SCLK | Input | Serial clock: clock for serial interface.  |
|  12 | GSHT_CTL | Input | Global shutter control.  |
|  45 | SDATA | I/O | Serial data: serial data bus, requires 1.5KΩ resistor to 3.3V for pull-up.  |
|  24, 25, 26, 27,28, 32, 33, 34,35, 36 | DOUT[9:0] | Output | Data out: pixel data output bit 0, DOUT[9] (MSB), DOUT[0] (LSB).  |
|  31 | PIXCLK | Output | Pixel clock: pixel data outputs are valid during falling edge of this clock. Frequency = (master clock).  |
|  39 | STROBE | Output | Strobe: output is pulsed HIGH to indicate sensor reset operation of pixel array has completed.  |
|  40 | LINE_VALID | Output | Line valid: output is pulsed HIGH during line of selectable valid pixel data (see R0x20 for options).  |
|  41 | FRAME_VALID | Output | Frame valid: output is pulsed HIGH during frame of valid pixel data.  |
|  1 | VAAPIX | Supply | Analog pixel power: provide power supply for pixel array, 3.3V ±0.3V.  |
|  4, 22, 37 | VDD | Supply | Digital power: provide power supply for digital block, 3.3V ±0.3V.  |

PDF:3682685119/Source:9830567334

MT9T031_DS·Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.