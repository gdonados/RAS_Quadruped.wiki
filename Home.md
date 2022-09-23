# Baseline Programming Information

# General Arduino Tutorial
This folder is intended for those with little to no programming or Arduino knowledge as a quick start to some devices being used on the project.

## The Development Board
Assuming this is your first time laying eyes on an Arduino-based controller, here is a quick tour around a basic Arduino Uno. Any of this information can be easily transferred to any other type of development board:  

### The Microcontroller
<img src="https://user-images.githubusercontent.com/79154150/192012023-2956ba96-b6e4-4b34-9516-45e24894586a.png" width="300"><br />
Central to most development boards is the microcontroller itself, in this case for an Arduino Uno an Atmel ATmega328p. This is the chip that is programmed and performs all the logical operations we want. The surrounding board space is solely for interfacing easily with the chip, as we will see. The ATmega328p is a 5V logic chip that comes equipped with 13 digital pins, 6 analog pins, and a few pins for serial communication, such as UART, I2C, and SPI.<br />
For our purposes, we will never be using just the chip directly, as there is plenty of supporting circuitry that will need to be developed, and the Arduino development board already provides that functionality for us.

### The Pins
<img src="https://user-images.githubusercontent.com/79154150/192011075-582185b7-b0fd-4afd-ac69-7ff3a9a7de8d.png" width="300"><br />
First, the digital pins. These pins provide basic on or off functionality to a circuit, controlled entirely through software. They can be used to detect on or off states as well. <br />
For output, an ATmega328p will provide 5V, at a max of 40mA. This is enough power to turn on simple LED's, but should not be use to drive higher power devices like servos. Using the digital pins as outputs should be used as triggers for other parts of a circuit, such as being connected to a MOSFET, to provide higher power switching. <br />
For input, a microcontroller can sense certain ranges of voltage to be considered "high" or "low". For an ATmega328p, logical HIGH is considered whenever the input voltage is higher than 3V, while below this range it is considered a logical LOW input. Any higher input voltage than 5.5V is too high for this device, and risks damaging the pins. <br />
For interfacing with off the shelf sensors, most will state their logic values. Some may fully accept and work with 5V output logic, however others may be damaged by it. It is best to read the datasheet for the sensor to understand what logic range it can work with. <br />

### Powering the board
<img src="https://user-images.githubusercontent.com/79154150/192019419-9cc224d9-0477-432d-9fff-afe695d14cc1.png" width="300"><br />
Using the Arduino development board, there are a few options we have to power it:
- Plugging in a USB-A cable
- Plugging in a DC barrel jack
- Wiring an input to the Vin or 5V terminals 
## Setup

## Important Functions

## Programming Blink

### Test Blink

## Programming Serial

### Test Serial

## Using Libraries

## Programming Servo Movement

### Testing Servo Movement

## Using I2C Communication

## Programming IMU

### Testing IMU
