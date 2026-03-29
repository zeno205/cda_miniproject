A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor Electrical Specifications

Table 15: I/O Timing Characteristics

|  Symbol | Definition | Conditions | Min | Typ | Max | Units  |
| --- | --- | --- | --- | --- | --- | --- |
|  \( ^\mathrm{T} \) EXTCLK1 | Input clock frequency |  | 1 | - | 48 | MHz  |
|  \( ^\mathrm{T} \) EXTCLK1 | Input clock period |  | 1000 | - | 20.8 | ns  |
|  \( ^\mathrm{T}R \) | Input clock rising edge slew rate |  | - | 4 | - | V/ns  |
|  \( ^\mathrm{T}F \) | Input clock falling edge slew rate |  | - | 4 | - | V/ns  |
|  \( ^\mathrm{T}RP \) | Pixclk rising edge slew rate |  | - | 4 | - | V/ns  |
|  \( ^\mathrm{T}FP \) | Pixclk falling edge slew rate |  | - | 4 | - | V/ns  |
|   | Clock duty cycle |  | 40 | 50 | 60 | %  |
|  \( ^\mathrm{T}JITTER \) | Input clock jitter 48 MHz |  | - | 306 | - | ps  |
|  \( ^\mathrm{T}CP \) | EXTCLK to PIXCLK propagation delay | Nominal voltages | - | 5 | - | ns  |
|  \( ^\mathrm{T}PIXCLK \) | PIXCLK frequency | Default | 1 | - | 48 | MHz  |
|  \( ^\mathrm{T}PD \) | PIXCLK to data valid | Default | 0.6 | 4.02 | 8.8 | ns  |
|  \( ^\mathrm{T}PFH \) | PIXCLK to FV HIGH | Default | 1.0 | 3.98 | 7.6 | ns  |
|  \( ^\mathrm{T}PLH \) | PIXCLK to LV HIGH | Default | 1.1 | 4.08 | 6.8 | ns  |
|  \( ^\mathrm{T}PFL \) | PIXCLK to FV LOW | Default | 1.1 | 4.08 | 6.8 | ns  |
|  \( ^\mathrm{T}PLL \) | PIXCLK to LV LOW | Default | 2.1 | 4.56 | 8.6 | ns  |
|  CLOAD | Output load capacitance |  | - | 30 | - | pF  |

$^{\mathrm{T}}\mathrm{EXTCLK} = 48\mathrm{MHz}$ $\mathrm{V_{DD}} = 3.3\mathrm{V}$ $\mathrm{VAA} = 3.3\mathrm{V}$ $\mathrm{VAAPIX} = 3.3\mathrm{V}$ $\mathrm{T_A} = 25^{\circ}\mathrm{C}$

Table 16: DC Electrical Characteristics

|  Symbol | Definition | Condition | Min | Typ | Max | Units  |
| --- | --- | --- | --- | --- | --- | --- |
|  VDD | Core digital voltage |  | 3 | 3.3 | 3.6 | V  |
|  VAA | Analog voltage |  | 3 | 3.3 | 3.6 | V  |
|  VAAPIX | Pixel supply voltage |  | 3 | 3.3 | 3.6 | V  |
|  VIH | Input high voltage |  | 1.70 |  |  | V  |
|  VIL | Input low voltage |  |  |  | 1.45 | V  |
|  IIN | Input leakage current | No Pull-up Resistor; VIN = VDD or DGND | -5 |  | 5 | μA  |
|  VOH | Output high voltage | At specified IOH | 3.3 |  |  | V  |
|  VOL | Output low voltage | At specified IOL | 0 |  | 0.3 | V  |
|  IOH | Output high current | At specified VOH |  |  | 11.5 | mA  |
|  IOL | Output low current | At specified VOL |  |  | 12.5 | mA  |
|  IOZ | Tri-state output leakage current |  |  |  | 5 | μA  |
|  IDD | Digital operating current | 0 lux, 48 MHz | 23.6 | 24 | 27.8 | mA  |
|  IAA | Analog operating current | 0 lux, 48 MHz | 44.6 | 46.0 | 54.9 | mA  |
|  IAAPIX | Pixel supply current | 0 lux, 48 MHz | 3.7 | 3.9 | 4.9 | mA  |
|  ISTDBYD | Digital standby current | Input clock disabled, 0 lux |  | 0.2 | 2.0 | μA  |
|  ISTDBYA | Analog standby current | Input clock disabled, 0 lux |  | 0.2 | 2.0 | μA  |
|  ISTDBYDA | Pixel standby current | Input clock disabled, 0 lux |  | 0.1 | 1.0 | μA  |

PDF:3682685119/Source:9830567334

MT9T031_DS·Rev.1:5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.