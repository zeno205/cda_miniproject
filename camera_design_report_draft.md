# Basic Digital Camera System Architecture Report

## Project Overview

This report defines a basic digital still-camera architecture built around the Aptina `MT9T031` image sensor. The assignment requires a camera that captures still images of at least `1024 x 1024`, stores several images in internal memory, uploads them to a PC, and keeps the main component cost below `$200`. The report therefore focuses on the system-level decisions the lecture emphasizes: interfaces, timing, memory choice, PC upload path, and the bill of materials.

The selected architecture is:

- image sensor: Aptina/onsemi `MT9T031` family, cited with archived orderable variant `MT9T031C12STC-DP`
- camera controller: AMD/Xilinx Spartan-6 FPGA, `XC6SLX9-2TQG144C`
- internal image memory: Micron `MT48LC8M16A2` SDR SDRAM family
- PC interface: FTDI `FT2232HL`

The agreed camera features from the team discussion are:

- single-image capture on a normal shutter press
- burst capture while the shutter button is held
- a fixed `3-second` self-timer on a shutter double-tap
- basic Bayer demosaicing after raw capture and before upload

Digital zoom, JPEG compression, LCD menus, and other consumer-camera features are intentionally excluded. They would add complexity without improving the core assignment deliverables.

---

## Part 1: Specification Analysis

### Functional Requirements

The camera must:

- capture still images at at least `1024 x 1024`
- store several images in non-removable internal memory
- upload stored images to a PC
- use a controller block that coordinates the sensor, memory, interface, and buttons
- remain below the `$200` component budget

### Product Definition

The product is a small digital still camera with three user buttons:

- `SHUTTER`
- `UPLOAD`
- `RESET`

The design is intentionally simple. It does not include a display or menu system. All richer behavior comes from controller logic, not extra interface hardware.

### Chosen Operating Point

The MT9T031 sensor can output a full `2048 x 1536` image, but this design uses a `1024 x 1024` capture window during normal operation. That operating point satisfies the assignment requirement while reducing memory usage and making burst capture practical.

The shutter behavior is fixed as follows:

- single press: capture one frame
- hold: capture consecutive frames until release or memory-full
- double-tap: arm a `3-second` timer and then capture one frame

### Additional Features

#### Burst Capture

Burst capture is implemented entirely in controller logic. Each finished frame is stored in the next available memory slot. The burst ends when:

- the shutter is released, or
- the memory is full

The design does not overwrite older frames automatically.

#### Self-Timer

The self-timer is also controller-only behavior. A shutter double-tap starts a fixed `3-second` countdown and then captures one frame.

#### Basic Demosaicing

The sensor outputs raw Bayer-pattern data. To make uploads easier to inspect on a PC, the controller performs basic Bayer interpolation after raw capture has completed. This is intentionally limited to simple demosaicing only:

- no JPEG compression
- no white balance engine
- no denoising pipeline
- no separate ISP chip

### Power Scope

The prompt does not require a battery-powered camera. However, a compact portable implementation can be added within the same budget using one LiPo cell, one charger IC, and two switching regulators. That power subsystem is included later as a bounded implementation option, not as a large extra design exercise.

---

## Part 2: Sensor Background

### Sensor Summary

The local MT9T031 datasheet identifies the device as a `1/2-inch 3-Mp digital image sensor`. Page 6 states that:

- the sensor outputs a QXGA image in its default mode at `12 fps`
- the on-chip ADC provides `10 bits per pixel`
- `FRAME_VALID`, `LINE_VALID`, and `PIXCLK` are output on dedicated pins
- the sensor can be programmed for frame size, exposure, gain, and other parameters

This makes the sensor suitable for the assignment because the controller can configure it over a slow serial bus while receiving pixel data over a direct synchronous interface.

### Resolution Fit

The project minimum is:

- `1024 x 1024 = 1,048,576` pixels

The sensor full image is:

