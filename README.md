### Summary Overview
Check the files `CSD MiniProject Spring 2026_page-*.jpg` for full project prompt
**The Project:**
You are tasked with designing the system architecture for a basic digital camera. This is a "pen-and-paper" project, meaning you will not write any code (Verilog, C, etc.) or physically build the device. Instead, you are acting as a **System Architect**. You will define how pre-existing hardware blocks communicate with each other to form a functional product.

**The Constraints & Requirements:**
*   **Sensor (Given):** Aptina MT9T031 1/2-inch 3-Mp Digital Image Sensor.
*   **Resolution:** Must capture at least 1,024 x 1,024 pixels (~1 Megapixel).
*   **Storage:** Must store *several* images in internal memory (you choose the memory).
*   **Interface:** Must be able to upload images to a PC (you choose the interface).
*   **Controller:** You must conceptualize the central "brain" connecting these parts (e.g., an FPGA).
*   **Budget:** The total Bill of Materials (BOM) for the main components must be under $200.

**The Deliverable:**
A PDF design report following a strict template and page limits, detailing the specifications, selected components, pinouts, timing diagrams, state machines, and cost analysis.

---

### System Design Workflow & Validation Steps

To tackle this like a professional hardware designer, you shouldn't just answer the questions linearly. You need to follow a top-down system design workflow. Here are the detailed steps and how to validate them:

#### Step 1: Requirements Engineering & Feature Definition
Before picking parts, a designer must define exactly what the system needs to do.
*   **The Work:** Analyze the core requirements (capture, store, transfer). Then, conceptually invent additional features to make your product stand out (as requested in Task 1). This could be "Burst Mode" (taking 5 pictures in 1 second), "Image Compression," or "Auto-Exposure."
*   **Validation:** 
    *   *Sanity Check:* Does your minimum specification meet the 1024 x 1024 resolution rule? 
    *   *Traceability:* Are all features you imagined theoretically possible with a basic sensor, a controller, and memory? (e.g., don't suggest an internet-connected cloud sync if you aren't adding a Wi-Fi module).

#### Step 2: Component Sourcing & Budgeting (Bill of Materials)
You have the sensor, but you need the rest of the hardware. 
*   **The Work:** Go to a supplier like Digi-Key (as the professor suggested). 
    *   *Memory:* Find an SRAM, DRAM, or Flash chip. *Design thought:* If a 1024x1024 image at 8-bits per pixel is ~1MB, to store "several" (let's say 10) images, you need at least 10MB of memory. Search for a memory chip that fits this.
    *   *PC Interface:* Choose a standard communication IC. An FTDI chip (for USB to serial/FIFO) or a simple Bluetooth module are great choices.
    *   *Controller:* Select a budget-friendly FPGA (like a low-end AMD/Xilinx Spartan or Lattice iCE40) that has enough pins to connect all these chips.
*   **Validation:**
    *   *Budget Check:* Do the prices of the Sensor + FPGA + Memory + Interface equal less than $200?
    *   *Capacity Check:* Do the math on your memory capacity. Prove in your report that the chosen chip can hold at least two 1024x1024 images.

#### Step 3: Interface Definition (Pin Mapping)
A system designer doesn't design the transistors inside the chip; they design the wires *between* the chips.
*   **The Work:** Look at the datasheet for the MT9T031 sensor. Find the exact names of the output pins (e.g., `PIXCLK`, `FRAME_VALID`, `LINE_VALID`, `DOUT[11:0]`). Map these pins to your chosen FPGA controller. Do the same for your Memory (Address bus, Data bus, Read/Write Enable) and PC Interface.
*   **Validation:**
    *   *I/O Count:* Add up all the pins needed for the sensor, memory, and PC interface. Does the FPGA you chose in Step 2 have enough physical GPIO (General Purpose Input/Output) pins to support this? If not, you must pick a different FPGA or use a serialized bus.

#### Step 4: Timing & Throughput Analysis
Connecting the wires isn't enough; the data has to flow at the right speed.
*   **The Work:** Extract the timing diagrams from the last few pages of the sensor datasheet. You need to understand how the sensor outputs a pixel. It usually outputs data synchronized to a pixel clock (`PIXCLK`), using `LINE_VALID` to indicate a row of pixels and `FRAME_VALID` to indicate a whole image. You must analyze the timing diagrams of your chosen memory component to see its setup and hold times for reading and writing.
*   **Validation:**
    *   *Bandwidth Check:* If the sensor outputs data at a specific clock rate (e.g., 24 MHz), is your memory chip fast enough to receive and write that data without dropping pixels? You must compare the max output speed of the sensor to the min write cycle time of the memory.

#### Step 5: High-Level Controller Design (Finite State Machine)
The FPGA needs a "brain" to coordinate everything.
*   **The Work:** Draw a Finite State Machine (FSM) bubble diagram for the Camera Controller. It doesn't need HDL code, just the logical states. 
    *   *Example States:* `IDLE` $\rightarrow$ User presses button $\rightarrow$ `INIT_SENSOR` $\rightarrow$ `WAIT_FOR_FRAME_VALID` $\rightarrow$ `CAPTURE_PIXELS_TO_RAM` $\rightarrow$ `FRAME_DONE` $\rightarrow$ `IDLE`.
    *   Add another state path for when the PC requests the images: `IDLE` $\rightarrow$ `READ_RAM` $\rightarrow$ `SEND_TO_USB` $\rightarrow$ `IDLE`.
*   **Validation:**
    *   *Edge-case Walkthrough:* Mentally (or on paper) trace what happens if the user presses the shutter button *while* the camera is uploading to the PC. Does your FSM handle this gracefully (e.g., ignore the button, or queue the action), or does it crash?

#### Step 6: Documentation and Final Review
*   **The Work:** Compile all the above steps into the provided template. Extract the most important 1-3 pages of the datasheets (pinouts, timing diagrams) and paste them in, being careful not to exceed the page limits mentioned in the lecture. Create a final table showing the BOM and cost.
*   **Validation:**
    *   *Rubric Check:* Go through the "Tasks" list (1 through 8) in the prompt one by one. Check them off. Did you answer *why* you chose the memory? Did you clearly state the inputs/outputs of the controller block? 
    *   *Format Check:* Ensure you have not exceeded the strict page limits (e.g., max 1 page for Part 1, max 3 pages for Part 2).
