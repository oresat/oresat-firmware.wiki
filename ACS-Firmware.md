# Overview
The firmware of the ACS system is a state machine built upon the ChibiOS platform. The state machine is implemented to properly separate and control the reaction wheel sub systems and the magnetorquer sub systems. This allows us to give proper commands and avoid accidental commands or errors from being present, as a state will only accept the commands it is expecting (TODO, maybe move some of this to the ChibiOS section). The general firmware design started from the ground up on the F0 STM32 platform, with ChibiOS as the bedrock (TODO better word). ChibiOS was chosen due to OreSat design heritage, and the F0 platform was chosen due to OreSat design heritage and project requirements (TODO suggestions?) for the Capstone.

# ChibiOS
ChibiOS is a lightweight embedded real time operating system. It was chosen for it’s compatibility with the STM32 platform as well as OreSat design heritage and experience. Additionally, ChibiOS has included drivers for each relevant subsystem we are using, such as SPI, ADC, PWM. Due to the open nature of ChibiOS, these drivers have the potential to be modified for our purposes if needed.

# Subsystems
## ADC
### Overview
The ADC subsystem is an analog to digital converter which is taking input from the current feedback from both the STSPIN230 and STSPIN250. A voltage is read in, caused by a varying current from motor operation across a known resistor value. Refer to “link here to hardware section” for the circuit. This voltage reading will eventually be used to determine motor health, and to inform the operation of the motors, modifying relevant variables on the fly to achieve maximum torque and smooth functioning. 
### Operation and Configuration
To use, an ADCDriver object must be created and configured. The configuration is done via the ADCConversionGroup structure, which allows you to specify what channel the conversion takes place in, a callback for the end of the conversion, and error callback, the resolution of the conversion, as well as the sampling rate. You can also specify if a single conversion is to be done, or a continuously running conversion. With either a single or continuous, you can have the driver do a burst of ADC conversions.
Once the config structure is filled with the desired options, a call to adcStart() will initialize the driver. adcStartConversion() is then used to begin the conversion with the current settings specified.w
Currently, the readings are done and no choices are made from the results. Current feedback was put as a lower priority component of the conclusion of our capstone, but remains as a TODO. A further improvement would be to wrap up the ADC conversion into a timer, to maximize performance, and reduce the impact of callback interrupts impacting other systems.

## SPI
### Overview
The SPI subsystem provides a value representing current position of the bldc rotor. The hardware decided to provide this information is the AS5047P magnetic position encoder.  The encoders magnetic sensors determine rotor position and convert the reading into a 14 bit value for the microcontroller. The data is sent serially via SPI, using unidirectional communication. In unidirectional SPI communication,  the dynamic angle error register is selected which provides measurements at the request of the microcontroller via chip select and SPI clock pins to serially shift data.  To have the pins select and clock in data appropriately, the Chibios SPI driver is used. 
### Operation and Configuration
To use the SPI driver, valid parameters must be given to a structure of SPIConfig type. The structure will be used to update values contained in SPI Control 1 and 2 registers. Masking the contents of SPI control register 1 allows us to control baud rate and adjust timing of data bits. For proper operation, the encoder datasheet specifies baud rate must be under 10 MHz while output of data must occur on the second clock transition. Therefore, the appropriate bits are set to limit baud rate while setting the Clock Phase (CPHA) bit.  Lastly, masking the contents of SPI control register 2 allows us to adjust the data transfer size. Since data transfers are 16 bits, we mask the register to set data transfer lengths of 16 bits. Upon having a valid configuration structure, a series of Chibios function calls will be made to extract 1 frame of 16 bits from the encoder when needed. To have the most up to date position value, a thread is used to periodically update current motor position. 
## PWM
### Overview
The Pulse Width Modulation subsystem provides digital input to the STSPIN230 and STSPIN250 motor drivers and is critical for motor control. The PWM driver of ChibiOS allows the ability to adjust PWM frequency, period, and duty cycle. To configure the PWM driver, the configuration structure PWMConfig must be populated upon activating the driver.  Each PWM configuration assigns a frequency, period, and period callback function. The configuration also provides means to produce PWM output signals via 4 channels. Each channel is capable of producing its complementary output as well. Configurations needed to drive the STSPIN230 and STSPIN250 differ because of the methods used to drive the actuators.

### Operation and Configuration
## CAN
### Overview
### Operation and Configuration
# State Machine
# Board Operating Procedure