- `2048 x 1536 = 3,145,728` pixels

So the sensor exceeds the minimum resolution by roughly a factor of three. Using a `1024 x 1024` window is therefore a valid and conservative operating choice.

### Relevant External Pins

The sensor pin table on pages 8 and 9 gives the main interface signals:

| Signal | Direction with respect to sensor | Purpose |
| --- | --- | --- |
| `DOUT[9:0]` | Output | 10-bit pixel data bus |
| `PIXCLK` | Output | Pixel clock |
| `LINE_VALID` | Output | High during valid image data for one row |
| `FRAME_VALID` | Output | High during valid image data for one frame |
| `SCLK` | Input | Two-wire serial clock |
| `SDATA` | I/O | Two-wire serial data |
| `RESET#` | Input | Asynchronous sensor reset |
| `STANDBY` | Input | Power-saving standby control |
| `OE#` | Input | Output enable for data and timing pins |
| `EXTCLK` | Input | Master clock input, `48 MHz` maximum |
| `TRIGGER` | Input | Snapshot trigger input |
| `STROBE` | Output | Optional strobe output |
| `GSHT_CTL` | Input | Global shutter control |

### Output Timing Basis

Page 11 states:

- one `10-bit` pixel datum is output every `PIXCLK` period while `LINE_VALID` is high
- `DOUT` is valid on the falling edge of `PIXCLK` in default mode

Page 41 states that the sensor launches pixel data, `FRAME_VALID`, and `LINE_VALID` on the rising edge of `PIXCLK`, and expects the user to capture them on the falling edge.

There is one wording inconsistency in the extracted text: page 41 refers to `DOUT[11:0]`, while the pin table and output-data section both describe a `10-bit` bus, `DOUT[9:0]`, and one `10-bit` pixel datum per clock. Because the pin table and the data-format section agree on `10-bit` output, this report uses a `10-bit` sensor data bus.

### Why The Sensor Is Easy To Interface

The sensor interface is straightforward because:

- pixel data is synchronous to `PIXCLK`
- valid pixels are qualified by `LINE_VALID`
- frame boundaries are qualified by `FRAME_VALID`
- configuration uses a separate low-speed two-wire serial interface

That separation makes it practical to implement the controller in a small FPGA.

---

## Part 3: Sensor And Controller Interface

### Selected Controller

The controller is the AMD/Xilinx Spartan-6 `XC6SLX9-2TQG144C`. The local DigiKey product PDF identifies it as:

- `Spartan-6 LX` FPGA
- `102` I/O
- `9152` logic cells
- `589824` total RAM bits
- `144-TQFP`
- `1.14V ~ 1.26V` supply range for the device core

This is an appropriate controller choice because the camera needs:

- enough I/O for the sensor, SDRAM, USB bridge, and buttons
- deterministic hardware timing for pixel capture
- moderate control logic for memory sequencing and button handling

It does not need a CPU-class software platform.

### Controller Responsibilities

The FPGA performs these tasks:

1. Program the sensor over `SCLK` and `SDATA`.
2. Detect single-press, hold, and double-tap shutter patterns.
3. Capture raw Bayer samples from the sensor.
4. Store frames in SDRAM.
5. Run basic demosaicing after raw capture.
6. Upload stored images through the `FT2232HL`.

### Sensor-To-FPGA Signals

| Signal | Direction at FPGA | Width | Use |
| --- | --- | --- | --- |
| `DOUT[9:0]` | Input | 10 | Raw pixel data |
| `PIXCLK` | Input | 1 | Pixel capture clock |
| `LINE_VALID` | Input | 1 | Row-valid qualifier |
| `FRAME_VALID` | Input | 1 | Frame-valid qualifier |
| `STROBE` | Input, optional | 1 | Not required in the primary capture path |

### FPGA-To-Sensor Signals

