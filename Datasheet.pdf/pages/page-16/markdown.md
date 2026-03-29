A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor Sensor Core Register Descriptions

# Sensor Core Register Descriptions

Table 6: Core Registers

|  Reg. # | Bits | Default | Name  |
| --- | --- | --- | --- |
|  R0 R0x00 | 15:0 | 0x1621 | Chip Version (RO)  |
|   |  Chip version.  |   |   |
|  R1 R0x01 | 15:0 | 0x0014 | Row Start (RW)  |
|   |  The first row to be read out, excluding any dark rows that may be read. To window the image down, set this register to the starting “Y” value. Setting a value less than 20 is not recommended because the dark rows should be read using R0x22.  |   |   |
|  R2 R0x02 | 15:0 | 0x0020 | Column Start (RW)  |
|   |  The first column to be read out, excluding dark columns that may be read. To window the image down, set this register to the starting X value. Setting a value below 96 is not recommended because readout of dark columns should be controlled by R0x22.  |   |   |
|  R3 R0x03 | 15:0 | 0x05FF | Row Size (RW)  |
|   |  Number of rows in the image to be read out, excluding any dark rows or border rows that may be read. The minimum supported value is 2.  |   |   |
|  R4 R0x04 | 15:0 | 0x07FF | Column Size (RW)  |
|   |  Number of columns in the image to be read out, excluding any dark columns or border columns that may be read. The minimum supported value is 17.  |   |   |
|  R5 R0x05 | 15:0 | 0x008E | Horizontal Blanking (RW)  |
|   |  Horizontal Blank—default = 0x008E (142 pixels). Minimum value = 0x0015 (21).  |   |   |
|  R6 R0x06 | 15:0 | 0x0019 | Vertical Blanking (RW)  |
|   |  Vertical Blank—default = 0x0019 (25 rows). Minimum value = 0x0003 (3).  |   |   |
|  R7 R0x07 | 15:0 | 0x0002 | Output Control (RW)  |
|   |  15 | 0x0000 | Reserved  |
|   |  14 | 0x0000 | Reserved  |
|   |  13:9 | X | Reserved  |
|   |  8 | 0x0000 | Reserved  |
|   |  7 | X | Reserved  |
|   |  6 | 0x0000 | Override pixel data Override pixel data. 0 = normal operation. 1 = output programmed test data (see R0x32). First valid columns will output contents of test data register; second columns will output inverted data. Third columns will output noninverted data, fourth inverted, etc.  |
|   |  5:4 | 0x0000 | Reserved  |
|   |  3 | 0x0000 | Reserved  |
|   |  2 | 0x0000 | Reserved  |
|   |  1 | 0x0001 | Chip Enable Chip Enable. 1 = normal operation. 0 = sensor readout is stopped and analog control signals are put in a state which draws minimal power.  |
|   |  0 | 0x0000 | Sync changes Synchronize changes. 0 = normal operation, update changes to registers that affect image brightness (integration time, shutter delay, gain, horizontal and vertical blank, window size, row/column skip, or row mirror) at the next frame boundary. 1 = do not update any changes to these settings until this bit is returned to “0.”  |
|  This register controls various features of the output format for the sensor.  |   |   |   |

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.