A

Aptina

IMAGING

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Electrical Specifications

Table 14: Two-Wire Serial Bus Characteristics

|  Symbol | Definition | Condition | Min | Typ | Max | Unit  |
| --- | --- | --- | --- | --- | --- | --- |
|  \( ^\mathrm{T} \)SCLK | Serial interface input clock frequency | - | - | - | 1.2 | MHz  |
|  \( ^\mathrm{T} \)SCLK | Serial Input clock period | - | - | - | 83.3 | μsec  |
|   | SCLK Duty Cycle | - | 20 | 50 | 79 | %  |
|  tr_sclk | SCLK rise time |  | - | 173.4 | - | ns  |
|  tf_sclk | SCLK fall time |  | - | 64.2 | - | ns  |
|  tr_sdat | SDATA rise time |  | - | 172.6 | - | ns  |
|  tf_sdat | SDATA fall time |  | - | 63 | - | ns  |
|  \( ^\mathrm{T} \)SRTH | Start hold time | WRITE/READ | 100 | 145.8 | 200 | ns  |
|  \( ^\mathrm{T} \)SDH | SDATA hold time | WRITE | 0 | 0 | 0 | ns  |
|  \( ^\mathrm{T} \)SDS | SDATA setup time | WRITE | 0 | 0 | 0 | ns  |
|  \( ^\mathrm{T} \)SHAW | SDATA hold to ACK | WRITE | 580 | 623 | 680 | ns  |
|  \( ^\mathrm{T} \)AHSW | ACK hold to SDATA | WRITE | 580 | 623 | 680 | ns  |
|  \( ^\mathrm{T} \)STPS | Stop setup time | WRITE/READ | 0 | 0 | 0 | ns  |
|  \( ^\mathrm{T} \)STPH | Stop hold time | WRITE/READ | 0 | 0 | 0 | ns  |
|  \( ^\mathrm{T} \)SHAR | SDATA hold to ACK | READ | 580 | 623 | 680 | ns  |
|  \( ^\mathrm{T} \)AHSR | ACK hold to SDATA | READ | 580 | 623 | 680 | ns  |
|  \( ^\mathrm{T} \)SDHR | SDATA hold | READ | 0 | 0 | 0 | ns  |
|  \( ^\mathrm{T} \)SDSR | SDATA setup | READ | 0 | 0 | 0 | ns  |

# I/O Timing

By default, the MT9T031 launches pixel data, FRAME_VALID and LINE_VALID with the rising edge of PIXCLK. The expectation is that the user captures DOUT[11:0], FRAME_VALID and LINE_VALID using the falling edge of PIXCLK. See Figure 22 and Table 15 for I/O Timing (AC) characteristics.

![img-19.jpeg](img-19.jpeg)
Figure 22: I/O Timing Diagram

PDF:3682685119/Source:9830567334

MT9T031_DS·Rev.E5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.