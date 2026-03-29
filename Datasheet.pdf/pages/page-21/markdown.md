A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor Sensor Core Register Descriptions

Table 6: Core Registers (Continued)

|  Reg. # | Bits | Default | Name  |
| --- | --- | --- | --- |
|  R95 R0x5F | 15:0 | 0x231D | Cal Thresholds (RW)  |
|   |  15 | X | Reserved  |
|   |  14:8 | 0x0023 | High Target Upper threshold for targeted black level in ADC LSBs.  |
|   |  7 | X | Reserved  |
|   |  6:0 | 0x001D | Low Target Lower threshold for targeted black level in ADC LSBs.  |
|  R96 R0x60 | 15:0 | 0x0020 | Cal Green1 Offset (RW)  |
|   |  Analog calibration offset for green1 pixels, represented as a two's complement signed 8-bit value (if bit 8 is clear, the offset is positive and the magnitude is given by bits 7:0. If bit 8 is set, the offset is negative and the magnitude is given by not ([7:0]) + 1). If R0x60[0] = 0, this register is R/O and returns the current value computed by the black level calibration algorithm. If R0x60[0] = 1, this register is R/W and can be used to set the calibration offset manually. Green1 pixels share rows with red pixels.  |   |   |
|  R97 R0x61 | 15:0 | 0x0020 | Cal Green2 Offset (RW)  |
|   |  Analog calibration offset for green2 pixels, represented as a two's complement signed 8-bit value (if bit 8 is clear, the offset is positive and the magnitude is given by bits 7:0. If bit 8 is set, the offset is negative and the magnitude is given by not ([7:0]) + 1). If R0x60[0] = 0, this register is R/O and returns the current value computed by the black level calibration algorithm. If R0x60[0] = 1, this register is R/W and can be used to manually set the calibration offset. Green2 pixels share rows with blue pixels.  |   |   |
|  R98 R0x62 | 15:0 | 0x0000 | Black Level Calibration (RW)  |
|   |  15 | 0x0000 | Disable Fast Sample  |
|   |  14 | 0x0000 | Lock Green Calibration Lock Green Calibration—when set, only one calibration value will be used for both Green1 and Green2 channels. Default is 0, set to "0" at all times. Note: Gain for Green1 and Green2 channels must be equal for setting to be effective.  |
|  R98 R0x62 | 13 | 0x0000 | Lock Red/Blue Calibration Lock Red/Blue Calibration—when set, only one calibration value will be used for both red and blue channels. Default is 0, set to "0" at all times. Note: Gain for Red and Blue channels must be equal for setting to be effective.  |
|   |  12 | 0x0000 | Recalculate BL Recalculate Black Level—1 = start a new running digitally filtered average for the black level (this is internally reset to "0" immediately), and do a rapid sweep to find the new starting point. 0 = normal operation (default).  |
|   |  11 | 0x0000 | Disable Binary search  |
|   |  10:9 | X | Reserved  |
|   |  8 | 0x0000 | Reserved  |
|   |  7 | 0x0000 | Reserved  |
|   |  6:5 | 0x0000 | Reserved  |
|   |  4:3 | 0x0000 | Reserved  |
|   |  2 | X | Reserved  |
|   |  1 | 0x0000 | Disable calib Force/disable black level calibration. 0 = Enable Offset Correction (default). 1 = disable Offset Correction Voltage (Offset Correction Voltage = 0.0V).  |
|  0 | 0x0000 | Manual override Manual override of black level correction. 1 = override automatic black level correction with programmed values. 0 = normal operation (default).  |   |

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.