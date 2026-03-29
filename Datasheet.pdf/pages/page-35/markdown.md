A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Feature Description

# Gain Settings

R0x2B, R0x2C, R0x2D, R0x2E, and R0x35

The analog programmable gain stage consists of two stages of gain circuitry that operate in a pipelined manner. The first stage of gain has programmable gain of 1 or 2 while the second stage of gain has programmable gain of 1 to 4 with steps of 0.125 for a maximum analog gain of 8. The gain settings can be independently adjusted for the colors of Green1, Blue, Red, and Green2 and are programmed through R0x2B, R0x2C, R0x2D, and R0x2E, respectively. The gain may also be adjusted globally through R0x35. The first stage of gain is set by Bit(6), while the second stage gain is set by Bit(5-0). The gain is individually controllable for each color in the Bayer pattern as follows:

Analog Gain &lt;= 8:

$$
\text{Gain} = (\text{Bit}[6] + 1) \times (\text{Bit}[5:0] \times 0.125)
$$

Digital Gain = 1 + Bit[14:8]/8

Total Gain = Analog Gain x Digital Gain

Since Bit[6] of the gain registers are multiplicative factors for the gain settings, there are alternative ways of achieving certain gains. Some settings offer superior noise performance to others, despite the same overall gain, as shown in Table 13.

Table 13: Gain Increment Settings

|  Nominal Gain | Increments | Recommended Settings  |
| --- | --- | --- |
|  1 to 4.000 | 0.125 | 0x0008 to 0x0020  |
|  4.25 to 8.00 | 0.25 | 0x0051 to 0x0060  |
|  9.0 to 128.0 | 1.0 | 0x0160 to 0x7860  |

# Black Level Calibration

R0x5D, and R0x5F

The digitized black level of the MT9T031 sensor potentially varies with temperature or gain setting changes. The MT9T031 sensor allows the user the flexibility of automatic black level calibration or manual black level control.

# Manual Black Level Calibration

R0x60, R0x61, R0x62, R0x63, and R0x64

The programmable analog offset stage corrects for analog offset that might be present in the analog signal. The user would need to program R0x62 appropriately to enable the analog offset correction. The analog offset settings can be independently adjusted for the colors of Green1, Green2, Red and Blue and are programmed through R0x60, R0x61, R0x63 and R0x64 respectively. Bit[8] of R0x60, R0x61, R0x63 and R0x64 (these registers have two's complement representation) determines the sign of the analog offset. Bit[8] = 1 makes the analog correction negative instead of positive.

The lower 8 bits (Bit[7:0]) determine the absolute value of the analog offset to be corrected and Bit[8] determines the sign of the correction. When Bit[8] is "1", the sign of the correction is negative and vice versa. The analog value of the correction relative to the analog gain stage can be determined from the following formula:

PDF:3682685119/Source:9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.