A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Pixel Data Format

![img-6.jpeg](img-6.jpeg)
Figure 8: Row Timing and FRAME_VALID/LINE_VALID Signals

# Frame Timing Formulas

Table 4: Frame Timing

|  Parameter | Name | Equation (Pixel Clocks = Master Clock) | Default Timing at 48 MHz  |
| --- | --- | --- | --- |
|  R | Active Rows | ((R0x03 + 1)/((R0x22[2-0] + 1))) (rounded up to next even number) | 1,536 pixel clocks = 32.0?s  |
|  A | Active Columns | ((R0x04 + 1)/((R0x23[2-0] + 1))) (rounded up to next even number) | 2,048 pixel clocks = 42.67?s  |
|  P1 | Frame Start Blanking 1 | 331 if R0x22[5-4] = 0, normal 673 if R0x22[5-4] = 1, Bin 2X 999 if R0x22[5-4] = 2, Bin 3X | 331pixel clocks = 6.89?s  |
|  P2 | Frame Start Blanking 2 | 38 if R0x23[5-4] = 0, normal 22if R0x23[5-4] = 1, Bin 2X 14 if R0x23[5-4] = 2, Bin 3X | 38 pixel clocks = 0.79?s  |
|  P3 | Frame End Blanking 3 | R0x05 (minimum R0x05 value = 21) | 142 pixel clocks = 2.96?s  |
|  Q | Horizontal Blanking | P1 + P2 + P3 | 511 pixel clocks = 10.65?s  |
|  P4 | Shutter Overhead | R0x0C + 316 x (R0x23[5-4] +1) | 316 pixel clocks = 6.58?s  |
|  \( ^\dagger \)ROW | RowTime | The greater of: (A + Q) or (P1+ P4) | 2,559 pixel clocks = 53.31?s  |
|  V | Vertical Blanking | (R0x06 + 1) x \( ^\dagger \)ROW | 66,534 pixel clocks = 1.39ms  |
|  \( ^\dagger \)FV | Frame Valid Time | R x \( ^\dagger \)ROW | 3,930,624 pixel clocks = 81.89ms  |
|  \( ^\dagger \)FRAME | Total Frame Time | The greater of: ((65536 x R0x08 + R0x09) x \( ^\dagger \)ROW) or (\( ^\dagger \)FV + V) | 3,997,158 pixel clocks = 83.27ms  |

PDF:3682685119/Source:9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.