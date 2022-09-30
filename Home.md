# Baseline Programming Information
To be written.

# General Arduino Tutorial
This folder is intended for those with little to no programming or Arduino knowledge as a quick start to some devices being used on the project.

## The Development Board
Assuming this is your first time laying eyes on an Arduino-based controller, here is a quick tour around a basic Arduino Uno. Any of this information can be easily transferred to any other type of development board:  

### The Microcontroller
<img src="https://user-images.githubusercontent.com/79154150/192012023-2956ba96-b6e4-4b34-9516-45e24894586a.png" width="300"><br />
Central to most development boards is the microcontroller itself, in this case for an Arduino Uno an Atmel ATmega328p. This is the chip that is programmed and performs all the logical operations we want. The surrounding board space is solely for interfacing easily with the chip, as we will see. The ATmega328p is a 5V logic chip that comes equipped with 13 digital pins, 6 analog pins, and a few pins for serial communication, such as UART, I2C, and SPI.<br />
<br />
For our purposes, we will never be using just the chip directly, as there is plenty of supporting circuitry that will need to be developed, and the Arduino development board already provides that functionality for us.

### The Pins
<img src="https://user-images.githubusercontent.com/79154150/192011075-582185b7-b0fd-4afd-ac69-7ff3a9a7de8d.png" width="300"><br />
First, the digital pins. These pins provide basic on or off functionality to a circuit, controlled entirely through software. They can be used to detect on or off states as well. <br />
<br />
For output, an ATmega328p will provide 5V, at a max of 40mA. This is enough power to turn on simple LED's, but should not be use to drive higher power devices like servos. Using the digital pins as outputs should be used as triggers for other parts of a circuit, such as being connected to a MOSFET, to provide higher power switching. <br />
<br />
For input, a microcontroller can sense certain ranges of voltage to be considered "high" or "low". For an ATmega328p, logical HIGH is considered whenever the input voltage is higher than 3V, while below this range it is considered a logical LOW input. Any higher input voltage than 5.5V is too high for this device, and risks damaging the pins. <br />
<br />
For interfacing with off the shelf sensors, most will state their logic values. Some may fully accept and work with 5V output logic, however others may be damaged by it. It is best to read the datasheet for the sensor to understand what logic range it can work with. <br />
<br />
Additionally, there are _analog pins_ available to use. Analog pins are most often used to receive analog input signals, from something like a potentiometer. These pins compare an input voltage to an internal reference to produce a value between 0 and 1024. The meanings behind these values are more advanced topics that are typically covered in an embedded systems class. For now, all software can just be compared against the expected ranges of these values.

### Powering the board
<img src="https://user-images.githubusercontent.com/79154150/192020971-8c6f54a7-18ea-4101-ab83-0a1c2405733e.png" width="300"><br />
Using the Arduino development board, there are a few options we have to power it:
- Plugging in a USB-B cable
- Plugging in a DC barrel jack
- Wiring an input to the Vin terminal  
<br />
For all of these methods, a range of 7V-12V must be provided for the board to function properly. Laptop power to the USB-B will be sufficient. Below 7V may not provide enough power to the board and above 12V runs the risk of damaging the board.
<br />  

## Setup/Programming the board
To program these Arduino boards, there a few things necessary to have:
- A USB-B cable
- An IDE for writing the code/uploading the code  
<br />
The IDE we will be using the Arduino IDE, as it was built to run specifically with these boards and has a plethora of libraries to make use of. There are other options that are better for programming overall, like PlatformIO, however we will stick with the basics.<br />
<br />
To download the Arduino IDE, please go to this link and follow the instructions for your OS: <a href="https://www.arduino.cc/en/software">Link</a> <br />
<br />
After the installation completes, the following screen should open:<br />
<img src="https://user-images.githubusercontent.com/79154150/193323916-6e1e32f8-ae55-4ebe-b154-9a49a6ea444c.png" width="600"><br />
<br />  

Once the IDE opens, we need to configure the settings to upload to the correct board. First, lets set the board.<br />
<br />
Assuming you are using just an Arduino Uno, go to Tools -> Board -> Arduino AVR Boards -> Arduino Uno. This will configure the IDE to upload to Arduino Uno boards. For different types of boards, like the Arduino Mega we will be using for the project, simply change the board selection to Arduino Mega or Mega 2560. <br />
<br />
**Note: This process extends to "knockoff" boards as well, like an Elegoo, as long as the chip is the same it will work**<br />
<br />
Next, we need to set the COM port our board is connected to. This will set up serial communication to upload the code to the microcontroller. To do this, go to Tools -> Ports -> Select the COM port of the board. **The COM port for the Arduino will not show up if it is not plugged in.** If multiple boards are plugged in, they will all appear on this port list, so be sure you select the correct one.<br />
<br />
To go about uploading the code to the board, there are only 2 buttons needed. In the top left of the IDE, you should see the _Compile_ and _Upload_ buttons:<br />
<img src="https://user-images.githubusercontent.com/79154150/193325522-1a621be3-5789-45e6-b0d2-c49413f51885.png" width="200"><br />
<br />
The compile button, on the left, will ensure that the code written does not break any defined rules of the language, or _syntax_. If the code is written correctly, the bottom of the screen should have the text "Done Compiling", and will output some memory usage statistics in the terminal. <br />
<br />
The upload button on the right will upload the code to the microcontroller. If it compiles properly, the functionality you wrote should be seen on the board.<br />
<br />
**Note: The upload process also recompiles the code, so if you are uploading there is no need to compile separately before hand.**
## Structure of an Arduino Program
In a fresh program, 2 functions will be already implemented for you: _setup()_ and _loop()_. These functions have pre-defined behavior specific to Arduino, and should exist in every program.<br />
<br />
**setup():** Set of code to run only once at the beginning of the program. This will run on board power-on, and never again. Often this is used to set up serial communications as well as initialize variables and other functions.
<br />
**loop():** Contains the code to run infinitely. Anything contained within the brackets of this function will run repeatedly as long as the board is powered.<br />
<br />
Your own, custom functions can be added to contain any behavior you desire. The setup and execution of these functions is covered in the Baseline Programming Information section.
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
