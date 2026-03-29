A

Aptina

IMAGING

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Pixel Data Format

# Output Data Format

The MT9T031 image data is read out in a progressive scan. Valid image data is surrounded by horizontal blanking and vertical blanking, as shown in Figure 6. The amount of horizontal blanking and vertical blanking is programmable through R0x05 and R0x06, respectively. LINE_VALID is HIGH during the shaded region of the figure. FRAME_VALID timing is described in "Output Data Timing" on page 11.

Figure 6: Spatial Illustration of Image Readout

|  P0,0 P0,1 P0,2...P0,n-1 P0,n P1,0 P1,1 P1,2...P1,n-1 P1,n | 00 00 00 ... 00 00 00 00 00 00 ... 00 00 00  |
| --- | --- |
|  VALID IMAGE | HORIZONTAL BLANKING  |
|  Pm-1,0 Pm-1,1...Pm-1,n-1 Pm-1,n Pm,0 Pm,1...Pm,n-1 Pm,n | 00 00 00 ... 00 00 00 00 00 00 ... 00 00 00  |
|  00 00 00 ... 00 00 00 00 00 00 ... 00 00 00 | 00 00 00 ... 00 00 00 00 00 00 ... 00 00 00  |
|  VERTICAL BLANKING | VERTICAL/HORIZONTAL BLANKING  |
|  00 00 00 ... 00 00 00 00 00 00 ... 00 00 00 | 00 00 00 ... 00 00 00 00 00 00 ... 00 00 00  |

# Output Data Timing

The data output of the MT9T031 is synchronized with the PIXCLK output. When LINE_VALID is HIGH, one 10-bit pixel datum is output every PIXCLK period.

The PIXCLK can be used as a clock to latch the data. DOUT data is valid on the falling edge of PIXCLK in default mode. The PIXCLK is HIGH while master clock is HIGH and then LOW while master clock is LOW. It is continuously enabled, even during the blanking period. The parameters P, A, and Q shown in Figure 8 are defined in Table 4.

Figure 7: Timing Example of Pixel Data
![img-5.jpeg](img-5.jpeg)
P0P:3682685119/Source:9830567334
MT9T031_DS-Rev.3 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.