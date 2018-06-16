# Overview
# Block Diagram
[[images/ACS level 2 block diagram 3.2.png]]

| **System Block** | **Hardware Chosen and Reasons Why** |
| :---           | :---                          |
| Buck Converter | TPS63070 <br/>We chose this part because of oresat heritage. This component is being used elsewhere in oresat and we were recommended to use it. It is a buck-boost converter that can take a wide range of input voltage. Overall, it is a robust component. |
| BLDC Motor | What motor??? |
| BLDC Motor Driver | STSPIN 230 <br/>We chose this component for a number of reasons. Namely;  <br/> - Satisfies thermal and voltage constraints. <br/> - Small form-factor. <br/> - Half-H-Bridge control over each phase of the BLDC. <br/> - Easy interface with STM32F0. <br/> - Full Control over Phase Output. <br/> - Minimal External Components. | 
| Encoder | AS5047P <br/>The AS5047P utilizes an array of Hall effect sensors and a diametric magnet to provide a precise position reading. The sensor provides sufficient precision and provides output data in multiple convenient forms. See the datasheet for details. |
| MCU F0 | STM32F042K6 <br/>We chose this MCU because of oresat heritage. It is being used elsewhere in oresat. This MCU has a small form factor and is power efficient. | 
| CAN Transceiver | TCAN330 <br/>We were told to use this component because of oresat design heritage. The rest of oresat is using this CAN transceiver. |
| Brushed DC Motor Driver | STSPIN250 <br/> We chose this component for a number of reasons. Namely: <br/> - Satisfy thermal and voltage constraints <br/> - Small package size <br/> - Full H-Bridge control <br/> - Basic Magnitude and Phase control <br/> - Minimal External Components | 
| Magnetorquer | Still to be determined. <br/> The magnetorquer will essentially be an inductor most likely in a flat spiral orientation to save volume inside oresat. |

# Schematic
Rev1.1:
* The “flatsat” version that we manufactured and tested.
[[images/Schematic rev1.1 (page 1).PNG]]
[[images/Schematic rev1.1 (page 2).PNG]]
[[images/Schematic rev1.1 (page 3).PNG]]

Rev2:
* Minor changes. Rev2 was never manufactured. Skip and go reference Rev3.
 
Rev3:
* Rev3 was manufactured and tested.
[[images/Schematic rev3 (page 1).PNG]]
**Note:** R206 must be changed from 100kΩ to 150kΩ.
[[images/Schematic rev3 (page 2).PNG]]
[[images/Schematic rev3 (page 3).PNG]]

# Board Layout
* The design of the board layout was a significant hardware challenge due to the physical space constraints in the cubesat. Our entire system needed to fit within a volume of 10x10x4 cm. Our system needs to drive four BLDC motors and three magnetorquers. Additionally, each motor needs an encoder positioned right next to it in line with the motor’s axle. 
* Our proposed solution was to design a board that contains all the hardware needed to drive a single BLDC motor, a single magnetorquer, run the encoder, and also run the CAN communication. We’d use four of these boards to run all four BLDC motors and also the three magnetorquers. Having a single board for each BLDC motor allows us to mount the encoder directly on the board and then mount the board directly in line with the motor’s axle.
* The volume constraints drove us to create our board layouts as compact as possible.

**REV1:** <br/>The goal of REV1 was to make a very compact board as a prototype so that we could get a good idea of how much area our board will take up. REV1 ended up with an area of 42x43mm. We passed this information onto the structure team so they could start prototyping how to fit everything into the cubesat frame.

[[images/controller (rev1) (top).png]]
_Rev1: Top_
[[images/controller (rev1) (bottom).png]]
_Rev1: Bottom_

**Rev1.1:** <br/>The goal of REV1.1 was to test all the hardware components and prove that they would work when all integrated together. REV1 was manufactured and assembled. All the hardware worked as expected with only minor design errors discovered.

[[images/controller_rev1.1(flat) (top).png]]
_Rev1.1: Top_
[[images/controller_rev1.1(flat) (bottom).png]]
_Rev1.1: Bottom_

**Rev2:** <br/>The goal of REV2 was to fit the size and shape into the space constraints we received from the structure team. However, REV2 was never manufactured. It was abandoned because the design did not achieve ideal thermal contact with the frame of the cubesat. We decided to redesign the shape to have better thermal contact.

[[images/controller_rev2 (top).png]]
_Rev2: Top_
[[images/controller_rev2 (bottom).png]]
_Rev2: Bottom_

**Rev3:** <br/>We received input from the structural team which informed us that we need to redesign the shape of the board and change the locations where thermal contacts occurs. The total area of REV3 came out to be a very small 38x35mm. 

[[images/controller_rev3 (top).png]]
_Rev3: Top_
[[images/controller_rev3 (bottom).png]]
_Rev3: Bottom_ 

CAD photos for satellite mounting: 
[[images/CAD model of mounting in frame (3).png]]

[[images/CAD model of mounting in frame (4).png]]

[[images/CAD model of mounting in frame (2).png]]

[[images/CAD model of mounting in frame (8).png]]

[[images/CAD model of mounting in frame (9).png]]

# Board Stuffing SoP

Both Rev1.1 and Rev3 can have the top side fully stuffed and baked in the reflow oven.