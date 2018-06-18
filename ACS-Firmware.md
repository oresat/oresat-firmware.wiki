# Overview
The Attitude Control System firmware is a state machine based on the ChibiOS platform. The ACS system receives commands from the CAN bus, which can cause a state change, or change the behavior and parameters depending on the current state. The state machine controls which ACS system is being actuated, to make sure they are mutually exclusive between the Reaction Wheel and Magnetorquer. Once a reaction has begun to spin, based off of the CAN messages received to get it into the proper state, an encoder provides us position feedback via SPI, that allows us to navigate through the LUT containing PWM duty cycle values that describe one period of the sin signals used to control the BLDC motors.

If you are looking for the hardware information, start with the Readme located [here.](https://github.com/oresat/oresat-acs-board/)

# ACS State Machine
The ACS Mealy state machine locks the disparate functionality of the ACS into exclusive paths of execution and prevents the possibility of unwanted functions from being executed. The state transition tables are implemented using arrays to construct rules with a state being associated with an allowed next state and a pointer to a corresponding function. For example, {ST_INIT,   EV_RDY,   &state_rdy} creates a rule that allows the transition from state ST_INIT to ST_READY when the event EV_RDY is detected and calls the state_ready function to handle the transition.

## State Machine Diagram
[[images/ACS Firmware State Machine.png]]

## State Table
|State|Valid Next State|Function Called|
|:-----:|:--------------:|:---------------:|
|INIT   |RDY             |state_rdy        |
|INIT   |OFF             |state_off        |
|RDY    |RW              |state_rw         |
|RDY    |MTQR            |state_mtqr       |
|RDY    |OFF             |state_off        |
|RW     |RDY             |state_rdy        |
|MTQR   |RDY             |state_rdy        |

# ChibiOS
ChibiOS is a lightweight embedded real time operating system. It was chosen for it’s compatibility with the STM32 platform as well as OreSat design heritage and experience. Additionally, ChibiOS has included drivers for each relevant subsystem we are using, such as SPI, ADC, PWM. Due to the open nature of ChibiOS, these drivers have the potential to be modified for our purposes if needed.

A link to general ChibiOS documentation [ChibiOS](http://www.chibios.org/dokuwiki/doku.php?id=chibios:documentation:start)

A link to the Hardware Abstraction Layer documentation, which contains all of the ChibiOS documentation for the drivers we used [ChibiOS HAL](http://chibios.sourceforge.net/docs3/hal/index.html)

# Subsystems


## ADC
TODO add links to doxygen hopefully, mostly for config structures
### Overview
The ADC subsystem is an analog to digital converter which is taking input from the current feedback from both the STSPIN230 and STSPIN250. A voltage is read in, caused by a varying current from motor operation across a known resistor value. Refer to “link here to hardware section” for the circuit. This voltage reading will eventually be used to determine motor health, and to inform the operation of the motors, modifying relevant variables on the fly to achieve maximum torque and smooth functioning. 


### Operation and Configuration
To use, an ADCDriver object must be created and configured. The configuration is done via the ADCConversionGroup structure, which allows you to specify what channel the conversion takes place in, a callback for the end of the conversion, and error callback, the resolution of the conversion, as well as the sampling rate. You can also specify if a single conversion is to be done, or a continuously running conversion. With either a single or continuous, you can have the driver do a burst of ADC conversions.
Once the config structure is filled with the desired options, a call to adcStart() will initialize the driver. adcStartConversion() is then used to begin the conversion with the current settings specified.w
Currently, the readings are done and no choices are made from the results. Current feedback was put as a lower priority component of the conclusion of our capstone, but remains as a TODO. A further improvement would be to wrap up the ADC conversion into a timer, to maximize performance, and reduce the impact of callback interrupts impacting other systems.

To see the ADC configuration structure, go [here.](http://oresat.org/ACS-Capstone-2018/firmware-doc/bldc_8c.html#a549e94c7059274211bc3c24cc11ecf6c)
## SPI
### Overview
The SPI subsystem provides a value representing current position of the bldc rotor. The hardware decided to provide this information is the AS5047P magnetic position encoder.  The encoders magnetic sensors determine rotor position and convert the reading into a 14 bit value for the microcontroller. The data is sent serially via SPI, using unidirectional communication. In unidirectional SPI communication,  the dynamic angle error register is selected which provides measurements at the request of the microcontroller via chip select and SPI clock pins to serially shift data.  To have the pins select and clock in data appropriately, the Chibios SPI driver is used. 


### Operation and Configuration
To use the SPI driver, valid parameters must be given to a structure of SPIConfig type. The structure will be used to update values contained in SPI Control 1 and 2 registers. Masking the contents of SPI control register 1 allows us to control baud rate and adjust timing of data bits. For proper operation, the encoder datasheet specifies baud rate must be under 10 MHz while output of data must occur on the second clock transition. Therefore, the appropriate bits are set to limit baud rate while setting the Clock Phase (CPHA) bit.  Lastly, masking the contents of SPI control register 2 allows us to adjust the data transfer size. Since data transfers are 16 bits, we mask the register to set data transfer lengths of 16 bits. Upon having a valid configuration structure, a series of Chibios function calls will be made to extract 1 frame of 16 bits from the encoder when needed. To have the most up to date position value, a thread is used to periodically update current motor position. 

SPI config structure is [here.](http://oresat.org/ACS-Capstone-2018/firmware-doc/bldc_8h.html#ad7e91275a3910c1ad03aa008b2c3e880)

## PWM
### Overview
The Pulse Width Modulation subsystem provides digital input to the BLDC and magnetorquer motor drivers and is critical for motor control. The PWM driver of ChibiOS allows the ability to adjust PWM frequency, period, and duty cycle. 
The PWM driver is used to create the sin signals used to drive the BLDC motors. This is done by giving the driver a duty cycle percentage from 0% to 100% in a pattern that follows a sin function. Due to processing limitations, this is done by advancing through a LUT containing these values.


### Operation and Configuration
The configuration structure PWMConfig must be populated before activating the driver.  Each PWM configuration assigns a frequency, period, and period callback function. The configuration also provides means to produce PWM output signals via 4 channels; each capable of producing a complementary output. Configurations needed to drive the STSPIN230 and STSPIN250 differ because of the methods used to drive the actuators.

PWM config structure [here.](http://oresat.org/ACS-Capstone-2018/firmware-doc/bldc_8c.html#aa4548e17380df832f4d1a2ec56ba8e95)

## CAN
### Overview
CAN is the Controller Area Network bus was originally designed for use in automobiles. It allows many separate devices called nodes to reliably communicate on the same bus using differential signaling. It is useful for a critical or noisy system like a vehicle or satellite where a failed transmission could result in serious problems. The satellite as a whole will use the CAN bus to communicate between different systems.

The ACS registers two shared buffers, send and recv, with the CAN bus. The send buffer is periodically dumped onto the bus and is useful for monitoring state and health of the ACS. The recv buffer is used to receive commands from the flight computer. The ACS blocks on the recv buffer until it detects a write from the CAN bus. Once this event is detected it is handled by the ACS state machine and then blocks again until a new event on the bus is detected.

### Operation and Configuration

Every MCU in the ACS is associated with a CAN node ID. This ID is associated with messages on the CAN bus. In order for a node to process a CAN message, the ID of the node and the message must match. All other messages will be ignored by the node. A node ID is a hexadecimal value in the range of 0x00 - 0x7F that is added to an offset of 0x200. 

In order to send and receive messages on the CAN bus two buffers are required, one for placing messages on the bus and one for receiving messages from the bus. These buffers are 8-byte byte unsigned integers. These buffers must be associated with a node ID and registered with the bus using the canTPDOObjectInit and canRPDOObjectInit calls. An example of the usage is:  

   * canTPDOObjectInit(CAN_PDO_1,NODE_ID,0,0,CAN_BUF_SIZE,sendbuf);  // transmit buffer
   * canRPDOObjectInit(CAN_PDO_1,NODE_ID,CAN_BUF_SIZE,recvbuf);      // receive buffer


# Board Operating Procedure
## Build Environment

To get your build set up going, here are the tools you need to install. This assumes the only thing you have done is clone the oresat-firmware repo for the first time.
1. sudo apt install make                (this allows you to compile the code)
2. git submodule update --init          (this adds the ChibiOS submodule)
3. sudo apt install gcc-arm-none-eabi   (build dependency)
4. sudo apt install openocd             (tool allowing you to write to STM32 chips)
5. sudo apt-get install can-utils       (tool that will allow you to send CAN messages via a USB adapter)

### Board Files
Board Files are used specify hardware specific options such as pin names and functions. Depending on the revision and MCU the board file may need to be changed. All board files are located in the oresat-firmware/boards file. When switching between board files open the project Makefile and locate the line where BOARD = NAME_OF_BOARDFILE and change NAME_OF_BOARDFILE to the desired board file in oresat-firmware/boards. For example BOARD = ORESAT_ACS_V3.

## Programming a Board
1. On Rev 3, you will need a DC power supply, or a LiPo battery. If it is a power supply, supply it with 4.2V and current limit it at around 1A. Provide power to the VCC and ground to the GND pins. 

2. You will then need to connect a ST-Link programmer with the modified mini (TODO? and pictures) JTAG connector to the JTAG port on the board. 
[[images/st-link-debugger.png]]
The other side of this plugs into a USB port on your computer. 

3. Once these are all hooked up, you will need to navigate to the directory that contains the Makefile for the source you wish to load on the board. This will be one directory up from the source code, and will have a path that looks something like this "/oresat-firmware/src/f0/app-oresat-acs-1.0/". In this folder, use "make clean" to get rid of old build artifacts. Then use "make" to build and make sure it builds correctly. Once this builds successfully, use "make write" to write to the board.

4. Now, feel free to disconnect the JTAG connector from the board. Be careful not to disconnect the power or jiggle it around too much.
## Operating Through CAN
### can-utils
### Overview 
Can-utils is a Linux toolkit that provides CAN functionality via the command line.  The can-utils are used to connect to the OreSat CAN bus using a USB to CAN interface called a CANable. This CANable allows a user to send and receive can messages in a terminal.
### Operation
1. First step is to install the application. The installation process is shown in the link below:
   * https://elinux.org/Can-utils
2. Power and connect a CANable to a computer via USB.
3. To ensure no current CAN processes are executing, enter: sudo killall slcand.
4. Next, run the executable caniface.sh. Enter: ./caniface.sh
   * This executable will setup the SLCAN interface using the appropriate CAN device. (note, sudo may be needed)
5. Messages can now be sent and received.
6. To start dumping CAN messages to the terminal, enter: candump slcan0
7. Upon entering the command, CAN messages should be populating the terminal in their respective format.
8. To start sending CAN messages the cansend command is used.
   * Format cansend [interface] [node id]#[8 byte unsigned integer]
   * For example: cansend slcan0 23F#0000000000000000

## Minicom
* Overview
  * Minicom provides the ability to read messages sent from the microcontrollers serial output. To read the output, the application must be configured to read from the intended device. Minicom has been useful for debugging and testing.
* Operation
  1. To receive serial messages, PA2/PA3 of the microcontroller is programmed to provide USART functionality. 
  2. After creating a wire harness that connects to a computer via USB (example shown below), minicom may be installed by opening a terminal and entering: sudo apt-get install minicom.
[[images/Serial Debug Wire Harness.png]] <br/>
When connecting the harness, confirm that the header connecting the black wire is plugged to ground. <br/>
**NOTE: If the user is to use serial debugging while having a lipo or power supply power the board, please ensure that VCC is not making contact when connecting the headers are connected to avoid destroying either the power supply, or the connecting computers USB port.** <br/>
[[images/minicom-headers.png]]
  3. At this point, the user must find their device providing serial data under /dev. 
  4. To start minicom, the user must enter: sudo minicom -s
  5. Once the user enters the appropriate device in the configuration settings of minicom, the output may be read. 
  6. One note for using minicom to read serial output, the ChibiOS function chprintf(), which uses standard printf style formatting, will slow operation down. Each call to this takes approximately 150ms, so it can’t be used for very fast or time accurate debugging. It also shouldn’t be used in interrupt contexts, or in time critical code. 

# Motor Control
Motor control is currently achieved through changing three discrete parameters. The main limitations we faced on the F0 were a lack of memory, low processing power, and a lack of a floating point unit. Because of this, we cannot calculate our own values to construct the sin wave outputs using the PWM sub system, and instead have to rely on a LUT containing the values to feed the PWM sub system.


## Stretch
The LUT has 360 values in it, representing a full PWM period. The values in the LUT range from 0-10000, representing 0%-100% for PWM duty cycle. Due to this, LUT step 200 may have a value of 3300 representing 33%, but step 201 may have a value of 3400, representing 34%. This does not give us fine enough control for slower speeds, and the only way to achieve slow and smooth motion is to vertically stretch out the sin wave. This is the concept of stretching that was developed to achieve better control of the motor than with the repeat parameter. 
    

The current step in the LUT is calculated from the encoder feedback, and the PWM duty cycle value for it and the next step are gotten from the LUT. The actual difference in these values (usually a value of between 0-100 for 0% to 1% difference from value to value) is calculated, and divided by the desired stretch amount. Instead of immediately going to the next LUT step once the period is over, the full range in between the two current steps are given period by period until the stretch amount has been achieved.


## Repeat
Repeat is the simple act of repeating a specific step in the LUT for a certain amount of periods. This will slow the motor down, however, it can produce choppy movement and ideally should not be used. This was the first developed method to slow down the motor, but is not an option that yields good enough results to make it worth continued refinement.


## PWM Frequency
Another way to effect the speed, is to adjust the frequency of the PWM signal itself. A higher frequency means more PWM periods occur in a second, and since the advancement through the LUT occurs at the end of a PWM period, more per second speeds up or slows down the motor. This can be changed on the fly, but only a certain range of frequencies seem stable on the Rev3 board, whereas the Dev Board set up was more robust.

# TODOs and Suggestions
TODOs are tracked through Doxygen, so visit our TODO page [here](http://oresat.org/ACS-Capstone-2018/firmware-doc/todo.html).