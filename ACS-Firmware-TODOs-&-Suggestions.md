# Current Feedback

# Speed Control

# CAN Control and Data Flow

# Error Detection and Correction
## Invalid CAN Commands
## SPI Transactions
Error detection/correction should be added to ensure integrity of data transfers between the encoder and microcontroller. However an important consideration to make when implementing this feature are the performance tradeoffs and what impact that has on closed loop control. To limit the performance impact, a suggestion is to periodically run error detection algorithms on a random data transfer reading.  

# Timer Controlled ADC Reading and Speed Calculation