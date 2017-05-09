## ECE 387 (Embedded Systems Design): Final Project

![](https://www.epictinker.com/v/vspfiles/photos/IT-NRF24L01-2.jpg)

By Ian Baker

##### Overview
* [Introduction](https://github.com/baller4/ECE_387_Final_Project/wiki#introduction)
* [Required Parts](https://github.com/baller4/ECE_387_Final_Project/wiki#required-parts)
* [The Building Process](https://github.com/baller4/ECE_387_Final_Project/wiki#the-building-process)
    * Part 1: Testing Two Way RF Communication
    * Part 2: The Car
    * Part 3: Putting the Etch A Sketch Together
    * Part 4: Integration
* [Results](https://github.com/baller4/ECE_387_Final_Project/wiki#results)
* [References](https://github.com/baller4/ECE_387_Final_Project/wiki#references)

### Introduction

Our Embedded Systems Design final project was to build a simple embedded system. For this project, I chose to put together a system that uses a circuit resembling the classic "Etch A Sketch" to control a RC car. The idea is the user uses the Etch A Sketch to draw an image and then the drawing gets sent to the RC car. The RC car converts the information from the drawing into directions and executes them. When the car finishes actuating the user's drawing, it sends a done signal to the Etch A Sketch and it resets for another image to be drawn. The major components of this project are the Etch A Sketch, and the communication between it and the car.

In my midterm project I used a 433 MHz RF transmitter and receiver for simple one way communication, so for this final project I want to experiment with two way communication. To do this I bought two nRF24L01+ 2.4GHz Wireless RF Transceivers from Amazon, which have the capability to both send and receive data when used by microcontrollers. My project utilizes these transceivers by sending the incremental x and y axis values obtained from the Etch A Sketch circuit. Then the car would continue to store this data until an execute or erase signal was sent. From that point the car either executes the motion of the desired drawing or erases saved data, and sends the Etch A Sketch circuit a signal that it has completed the task. The Etch A Sketch resets its LCD screen for another image to be drawn and the process starts over.

Drawing on the Etch A Sketch circuit is done by reading values from two potentiometers, and mapping these values into usable numbers that manipulate the x and y position of the current point being drawn. The values are mapped to small enough values, between -2 and 2, so that the illusion of drawing a line appears to the user by drawing many points within pixels of one another. The LCD screen used to show this trick was the ST7735R 1.8" 18-bit Color TFT LCD Display from Adafruit, which takes advantage of the Arduino TFT LCD library. To increase user friendliness, while the image is being executed or erased the LCD screen changes completely red, green when the action has been finished, and then back to the drawing state to start over.

### Required Parts

* 1.8" 18-bit color TFT LCD display with microSD card breakout - ST7735R from Adafruit
* 2 x Push Button
* 2 x Potentiometers
* 2 x 10k Ohm Resistor
* 2 x Breadboards
* 2 x nRF24L01+ 2.4GHz Wireless RF Transceivers
* 14 x Male to Female wires
* 1 x RC Car (SparkFun Magician Chassis)
* 1 x Motor Shield (Seeed Motor Shield V2.0)
* 2 x Arduino Unos

### The Building Process

* Part 1: Testing Two Way RF Communication
* Part 2: The Car
* Part 3: Putting the Etch A Sketch Together
* Part 4: Integration

**Part 1: Testing Two Way RF Communication**

Before anything else, it was important to test that communication between the two transceivers was working. To connect the nRF2401 to an Arduino Uno use the following pin connects below. e.x. (nRF2401 Pin) --> (Arduino Pin)
* Vcc --> 3.3V
* GND --> GND
* CSN --> Pin 5, or 9
* CE --> Pin 6, or 10
* MOSI --> Pin 11 (SPI)
* MISO --> Pin 12 (SPI)
* SCLK --> Pin 13 (SPI)

![nRF2401 Pins](https://i.stack.imgur.com/Wg6a6.jpg)

The nRF2401 must use 3.3V as its power source or else issues may arise. Once each transceiver was connected to an Arduino, they were tested by sending simple data back and forth. Using the send() and readData() functions (explained [here](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained)) from the RF24 library, the test was completed by confirming that data was being exchanged via the Serial monitor.

**Part 2: The Car**

The RC was built using a Seeed Motor Shield V2.0, but for this project most motor shields or a dual h-bridge could easily replace it. The shield was used to drive two built in DC motors on the SparkFun Magician Chassis. The complete car circuit, including the chassis, motor shield, arduino, and RF Transceiver, can be found at [this link](https://github.com/baller4/ECE_387_Final_Project/wiki/Car).

**Part 3: Putting the Etch A Sketch Together**

The main components of the Etch A Sketch are the TFT LCD color display, the two push buttons, and two potentiometers. The LCD screen can be seen here --> [LCD Screen Pins](https://raw.githubusercontent.com/baller4/ECE_387_Final_Project/master/Circuits/lcdscreen.jpg). To connect the LCD screen pins to the arduino...
* GND --> GND
* 5V --> 5V
* RESET --> Pin 8
* D/C --> Pin 9
* CARD_CS --> Nothing
* TFT_CS --> Nothing
* MOSI --> Pin 11
* SCK --> Pin 13
* LTE --> 5V

The LCD display uses two potentiometers to draw lines on the screen. Connecting the potentiometers to the arudino requires connecting one side (either left or right) to 5V and the other to ground. The middle pin on one of th potentiometers will go to Analog Input A1 to manipulate the y-axis, and the other will go to Analog Input A0 to manipulate the x-axis of the screen. The screen also uses two push buttons. The first is the erase button connected to pin 2 of the arduino, and the other is the execute button connected to pin 4 of the arduino. They can be implemented as pictured in the final 
[Etch A Sketch Circuit](https://github.com/baller4/ECE_387_Final_Project/wiki/Etch-A-Sketch).

**Part 4: Integration**

To put the final system together, a transceiver was put on both the car circuit an Etch A Sketch circuit for communication between the two. One minor issue with adding a transciever to the Etch A Sketch circuit is that the LCD screen and transciever both use pin 13 (SCLK) and pin 11 (MOSI). This problem is easily solved as seen in the Etch A Sketch circuit, because these pins can be shared without conflict.

(SCLK --> brown wire, MOSI --> blue wire)

![](https://github.com/baller4/ECE_387_Final_Project/blob/master/Circuits/pinsShared.png)

The last part of integrating the circuit was designing a method of interpreting the data created by the Etch A Sketch into useful directions for the car. This is done largely through the use of Arduino's map() function. To further understand how this is done, [see the code explained here.](https://github.com/baller4/ECE_387_Final_Project/wiki/Code-Explained)

### Results

A video demonstration of the final product can be found in the video page on the sidebar, or below. The project came together very well in the end. The most challenging part of the entire project was coming up with a way to dynamically size the data storing array on the car. Since there is no way of knowing how large of an image the user will draw, the car cannot be hard coded to execute a specific amount of data without limiting the user.

[Etch A Sketch Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/Etch_A_Sketch_master.ino)

[RC Car Code](https://github.com/baller4/ECE_387_Final_Project/blob/master/carCode.ino)

[Demonstration](https://drive.google.com/file/d/0B2oOLvbjrUlyVFJzX2hVNEhPYWM/view)

### References

* [TFT LCD Library](https://www.arduino.cc/en/Reference/TFTLibrary)
* [SPI Library](https://www.arduino.cc/en/reference/SPI)
* [RF24 Library](http://tmrh20.github.io/RF24/)
* [SeeedMotorShieldV2 Library](https://github.com/baller4/ECE_387_Final_Project/tree/master/SeeedMotorShieldV2-master)*
     * *Modified by Isaac Stieger