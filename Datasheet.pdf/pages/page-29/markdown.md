A

Aptina

MEQING

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Feature Description

Table 12: Skip and Bin Modes

|  Register Bit | Skip/Bin Modes | Readouts  |
| --- | --- | --- |
|  R0x23 |  |   |
|  Bit[2-0] | No column skip | col0, col1, col2, col3, col4, col5, etc.  |
|   |  Column skip 2X | col0, col1, col4, col5, col8, col9, etc.  |
|   |  Column skip 3X | col0, col1, col16, col7, col12, col13 etc.  |
|   |  Column skip 4X | col0, col1, col8, col9, col16, col17, etc.  |
|   |  Column skip 8X | col0, col1, col16, col17, col32, col33, etc.  |
|  Bit[5-4] | Column Bin 2X | Binning of 2 adjacent same-color pixels in a 4x4 window  |
|   |  Column Bin 3X | Binning of 3 pixel of each color plane in a 6x6 window  |
|  R0x22 |  |   |
|  Bit[2-0] | No row skip | row0, row1, row2, row3, row4, row5, etc.  |
|   |  Row skip 2X | row0, row1, row4, row5, row8, row9, etc.  |
|   |  Row skip 3X | row0, row1, row6, row7, row12, row13, etc.  |
|   |  Row skip 4X | row0, row1, row8, row9, row16, row17, etc.  |
|   |  Row skip 8X | row0, row1, row16, row17, row32, row33, etc.  |
|  Bit[5-4] | Row bin 2X | Binning of 2 pixel of each color plane in a 4x4 window  |
|   |  Row bin 3x | Binning of 3 pixel of each color plane in a 6x6 window  |

Note: Column and row skip modes 1x through 8x are available on the MT9T031. Also, the read outs shown assume column start and row start addresses are both "0".

![img-9.jpeg](img-9.jpeg)
Figure 11: Column Skip 2X; Row Skip 2X Enabled

PDF:3682685119/Source:9830567334

MT9T031_DS·Rev.E5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.