| Signal | Direction at FPGA | Width | Use |
| --- | --- | --- | --- |
| `SCLK` | Output | 1 | Sensor serial clock |
| `SDATA` | Bidirectional | 1 | Sensor serial data |
| `RESET#` | Output | 1 | Sensor reset |
| `STANDBY` | Output | 1 | Sensor standby control |
| `OE#` | Output | 1 | Sensor output enable |
| `EXTCLK` | Output | 1 | Master clock to sensor |
| `TRIGGER` | Output, optional | 1 | Available but not required in the chosen continuous-read flow |

### Capture Method

The controller uses the sensor in a continuous-read configuration. This is the simplest choice for the assignment because the controller can wait for the next clean frame boundary and then capture a complete frame without building a more complicated triggered acquisition pipeline.

The raw capture rule is:

- on each falling edge of `PIXCLK`, if `FRAME_VALID = 1` and `LINE_VALID = 1`, latch `DOUT[9:0]`
- pack the 10-bit sample into one 16-bit SDRAM word
- write the word to SDRAM

Blanking periods are used only as frame and row boundaries. They are not stored as image data.

### Controller Behavior

The public behavior is fixed as follows:

- single shutter press captures one frame
- held shutter captures repeated frames until release or memory-full
- double-tap starts a `3-second` timer and then captures one frame
- upload blocks new capture requests
- timer requests are ignored while upload is active
- burst capture stops when memory is full
- stored frames are not overwritten automatically

### Finite State Machine

```mermaid
stateDiagram-v2
    [*] --> CONFIGURE_SENSOR
    CONFIGURE_SENSOR --> IDLE: initialization complete
    IDLE --> WAIT_FRAME: single press
    IDLE --> BURST_CAPTURE: shutter held
    IDLE --> TIMER_ARMED: double-tap detected
    TIMER_ARMED --> TIMER_COUNTDOWN: timer accepted
    TIMER_COUNTDOWN --> WAIT_FRAME: 3 s elapsed
    WAIT_FRAME --> CAPTURE_LINE: FRAME_VALID=1 and LINE_VALID=1
    BURST_CAPTURE --> CAPTURE_LINE: next frame begins
    CAPTURE_LINE --> CAPTURE_LINE: valid pixels continue
    CAPTURE_LINE --> FRAME_DONE: frame complete
    FRAME_DONE --> PROCESS_FRAME: raw frame stored
    PROCESS_FRAME --> STORE_INDEX: demosaic complete or deferred
    STORE_INDEX --> BURST_CAPTURE: shutter still held and memory available
    STORE_INDEX --> IDLE: otherwise
    IDLE --> USB_UPLOAD: upload button
    USB_UPLOAD --> UPLOAD_FRAME: frame selected
    UPLOAD_FRAME --> USB_UPLOAD: more frames remain
    USB_UPLOAD --> IDLE: upload complete
```

### I/O Count Check

A practical I/O estimate is:

- sensor streaming signals: about `13` pins
- sensor configuration and control: about `6` to `7` pins
- SDRAM interface: about `38` pins
- FT2232HL FIFO interface: about `14` pins
- buttons and simple status outputs: about `4` to `6` pins

That gives roughly `75` to `78` I/O. The selected FPGA provides `102` I/O, so the design fits without requiring a serialized internal-camera bus.

---

## Part 4: Internal Memory Selection

### Selected Memory

The design uses the Micron `MT48LC8M16A2` SDR SDRAM family. The original DigiKey listing previously identified for this project, `MT48LC8M16A2P-7E:G TR`, is now marked obsolete in the local product-page PDF. DigiKey lists a same-family substitute, `MT48LC8M16A2P-6A:L TR`, at a visible unit price, so this report uses the `MT48LC8M16A2` family for the interface and timing discussion and uses the priced substitute in the BOM.

The relevant local product-page and family-datasheet facts are:

- technology: SDRAM
- organization: `8M x 16`
- total capacity: `128 Mbit`
- interface: parallel
- supply: `3.0V` to `3.6V`
- package: `54-TSOP II`

