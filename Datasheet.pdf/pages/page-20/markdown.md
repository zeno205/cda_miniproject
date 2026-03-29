A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor Sensor Core Register Descriptions

Table 6: Core Registers (Continued)

|  Reg. # | Bits | Default | Name  |
| --- | --- | --- | --- |
|  R45 R0x2D | 15:0 | 0x0008 | Red Gain (RW)  |
|   |  15 | X | Reserved  |
|   |  14:8 | 0x0000 | Digital Red Gain Red digital gain—default = 0x00 (0) = 1x gain.  |
|   |  7 | X | Reserved  |
|   |  6 | 0x0000 | Double Red Gain Red analog gain—default = 0x08 (8) = 1x gain.  |
|   |  5:0 | 0x0008 | Red Gain Value Red analog gain—default = 0x08 (8) = 1x gain.  |
|  R46 R0x2E | 15:0 | 0x0008 | Green2 Gain (RW)  |
|   |  15 | X | Reserved  |
|   |  14:8 | 0x0000 | Digital Green2 Gain Green2 digital gain—default = 0x00 (0) = 1x gain.  |
|   |  7 | X | Reserved  |
|   |  6 | 0x0000 | Double Green2 Gain Green2 analog gain—default = 0x08 (8) = 1x gain.  |
|   |  5:0 | 0x0008 | Green2 Gain Value Green2 analog gain—default = 0x08 (8) = 1x gain.  |
|  R50 R0x32 | 15:0 | 0x0000 | Test Data (RW)  |
|   |  11:2 | 0x0000 | Test Data The data inserted into the data path to produce test pattern when "Use Test Data" (R0x07, bit 6) is set. Test Data will be inserted for even columns, and the inverse will be inserted for odd columns.  |
|  R53 R0x35 | 15:0 | 0x0008 | Global Gain (RW)  |
|   |  15 | X | Reserved  |
|   |  14:8 | 0x0000 | Digital Global Gain Global digital gain—default = 0x00 (0) = 1x gain. This register can be used to set all four gains at once. When read, it will return the value stored in R0x2B.  |
|   |  7 | X | Reserved  |
|   |  6 | 0x0000 | Double Global Gain Global analog gain—default = 0x08 (8) = 1x gain.  |
|   |  5:0 | 0x0008 | Global Gain Value This register can be used to simultaneously set all four gains. When read, it returns the value stored in R0x2B.  |
|  R73 R0x49 | 15:0 | 0x00A8 | Black Level (RW)  |
|   |  Desired black level in image.  |   |   |
|  R75 R0x4B | 15:0 | 0x0028 | Row Black Default Offset (RW)  |
|  R93 R0x5D | 15:0 | 0x2D13 | BLC Delta Thresholds (RW)  |
|   |  15 | X | Reserved  |
|   |  14:8 | 0x002D | High Delta Threshold High Coarse Threshold—default = 0x2D. If the average black value for a color is higher than this value or lower than Low Coarse Threshold, the coarse mode will be activated (if enabled). Once the black level is between the High Coarse Threshold and the Low Coarse Threshold, the fine method will be used. This value should be set no lower than High Target Threshold.  |
|   |  7 | X | Reserved  |
|   |  6:0 | 0x0013 | Low Delta Threshold Low Coarse Threshold—default = 0x13. This value should be less than Low Target Threshold. See High Coarse Threshold below.  |

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.