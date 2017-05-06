# ECE 387: Final Project Wiki

![](https://www.epictinker.com/v/vspfiles/photos/IT-NRF24L01-2.jpg)

By Ian Baker

##### Overview
* [Introduction](https://github.com/baller4/ECE_387_Final_Project/wiki#introduction)
* [Required Parts](https://github.com/baller4/ECE_387_Final_Project/wiki#required-parts)
* [The Building Process](https://github.com/baller4/ECE_387_Final_Project/wiki#the-building-process)
* [Results](https://github.com/baller4/ECE_387_Final_Project/wiki#results)
* [References](https://github.com/baller4/ECE_387_Final_Project/wiki#references)

## Introduction

Our Embedded Systems Design final project was to build a simple embedded system. For this project, I chose to put together a system that uses a circuit resembling the classic "Etch A Sketch" to control a RC car. The idea is the user uses the Etch A Sketch to draw an image and then the drawing gets sent to the RC car. The RC car converts the information from the drawing into directions and executes them. When the car finishes actuating the user's drawing, it sends a done signal to the Etch A Sketch and it resets for another image to be drawn. The major components of this project are the Etch A Sketch, and the communication between it and the car.

In my midterm project I used a 433 MHz RF transmitter and receiver for simple one way communication, so for this final project I want to experiment with two way communication. To do this I bought two nRF24L01+ 2.4GHz Wireless RF Transceivers from Amazon, which have the capability to both send and receive data when used by microcontrollers. My project utilizes these transceivers by sending the incremental x and y axis values obtained from the Etch A Sketch circuit. Then the car would continue to store this data until an execute or erase signal was sent. From that point the car either executes the motion of the desired drawing or erases saved data, and sends the Etch A Sketch circuit a signal that it has completed the task. The Etch A Sketch resets its LCD screen for another image to be drawn and the process starts over.

Drawing on the Etch A Sketch circuit is done by reading values from two potentiometers, and mapping these values into usable numbers that manipulate the x and y position of the current point being drawn. The values are mapped to small enough values, between -2 and 2, that the illusion of drawing a line appears to the user. The LCD screen that was used to show this trick was the ST7735R 1.8" 18-bit Color TFT LCD Display from Adafruit, which takes advantage of the Arduino TFT LCD library.

## Required Parts

* 1.8" 18-bit color TFT LCD display with microSD card breakout - ST7735R from Adafruit
* 1 x Push Button
* 2 x Potentiometers
* 1 x 10k Ohm Resistor
* 2 x Breadboards
* 2 x nRF24L01+ 2.4GHz Wireless RF Transceivers
* 14 x Male to Female wires
* 1 x RC Car
* 1 x Motor Shield
* 2 x Arduino Unos

## The Building Process

## Results

## References