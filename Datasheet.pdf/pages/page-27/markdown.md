A

Aptina

MECHANIC

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Feature Description

# Strobe Pulse Output

The STROBE pulse must be enabled before use by setting R0x1E [bit 9] = 1. The STROBE signal has two options for pulse length and may be selected using R0x1E [bit 10] as shown in Table 10.

Table 10: STROBE Pulse Output

|  R0x1E, Bit 10 | STROBE Pulse Width  |
| --- | --- |
|  0 | 1 row time (default)  |
|  1 | ((65536 x R0x08 + R0x09 - R) -16) x 1ROW - V  |

After the TRIGGER pulse has signaled a snapshot operation, each row of the imager array is reset in sequence to clear out any accumulated signal. Once each row of the imager is reset, the STROBE pulse is output from the imager with a length dependent upon the characteristics described above. After the STROBE pulse goes low, the imager waits 16 additional rows and then each row from the pixel array is read out. No STROBE is generated unless the shutter width is greater than the output image height plus vertical blanking.

# Global Shutter Release Snapshot Mode

R0x1E and R0x21

In addition to the standard snapshot mode, the MT9T031 has a global shutter release mode which may be combined with a mechanical shutter to achieve simultaneous exposure of all rows in the image.

Two global shutter modes are available: programmed exposure and bulb mode. In programmed exposure mode, the exposure time is dictated by {R0x08, R0x09} (Shutter Width). In bulb mode, the TRIGGER and GSHT_CTL pins are used to achieve an arbitrary exposure time.

# Programmed Exposure Mode

To use programmed exposure mode:

1. Set up snapshot mode as normal (including any STROBE preferences).
2. Set R0x21 (Read Mode 3) to 0x0003.
3. Assert (transition LOW to HIGH) the GSHT_CTL pin to reset the array. This pin must remain HIGH for 18820 PIXCLKs.
4. Negate (transition HIGH to LOW) the GSHT_CTL pin to begin the exposure. The exposure starts 1000 PIXCLKs after the falling edge of GSHT_CTL.

Note: Unlike normal snapshot mode, R0x0B (Restart) may not be used to initiate the exposure in global shutter modes.

5. Row readout begins automatically. The mechanical shutter should be closed before row read out begins. The trailing edge of STROBE (if enabled) occurs ((65536 x R0x08 + R0x09) x $^{1}$ ROW + 2000) PIXCLKs after the falling edge of GSHT_CTL. Readout of the active window starts the lesser of 16 x $^{1}$ ROW or (R0x06 + 1) x $^{1}$ ROW later.

PDF: 3682685119/Source: 9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.