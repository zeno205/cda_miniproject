A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor Sensor Core Register Descriptions

Table 6: Core Registers (Continued)

|  Reg. # | Bits | Default | Name  |
| --- | --- | --- | --- |
|  R8 R0x08 | 15:0 | 0x0000 | Shutter Width Upper (RW)  |
|   |  The most significant bits of the shutter width, which are combined with Shutter Width (R0x09). The total shutter width is therefore: ((Shutter_Width_Upper) x 65536) + Shutter_Width). This should allow a shutter width from about 50us to about 50s at default row time.  |   |   |
|  R9 R0x09 | 15:0 | 0x0619 | Shutter Width (RW)  |
|   |  Integration time in number of rows. The integration time is also influenced by the shutter delay (R0x0C) and the overhead time.  |   |   |
|  R10 R0x0A | 15:0 | 0x0000 | Pixel Clock Control (RW)  |
|   |  15 | 0x0000 | Invert Pixel Clock  |
|   |  14:11 | X | Reserved  |
|   |  10:8 | 0x0000 | Shift pixel clock  |
|   |  7 | X | Reserved  |
|   |  6:0 | 0x0000 | Divide pixel clock  |
|  R11 R0x0B | 15:0 | 0x0000 | Frame Restart (RW)  |
|   |  Setting bit 0 to "1" of R0x0B will cause the sensor to abandon the readout of the current frame and restart from the first row. This register automatically resets itself to 0x0000 after the frame restart. The first frame after this event is considered to be a "bad frame" (see description for R0x20, bit 0).  |   |   |
|  R12 R0x0C | 15:0 | 0x0000 | Shutter Delay (RW)  |
|   |  The amount of time from the end of the sampling sequence to the beginning of the pixel reset sequence. If the value in this register exceeds the row time, the reset of the row does not complete before the associated row is sampled, and the sensor does not generate an image. A programmed value of N reduces the integration time by (N/2) pixel clock periods in low power mode and by N pixel clock periods in full power mode.  |   |   |
|  R13 R0x0D | 15:0 | 0x0000 | Reset (RW)  |
|   |  Setting this bit will put the sensor into reset mode, which will set the sensor to its default power-up state. Clearing this bit will resume normal operation.  |   |   |
|  R30 R0x1E | 15:0 | 0xC040 | Read Mode 1 (RW)  |
|   |  15 | 0x0001 | Reserved  |
|   |  14 | 0x0001 | Reserved  |
|   |  13 | 0x0000 | Reserved  |
|   |  12 | 0x0000 | Reserved  |
|   |  11 | 0x0000 | Strobe override Strobe Override—default is 0 (strobe signal created by digital logic). 1 = override strobe signal (strobe signal is set high when this bit is set, low when this bit is set low. It is assumed that strobe enable is set to "0" if strobe override is being used).  |

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.