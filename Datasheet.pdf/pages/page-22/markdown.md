A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor Sensor Core Register Descriptions

Table 6: Core Registers (Continued)

|  Reg. # | Bits | Default | Name  |
| --- | --- | --- | --- |
|  R99 R0x63 | 15:0 | 0x0020 | Red Offset (RW)  |
|   |  Analog calibration offset for red pixels, represented as a two's complement signed 8-bit value (if bit 8 is clear, the offset is positive and the magnitude is given by bits 7:0. If bit 8 is set, the offset is negative and the magnitude is given by not([7:0]) + 1). If R0x60[0] = 0, this register is R/O and returns the current value computed by the black level calibration algorithm. If R0x60[0] = 1, this register is R/W and can be used to manually set the calibration offset.  |   |   |
|  R100 R0x64 | 15:0 | 0x0020 | Blue Offset (RW)  |
|   |  Analog calibration offset for blue pixels, represented as a two's complement signed 8-bit value (if bit 8 is clear, the offset is positive and the magnitude is given by bits 7:0. If bit 8 is set, the offset is negative and the magnitude is given by not ([7:0]) + 1). If R0x60[0] = 0, this register is R/O and returns the current value computed by the black level calibration algorithm. If R0x60[0] = 1, this register is R/W and can be used to set the calibration offset manually.  |   |   |
|  R248 R0xF8 | 15:0 | 0x0001 | Chip Enable (RW)  |
|   |  15:2 | X | Reserved  |
|   |  1 | 0x0000 | Synchronize changes Mirrors the functionality of R0x07 bit 0 (Synchronize changes). 0 = normal operation, update changes to registers that affect image brightness (integration time, integration delay, gain, horizontal and vertical blank, window size, row/column skip, or row/column mirror) at the next frame boundary. 1 = do not update any changes to these settings until this bit is returned to “0.”  |
|   |  0 | 0x0001 | CE Mirrors the functionality of R0x07 bit 1,(Chip Enable). 1 = normal operation. 0 = stop sensor read out. When this is returned to “1,” sensor read out restarts at the starting row in a new frame.  |
|  R255 R0xFF | 15:0 | 0x1621 | Chip Version (RO)  |
|   |  Chip version.  |   |   |

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.