The product page for the obsolete `-7E` listing shows `133 MHz` operation and a `14 ns` write cycle time. The family datasheet also shows that the `-6A` speed grade is capable of `167 MHz`, so using a conservative `133 MHz` memory clock in this report is supported by both the older listing and the faster same-family substitute.

### Capacity Calculation

At the project image size:

- pixels per image = `1024 x 1024 = 1,048,576`
- raw depth = `10 bits/pixel`
- packed raw size = `10,485,760 bits = 1,310,720 bytes`

For simpler controller logic, each 10-bit pixel is stored in one 16-bit word:

- stored raw frame size = `1,048,576 x 16 bits = 16,777,216 bits`
- stored raw frame size = `2,097,152 bytes = 2 MiB`

The SDRAM capacity is:

- `128 Mbit = 16 MiB`

So the memory holds:

- `16 MiB / 2 MiB = 8` raw frames

That is enough to satisfy the assignment requirement to store several images and it also supports burst capture without extra storage hardware.

### Burst-Capture Limit

Burst mode ends when memory is full. In this architecture:

- maximum stored raw frames at `1024 x 1024` = `8`
- no automatic overwrite is used

This is a better fit for a first-pass academic design than circular buffering because it keeps the memory policy easy to explain and avoids unintentional data loss.

### Memory Interface

The FPGA-to-SDRAM signals are:

- address bus `A[11:0]`
- bank address `BA[1:0]`
- data bus `DQ[15:0]`
- byte masks `DQM[1:0]`
- control pins `CS#`, `RAS#`, `CAS#`, `WE#`, `CKE`, `CLK`

The basic command sequence is:

1. `ACTIVE` opens a row.
2. `WRITE` stores raw sensor data or `READ` retrieves stored data.
3. `PRECHARGE` closes the row.
4. `AUTO REFRESH` preserves stored contents during idle time.

### Bandwidth Check

The worst-case sensor stream is:

- `48 MHz` maximum `PIXCLK`
- one `10-bit` pixel each clock
- `48,000,000 x 10 bits/s = 480 Mbit/s = 60 MB/s`

The conservative memory bus peak at `133 MHz` and `16 bits` is:

- `133,000,000 x 16 bits/s = 2.128 Gbit/s = 266 MB/s`

The memory product page also lists a `14 ns` write cycle time. At the sensor maximum `48 MHz`, one pixel period is:

- `1 / 48 MHz = 20.8 ns`

So the selected SDRAM family is fast enough for the assignment-level timing argument:

- the sensor delivers one sample every `20.8 ns` at worst case
- the memory family supports a `14 ns` write cycle and far higher aggregate bus bandwidth than the incoming pixel stream

Because demosaicing happens after capture, the critical real-time path remains sensor-to-SDRAM only.

### Demosaicing Placement

The demosaicing sequence is intentionally deferred:

1. capture raw Bayer data into SDRAM
2. finish the frame
3. read the stored frame back
4. apply basic Bayer interpolation
5. upload the resulting pixel stream

This keeps image processing off the ingest critical path.

---

## Part 5: PC Interface Selection

### Selected Interface

The PC interface is the FTDI `FT2232HL`. The local FTDI product PDF identifies it as:

- USB `2.0` high-speed
- dual-channel serial/UART/FIFO/JTAG/SPI/I2C bridge
- `12 Mbaud` UART rate
- up to `40 MB/s` in synchronous FIFO mode
- `64-pin LQFP`
- `3.3V` I/O

This is a strong assignment fit because it removes the need to build a USB device core inside the FPGA.

### Why USB Is The Right Choice

USB is better than Bluetooth for this report because:

- the assignment only requires upload to a PC
- wired USB is simpler to justify and document
- the FT2232HL already supports FIFO-style FPGA communication
- the available throughput is more than enough for post-capture image upload

