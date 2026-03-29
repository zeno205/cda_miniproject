A

Aptina

MT9T031: 1/2-Inch 3-Mp Digital Image Sensor

Two-Wire Serial Interface Sample Write and Read Sequences

# Two-Wire Serial Interface Sample Write and Read Sequences

# 16-Bit Write Sequence

A typical write sequence for writing 16 bits to a register is shown in Figure 19. A start bit given by the master, followed by the write address, starts the sequence. The image sensor then gives an acknowledge bit and expects the register address to come first, followed by the 16-bit data. After each eight-bit transfer, the image sensor gives an acknowledge bit. All 16 bits must be written before the register is updated. After 16 bits are transferred, the register address is automatically incremented so that the next 16 bits are written to the next register. The master stops writing by sending a start or stop bit.

![img-15.jpeg](img-15.jpeg)
Figure 19: Timing Diagram Showing a Write to R0x09 with the Value 0x0284

# 16-Bit Read Sequence

A typical read sequence is shown in Figure 20. First the master has to write the register address, as in a write sequence. Then a start bit and the read address specifies that a read is about to happen from the register. The master then clocks out the register data eight bits at a time. The master sends an acknowledge bit after each eight-bit transfer. The register address should be incremented after every 16 bits is transferred. The data transfer is stopped when the master sends a no-acknowledge bit.

![img-16.jpeg](img-16.jpeg)
Figure 20: Timing Diagram Showing a Read from R0x09; Returned Value 0x0284

PDF: 3682685119/Source: 9830567334

MT9T031_DS·Rev.3 5/11 EN

©2006 Aptina Imaging Corporation. All rights reserved.