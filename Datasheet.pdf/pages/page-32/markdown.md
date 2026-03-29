A

Aptina

IMAGING

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Feature Description

Figure 15: Bin 2-to-1: 2,048H x 1,536V (QXGA) to 1,024H x 768V (XGA)

|  Gr | R | Gr | R  |
| --- | --- | --- | --- |
|  B | Gb | B | Gb  |
|  Gr | R | Gr | R  |
|  B | Gb | B | Gb  |

Note: Grs = binning of 4 Gr[s] in a 4 x 4 window; Gbs = binning of 4 Gb[s] in a 4 x 4 window. Rs = binning of 4 R[s] in a 4 x 4 window; B[s] = binning of 4 B[s] in a 4 x 4 window.

Figure 16: Bin 3-to-1: 2,048H x 1,536V (QXGA) to 640H x 480V (VGA)

|  Gr | R | Gr | R | Gr | R  |
| --- | --- | --- | --- | --- | --- |
|  B | Gb | B | Gb | B | Gb  |
|  Gr | R | Gr | R | Gr | R  |
|  B | Gb | B | Gb | B | Gb  |
|  Gr | R | Gr | R | Gr | R  |
|  B | Gb | B | Gb | B | Gb  |

Note: Grs = binning of 9 Gr[s] in a 6 x 6 window; Gbs = binning of 9 Gb[s] in a 6 x 6 window. Rs = binning of 9 R[s] in a 6 x 6 window; Bs = binning of B[s] in a 6 x 6 window.

# Smaller Format Resolution

R0x01, R0x02, R0x03, R0x04, R0x05, R0x06, R0x22, and R0x23

With the aforementioned flexible windowing capability of the sensor, the user is able to read out different resolution formats from default of QXGA to UXGA, SXGA, XGA, SVGA, VGA, CIF, QVGA, QCIF, etc. Below are some examples of programmable register settings to obtain the estimated frame rates for the desired formats.

The user can change the values of R0x05 and R0x06 to obtain different frame rates. The field of view of the image is reduced since the programmed settings effectively reduce the read out window to the specified settings without skipping any rows or columns.

If the user only changes the register settings mentioned above without changing the row and column start address, the read out window would start from that coordinate. To read out the center of the image or any portion that is desired, the user would need to program R0x01 and R0x02, thus performing electronic panning.

To maintain the same field of view while reducing the read out resolution, the user would need to perform row and column skip. For example, if the desired read out resolution needs to be XGA (1,024H x 7,68V) instead of QXGA (2,048H x 1,536V). To maintain the same field of view, the user can select column skip 2X and row skip 2X modes. This effectively reduces the horizontal and vertical resolution by 2X for a factor of 4X reduction in overall number of pixels that are read out.

To perform this read out mode, the user would need to set the following:

R0x03 = 0x05FF

1,536V rows

R0x04 = 0x07FF

2,048H columns

R0x23 Bit[2:0] = 1

Column skip 2X--&gt; 1,024H columns read out

R0x22 Bit[2:0] = 1

Row skip 2X--&gt;768 rows read out

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.