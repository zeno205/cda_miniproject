A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor Sensor Core Register Descriptions

Table 6: Core Registers (Continued)

|  Reg. # | Bits | Default | Name  |
| --- | --- | --- | --- |
|  R34 R0x22 | 15:0 | 0x0000 | Row Address Mode (RW)  |
|   |  15 | X | Reserved  |
|   |  14:12 | 0x0000 | Reserved  |
|   |  11 | X | Reserved  |
|   |  10:8 | 0x0000 | Reserved  |
|   |  7 | X | Reserved  |
|   |  6:4 | 0x0000 | Reserved  |
|   |  3 | X | Reserved  |
|   |  2:0 | 0x0000 | Row Skip Row Skip—the number of row-pairs to skip for every row read. For example, “0” means read every row pair. “1” is skip 2X; 2 is skip 3X, etc. If Row Bin is non-zero, this should be set to the interval between the first rows in each bin. For full binning, Row Skip equals Row Bin.  |
|  R35 R0x23 | 15:0 | 0x0000 | Column Address Mode (RW)  |
|   |  15:11 | X | Reserved  |
|   |  10:8 | 0x0000 | Reserved  |
|   |  7:6 | X | Reserved  |
|   |  5:4 | 0x0000 | Column Bin, Column Bin—the number of columns to be addressed per column read out minus one. Zero will produce standard 1:1 read out. A value of “1” will produce Bin 2X; “2” would be Bin 3X. Note: Column start address value must be a multiple of R0x23 [5-4] + 1.  |
|   |  3 | X | Reserved  |
|   |  2:0 | 0x0000 | Column Skip Column Skip—the number of column-pairs to skip for every pair read. Zero means read every column. “1” means skip one pair for every pair read (Skip 2X); 2 means skip 2 pairs for every pair read (Skip 3X) etc.  |
|  R43 R0x02B | 15:0 | 0x0008 | Green1 Gain (RW)  |
|   |  15 | X | Reserved  |
|   |  14:8 | 0x0000 | Digital Green1 Gain Green1 digital gain—default = 0x00 (0) = 1x gain.  |
|   |  7 | X | Reserved  |
|   |  6 | 0x0000 | Double Green1 Gain Green1 analog gain—default = 0x08 (8) = 1x gain.  |
|   |  5:0 | 0x0008 | Green1 Gain Value Green1 analog gain—default = 0x08 (8) = 1x gain.  |
|  R44 R0x2C | 15:0 | 0x0008 | Blue Gain (RW)  |
|   |  15 | X | Reserved  |
|   |  14:8 | 0x0000 | Digital Blue Gain Blue digital gain—default = 0x00 (0) = 1x gain.  |
|   |  7 | X | Reserved  |
|   |  6 | 0x0000 | Double Blue Gain Blue analog gain—default = 0x08 (8) = 1x gain.  |
|   |  5:0 | 0x0008 | Blue Gain Value Blue analog gain—default = 0x08 (8) = 1x gain.  |

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.