### FPGA-To-PC Data Path

The upload sequence is:

1. user presses `UPLOAD`
2. FPGA selects the next stored frame
3. if needed, the FPGA completes demosaicing first
4. the FPGA feeds the processed byte stream into the FT2232HL FIFO interface
5. the FT2232HL transfers the data to the PC over USB

Typical controller-side FT2232HL signals are:

- `DATA[7:0]`
- `RXF#`
- `TXE#`
- `RD#`
- `WR#`
- `OE#`

### Output Format

The output format is intentionally simple:

- no JPEG compression
- no complex file-format encoder in hardware
- uploaded data is a straightforward processed pixel stream

This keeps the design aligned with the scope of the assignment while still making the resulting images easier to inspect than raw Bayer data.

---

## Part 6: Portable Power Option

### Scope Note

The prompt does not require battery operation. This section only shows that a portable version can be supported without breaking the budget.

### Battery And Charger

The local Adafruit product PDF gives a concrete battery choice:

- `3.7 V` nominal LiPo battery
- `500 mAh`
- about `1.9 Wh`
- output range from `4.2 V` charged to cutoff near `3.0 V`

The local DigiKey product PDF gives a matching charger choice:

- `MCP73831-2ATI/MC`
- single-cell lithium-ion/polymer charger
- maximum charge current `500 mA`
- battery pack voltage `4.2 V`
- supply voltage up to `6 V`

These two parts are compatible at the assignment-discussion level: one single-cell charger and one small single-cell LiPo battery.

### Required Power Rails

The portable implementation needs:

- a regulated `3.3 V` rail for the sensor, SDRAM, FT2232HL, and FPGA I/O
- a `1.2 V` FPGA core rail

The local part PDFs support the following choices:

- `TPS63031DSKR` for the `3.3 V` rail
- `TLV62569PDDCR` for the `1.2 V` FPGA core rail

The `TPS63031DSKR` is the correct `3.3 V` regulator type for a single-cell LiPo because it is a buck-boost converter with:

- `1.8 V` to `5.5 V` input range
- fixed `3.3 V` output
- `900 mA` switch current

That is important because a LiPo cell crosses above and below `3.3 V` during normal discharge.

The `TLV62569PDDCR` is appropriate for the FPGA core rail because it is a buck regulator with:

- `2.5 V` to `5.5 V` input range
- adjustable output from `0.6 V`
- `2 A` output capability

The Spartan-6 product and electrical documents show the FPGA core operates at about `1.2 V`, specifically `1.14 V` to `1.26 V`, so the adjustable `TLV62569PDDCR` can be set to the required core voltage.

---

## Part 7: Cost Estimate

### Core Bill Of Materials

| Component | Exact Part Referenced | Role | Source In Repository | Unit Price |
| --- | --- | --- | --- | --- |
| Image sensor | `MT9T031C12STC-DP` | Camera sensor | archived LIXINC listing in local markdown | `$22.39750` |
| FPGA | `XC6SLX9-2TQG144C` | Camera controller | local DigiKey product PDF | `$35.27000` |
| SDRAM | `MT48LC8M16A2P-6A:L TR` | Internal image storage | substitute price shown on local DigiKey PDF for obsolete `MT48LC8M16A2P-7E:G TR` listing | `$6.43000` |
| USB bridge | `FT2232HL` | PC upload interface | local FTDI product PDF | `$5.10` |

**Core total:** `$69.19750`, rounded to `$69.20`

### Portable Power Add-On

| Component | Exact Part Referenced | Role | Source In Repository | Unit Price |
| --- | --- | --- | --- | --- |
| LiPo battery | Adafruit product `1578` | Portable energy source | local Adafruit product PDF | `$7.95` |
| Charger IC | `MCP73831-2ATI/MC` | Single-cell LiPo charging | local DigiKey product PDF | `$0.79` |
| `3.3 V` regulator | `TPS63031DSKR` | LiPo to regulated `3.3 V` rail | local DigiKey product PDF | `$2.14` |
| `1.2 V` regulator | `TLV62569PDDCR` | FPGA core rail | local DigiKey product PDF | `$0.24` |

