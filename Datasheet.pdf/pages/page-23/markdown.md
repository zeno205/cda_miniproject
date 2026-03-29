A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Feature Description

# Feature Description

## Window Control

R0x01, R0x02, R0x03, and R0x04

These registers control the size of the window.

## Window Size

The default programmed window size is 2,048 columns by 1,536 rows (2,048H x 1,536V). The control logic allows the flexibility to change the window size by programming R0x03 and R0x04. R0x03 controls the window height (number of rows) and R0x04 controls the window width (number of columns). The value to be programmed in R0x03 is the desired number of rows -1. The value to be programmed in R0x04 is the desired number of columns -1.

The minimum value for R0x03 is 0x0001; for R0x04, 0x0001. Thus, the smallest window size is two columns by two rows (2H x 2V). The value of R0x03 and R0x04 must be an odd number (there can only be even number of columns). The user can program the window size to be any format desired. Table 7 shows examples of register settings to achieve various resolutions and frame rates.

Table 7: Standard Resolutions

|  Resolution | Frame Rate | Column_Size (R0x04) | Row_Size (R0x03) | Shutter Width (R0x09)  |
| --- | --- | --- | --- | --- |
|  2,048 x 1,536 QXGA | 12 fps | 2,047 | 1,535 | <1,552  |
|  1,600 x 1,200 UXGA | 20 fps | 1,599 | 1,199 | <1,216  |
|  1,280 x 1,024 SXGA | 27 fps | 1,279 | 1,023 | <1,040  |
|  1,024 x 768 XGA | 43 fps | 1,023 | 767 | <784  |
|  800 x 600 SVGA | 65 fps | 799 | 599 | <616  |
|  640 x 480 VGA | 93 fps | 639 | 479 | <496  |

Table 8: Wide Screen (16:9) Resolutions

|  Resolution | Frame Rate | Column_Size (R0x04) | Row_Size (R0x03) | Shutter Width (R0x09)  |
| --- | --- | --- | --- | --- |
|  1,920 x 1,080 HDTV | 18 fps | 1,919 | 1,079 | <1,096  |
|  1,280 x 720 HDTV | 39 fps | 1,279 | 719 | <736  |

Note: For Table 7 and Table 8 above, the settings for R0x05 (horizontal blanking) and R0x06 (vertical blanking) are 21 and 15 respectively, while all of the registers are set to default.

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.