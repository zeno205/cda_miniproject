A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Register List and Default Values

# Register List and Default Values

*1 = always 1; 0 = always 0; d = programmable; ? = read only

Table 5: Core Registers

|  Register # Dec (Hex) | Register Description | Data Format (Binary)* | Default Value Dec (Hex) | Note  |
| --- | --- | --- | --- | --- |
|  R0(R0x00) | Chip Version | ?????????????? | 5665 (0x1621) |   |
|  R1(R0x01) | Row Start | 0000 0ddd dddd dddd | 20 (0x0014) |   |
|  R2(R0x02) | Column Start | 0000 dddd dddd dddd | 32 (0x0020) |   |
|  R3(R0x03) | Row Size | 0000 0ddd dddd dddd | 1535 (0x05FF) |   |
|  R4(R0x04) | Column Size | 0000 dddd dddd dddd | 2047 (0x07FF) |   |
|  R5(R0x05) | Horizontal Blanking | 0000 0ddd dddd dddd | 142 (0x008E) |   |
|  R6(R0x06) | Vertical Blanking | 0000 0ddd dddd dddd | 25 (0x0019) |   |
|  R7(R0x07) | Output Control | dddd dddd dddd dddd | 2 (0x0002) |   |
|  R8(R0x08) | Shutter Width Upper | 0000 0000 0000 dddd | 0 (0x0000) |   |
|  R9(R0x09) | Shutter Width | dddd dddd dddd dddd | 1561 (0x0619) |   |
|  R10(R0x0A) | Pixel Clock Control | dddd dddd dddd dddd | 0 (0x0000) |   |
|  R11(R0x0B) | Frame Restart | 0000 0000 0000 000d | 0 (0x0000) |   |
|  R12(R0x0C) | Shutter Delay | 0000 0ddd dddd dddd | 0 (0x0000) |   |
|  R13(R0x0D) | Reset | 0000 0000 0000 000d | 0 (0x0000) |   |
|  R30(R0x1E) | Read Mode 1 | dddd dddd dddd dddd | 49216 (0xC040) | 1, 2  |
|  R32(R0x20) | Read Mode 2 | dddd dddd dddd dddd | 8192 (0x2000) |   |
|  R33(R0x21) | Read Mode 3 | 0000 0000 0000 00dd | 0 (0x0000) |   |
|  R34(R0x22) | Row Address Mode | dddd dddd dddd dddd | 0 (0x0000) |   |
|  R35(R0x23) | Column Address Mode | 0000 0ddd dddd dddd | 0 (0x0000) |   |
|  R39(R0x27) | Reserved | — | 1 (0x0001) |   |
|  R41(R0x29) | Reserved | — | 1025 (0x0401) |   |
|  R43(R0x2B) | Green1 Gain | 0ddd dddd dddd dddd | 8 (0x0008) |   |
|  R44(R0x2C) | Blue Gain | 0ddd dddd dddd dddd | 8 (0x0008) |   |
|  R45(R0x2D) | Red Gain | 0ddd dddd dddd dddd | 8 (0x0008) |   |
|  R46(R0x2E) | Green2 Gain | 0ddd dddd dddd dddd | 8 (0x0008) |   |
|  R48(R0x30) | Reserved | — | 0 (0x0000) |   |
|  R50(R0x32) | Test Data | 0000 0ddd ddd dd00 | 0 (0x0000) |   |
|  R53(R0x35) | Global Gain | 0ddd dddd dddd dddd | 8 (0x0008) |   |
|  R60(R0x3C) | Reserved | — | 16 (0x0010) |   |
|  R61(R0x3D) | Reserved | — | 5 (0x0005) |   |
|  R62(R0x3E) | Reserved | — | 3 (0x0003) |   |
|  R63(R0x3F) | Reserved | — | 2 (0x0002) |   |
|  R64(R0x40) | Reserved | — | 5 (0x0005) |   |
|  R65(R0x41) | Reserved | — | 3 (0x0003) |   |
|  R66(R0x42) | Reserved | — | 3 (0x0003) |   |
|  R67(R0x43) | Reserved | — | 3 (0x0003) |   |
|  R68(R0x44) | Reserved | — | 3 (0x0003) |   |
|  R69(R0x45) | Reserved | — | 16 (0x0010) |   |
|  R70(R0x46) | Reserved | — | 16 (0x0010) |   |
|  R71(R0x47) | Reserved | — | 16 (0x0010) |   |
|  R72(R0x48) | Reserved | — | 16 (0x0010) |   |
|  R73(R0x49) | Black Level | 0000 dddd dddd dddd | 168 (0x00A8) |   |

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.