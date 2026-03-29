A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor Sensor Core Register Descriptions

Table 6: Core Registers (Continued)

|  Reg. # | Bits | Default | Name  |
| --- | --- | --- | --- |
|  R30 R0x1E | 10 | 0x0000 | Strobe width Strobe Width—default is 0 (strobe signal width at minimum length, one row of integration time, prior to Line_Valid going high). 1 = extend strobe width (strobe signal width extends to entire time all rows are integrating; shutter width must be >= row size + vertical blanking).  |
|   |  9 | 0x0000 | Strobe enable Strobe Enable—default is 0 (no strobe signal). 1 = enable strobe (signal output from the sensor during the time all rows are integrating). See strobe width for more information.  |
|   |  8 | 0x0000 | Snap Shot Mode Snapshot Mode—default is 0 (continuous mode). 1 = enable Snapshot trigger signal can come from outside signal (trigger pin 8 on the sensor) or from serial interface register restart, i.e. programming a "1" to bit 0 of R0x0B.  |
|   |  7 | 0x0000 | Show dark columns  |
|   |  6 | 0x0001 | Noise suppression  |
|   |  5:0 | 0x0000 | Reserved  |
|  R32 R0x20 | 15:0 | 0x2000 | Read Mode 2 (RW)  |
|   |  15 | 0x0000 | Mirror row  |
|   |  14 | 0x0000 | Mirror Column  |
|   |  13 | 0x0001 | Reserved  |
|   |  12 | 0x0000 | Reserved  |
|   |  11 | 0x0000 | Read dark rows  |
|   |  10 | 0x0000 | xor line_valid 1 = LINE_VALID = "Continuous" LINE_VALID XOR FRAME_VALID. 0 = LINE_VALID determined by bit 9 (default).  |
|   |  9 | 0x0000 | Continuous line valid 1 = "Continuous" LINE_VALID (continue producing Line_Valid during vertical blanking). 0 = Normal Line_Valid (default, no Line_Valid during vertical blank).  |
|   |  8:2 | 0x0000 | Reserved  |
|   |  1 | 0x0000 | Reserved  |
|   |  0 | 0x0000 | No bad frames No bad frames—1 = output all frames (including bad frames). 0 = default, only output good frames. A bad frame is defined as the first frame following a change to: window size or position, horizontal blanking, row or column skip, or mirroring.  |
|  R33 R0x21 | 15:0 | 0x0000 | Read Mode 3 (RW)  |
|   |  15:2 | X | Reserved  |
|   |  1 | 0x0000 | Use GSHT_CTL Use GSHT_CTL—default = 0x0000. When set, the leading edge of the GSHT_CTL pad signal will be used to start the shutter sequence in snapshot mode, and the trailing edge will start the read sequence. When clear, the leading edge of the TRIGGER pad signal will be used to initiate the shutter sequence, the trailing edge of GSHT_CTL will start the exposure, and the trailing edge of the TRIGGER pad signal will be used to start the strobe and readout. Ineffective unless Snapshot (R0x1E[8]) and Global Reset are set.  |
|   |  0 | 0x0000 | Global Reset Global Reset—default = 0x0000—when set, snapshot mode will make use of the global reset — that is, the entire array will be released from reset simultaneously. Ineffective unless Snapshot (R0x1E[8]) is set.  |

PDF: 3682685119/Source: 9830567334

MT9T031_DS·Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.