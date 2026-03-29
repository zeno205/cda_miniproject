A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Feature Description

# Pixel Integration Time Control

R0x09 and R0x0C

The integration time of the pixel is the amount of time the pixels are set to collect charge generated from light. The user can change the integration time of the sensor by programming R0x09. The value of R0x09 sets the number of row time for integration. The sensor also supports sub-row integration time for fine control of pixel integration time.

The formula for calculating the pixel integration time is (reference Table 4 on page 12 for P1 description):

$$
\mathrm {I N T} = (6 5 5 3 6 \times \mathrm {R 0 x 0 8} + \mathrm {R 0 x 0 9}) \times \mathrm {R O W} - \mathrm {R 0 x 0 C} - \mathrm {P 1} + 1 3 2
$$

Typically, the value of R0x09 is limited to the number of rows per frame (which includes vertical blanking rows), such that the frame rate is not affected by the integration time. However, if R0x09 is increased beyond the total number of rows per frame, then additional blanking rows are added as needed.

While the user can adjust the integration time to the desired value according to the aforementioned formula, not all integration times may be desired under certain lighting conditions. If the light source has a flicker component, then the integration time needs to be set properly to avoid banding in the image.

Under 60Hz flicker, the integration time must be a multiple of 1/120 of a second to avoid flicker. Under 50Hz flicker, the integration time must be a multiple of 1/100 of a second to avoid flicker.

# Snapshot Mode and Flash Control

R0x1E, STROBE pin and TRIGGER pin

## Setting up for Snapshot Mode

Snapshot mode must be enabled before use by setting bit 8 = "1" of R0x1E. There are two important signals used for snapshot mode: TRIGGER and STROBE. The TRIGGER signal initiates the start of a single frame capture and STROBE is an output pulse that may be used to turn on a flash and/or activate a mechanical shutter.

## Triggering A Snapshot

The TRIGGER signal required for starting a frame capture may be generated in the following two ways:

1. External TRIGGER Pulse
Pin 8 is a digital input that may be used to supply an external trigger signal input. The snapshot operation begins after the TRIGGER pulse transitions from a HIGH to LOW state.

2. TRIGGER from Register Setting
A second method for triggering a snapshot is by setting bit 0 = 1 of R0x0B (Restart). This register automatically returns bit 0 to "0" after the TRIGGER is initiated. This bit does not need to be reset by the user after use.

PDF:3682685119/Source:9830567334

MT9T031_DS - Rev.E 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.