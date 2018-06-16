# Overview
# Block Diagram
[[images/ACS level 2 block diagram 3.2.png]]

| **System Block** | **Hardware Chosen and Reasons Why** |
| :---           | :---                          |
| Buck Converter | TPS63070. We chose this part because of oresat heritage. This component is being used elsewhere in oresat and we were recommended to use it. It is a buck-boost converter that can take a wide range of input voltage. Overall, it is a robust component. |
| BLDC Motor | What motor??? |
| BLDC Motor Driver | - STSPIN 230. We chose this component for a number of reasons including:  
                       - Satisfies thermal and voltage constraints. 
                       - Small form-factor. 
                       - Half-H-Bridge control over each phase of the BLDC. 
                       - Easy interface with STM32F0. * Full Control over Phase Output. 
                       - Minimal External Components. | 

# Schematic
# Board Layout
# Board Stuffing SoP