A

Aptina

IMAGING

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Feature Description

# Bulb Mode

To use bulb mode:

1. Set up snapshot mode as normal (including any STROBE preferences).
2. Set R0x21 (Read Mode 3) to 0x0001.
3. Assert (transition LOW to HIGH) the GSHT_CTL pin.
4. Assert (transition LOW to HIGH) the TRIGGER pin to reset the array. This pin must remain HIGH for at least 18,820 PIXCLKs.
5. Negate (transition HIGH to LOW) the GSHT_CTL pin to begin the exposure. The exposure starts 1,000 PIXCLKs after the falling edge of GSHT_CTL.

Note: Unlike normal snapshot mode, R0x0B (Restart) may not be used to initiate the exposure in global shutter modes.

6. Negate (transition HIGH to LOW) the TRIGGER pin to begin row read out. The mechanical shutter should be closed before row read out begins. The trailing edge of STROBE (if enabled) occurs ((65536 x R0x08 + R0x09) x  $^1$ ROW) PIXCLKs after the falling edge of TRIGGER. Read out of the active window starts the lesser of 16 x  $^1$ ROW or  $(\mathrm{R0x06} + 1)$  x  $^1$ ROW later. In this mode, the shutter width (R0x08, R0x09) would normally be set to a low number, allowing row readout to start immediately after the trailing edge of TRIGGER.

# Skip and Bin Modes

Row and column skip modes use subsampling to reduce the output resolution without reducing field-of-view. The MT9T031 also has row and column binning modes, which can reduce the impact of aliasing introduced by the use of skip modes. This is achieved by the averaging of two or three adjacent rows and columns (adjacent same-color pixels). Both 2X and 3X binning modes are supported. Rows and columns can be binned independently.

Table 11: Bin and Skip Mode Resolution

|  Resolution | Frame Rate | Column_ Size (R0x04) | Row_ Size (R0x03) | Horizontal_ Blank (R0x05) | Vertical_ Blank (R0x06) | Row_ Bin (R0x22) | Row_ Skip (R0x22) | Column_ Bin (R0x23) | Column_ Skip (R0x23)  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  1,024 x 768 XGA | 34 fps | 2,047 | 1,535 | 22 | 40 | 1 | 1 | 1 | 1  |
|  800 x 600 SVGA | 50 fps | 1,599 | 1,199 | 22 | 30 | 1 | 1 | 1 | 1  |
|  640 x 480 VGA | 48 fps | 1,919 | 1,439 | 21 | 31 | 2 | 2 | 2 | 2  |

Note: Column start address value must be a multiple of R0x23 [5-4] + 1.

To use binning mode, set R0x22[5-4] (row bin) or R0x23[5-4] (column bin) to the desired reduction minus 1, as would be done for skip mode. Additionally, R0x22[2-0] (column skip) must be set no less than R0x22[5-4], and R0x23[2-0] (row skip) must be set no less than R0x23[5-4]. Row and column skip modes may be set higher than the corresponding binning modes to achieve greater reductions, but binning must be done. The different skip modes supported are between 2X and 8X in both column and row directions. The different binning modes supported are 2X and 3X. See Table 12 for register bits controlling the different bin and skip modes.

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.