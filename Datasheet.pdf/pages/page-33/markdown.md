A

Aptina

IMAGING

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Feature Description

If the user sets  $\mathrm{R0x03} = 0\mathrm{x}02\mathrm{FF}$  (768V rows),  $\mathrm{R0x04} = 0\mathrm{x}03\mathrm{FF}$  (1,024H columns), and then enable column skip 2X and row skip 2X, the effective readout resolution is  $512\mathrm{H} \times 384\mathrm{V}$ .

# Line_Valid Formats

R0x20 is used to control many aspects of the readout of the sensor. By setting Bit 9 and 10 of R0x20 the LINE_VALID signal can get three different output formats. The formats are shown in Figure 17 when reading out four rows and two vertical blanking rows. In the last format the LINE_VALID signal is the XOR between the continuously LINE_VALID signal and the FRAME_VALID signal.

![img-13.jpeg](img-13.jpeg)
Figure 17: Different LINE_VALID Formats

PDF:3682685119/Source:9830567334

MT9T031_DS·Rev.E5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.