**Portable power add-on total:** `$11.12`

**Battery-enabled total:** `$80.31750`, rounded to `$80.32`

### Procurement Notes

Two sourcing notes matter:

- the DigiKey listing for sensor variant `MT9T031C12STC-DP` is marked obsolete with zero stock, while the archived LIXINC listing shows a unit price and stock for the same exact part number
- the original memory listing `MT48LC8M16A2P-7E:G TR` is obsolete, so the BOM uses the same-family priced substitute `MT48LC8M16A2P-6A:L TR`

Those notes do not change the architecture. They only affect how the BOM is cited accurately.

### Budget Conclusion

Using the sourced unit prices above:

- core camera total = `$69.20`
- battery-enabled camera total = `$80.32`

Both are comfortably below the `$200` assignment limit.

---

## Requirement Check

| Requirement | Result | Justification |
| --- | --- | --- |
| At least `1024 x 1024` capture | Pass | Sensor full resolution is `2048 x 1536`, and the design uses a `1024 x 1024` window |
| Several internally stored images | Pass | `16 MiB` SDRAM stores `8` raw aligned frames |
| Upload to PC | Pass | FT2232HL provides a documented USB FIFO bridge |
| Controller clearly defined | Pass | FPGA controller role, I/O, FSM, and button behavior are specified |
| Timing discussion included | Pass | Sensor timing, memory timing, and bandwidth checks are included |
| Memory component selected | Pass | `MT48LC8M16A2` family selected, with priced substitute noted |
| PC interface selected | Pass | `FT2232HL` selected and justified |
| BOM under `$200` | Pass | sourced totals are `$69.20` core and `$80.32` portable |
| Additional features defined | Pass | burst capture, self-timer, and post-capture demosaicing are specified |

### Operating Scenarios

- single shutter press captures one frame
- held shutter captures repeated frames until release or memory-full
- double-tap starts a `3-second` countdown and then captures one frame
- `UPLOAD` transfers stored frames after capture
- upload blocks new capture requests until it finishes
- demosaicing occurs only after the raw frame is already stored

---

## References

### Prompt And Lecture

- `project_lecture_transcript.md`
- `CSD MiniProject Spring 2026_page-0001.jpg`
- `CSD MiniProject Spring 2026_page-0002.jpg`

### Sensor

- `Datasheet.pdf/pages/page-6/markdown.md`
- `Datasheet.pdf/pages/page-8/markdown.md`
- `Datasheet.pdf/pages/page-9/markdown.md`
- `Datasheet.pdf/pages/page-11/markdown.md`
- `Datasheet.pdf/pages/page-12/markdown.md`
- `Datasheet.pdf/pages/page-41/markdown.md`
- `mt9t031c12stc_dp_lixinc_product.md`
- archived source for that local markdown: `https://archive.is/7AKdm`

### FPGA

- `spartan6_family_overview_ds160.pdf`
- `spartan6_dc_switching_ds162.pdf`
- `xc6slx9_digikey_product.pdf`

### Memory

- `mt48lc8m16a2_family_datasheet.pdf`
- `mt48lc8m16a2_digikey_product.pdf`

### PC Interface

- `ft2232h_datasheet.pdf`
- `ft2232hl_product_page.pdf`

### Portable Power

- `mcp73831_datasheet.pdf`
- `mcp73831_digikey_product.pdf`
- `tps6303x_datasheet.pdf`
- `tps63031_digikey_product.pdf`
- `tlv62569_datasheet.pdf`
- `tlv62569_digikey_product.pdf`
- `lipo_3v7_500mah_pkcell_datasheet.pdf`
- `lipo_3v7_500mah_adafruit_product.pdf`
