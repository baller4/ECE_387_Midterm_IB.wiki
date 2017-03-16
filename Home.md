# ECE 387: Midterm Project Wiki

![](http://i01.i.aliimg.com/wsphoto/v0/1060587587/-font-b-RF-b-font-Wireless-Transmitter-and-font-b-Receiver-b-font-Link-Kit.jpg)

By Ian Baker

## Introduction

For my Embedded Systems Design midterm project I decided to build a circuit that controls the volume of a speaker from a distance using Radio Frequency (RF) communication. The reason I wanted to make this project was because I think wireless speakers are great and I wanted to combine that with a feature of my upcoming group project (RF communication).

A [RF Transmitter and Receiver](https://www.amazon.com/SMAKN%C2%AE-433Mhz-Transmitter-Receiver-Arduino/dp/B00M2CUALS) was the main chip I chose to interface with for this project. The 433 MHz transmitter and receiver I used for this project only allows for one way communication. Besides the fact that I will use RF communication in my group project, I chose to use these chips because of their low cost. A standard Bluetooth chip ranges from $10 to $30, while the RF transmitter and receiver I purchased was only $3.

The other chip I discovered I would need was a Digital Potentiometer, which is a variable resistor. In order to manipulate the volume of the speaker I would need a variable resistor like this, because of Ohm's Law V = i*R increasing/decreasing the value of resistance increases/decreases the voltage across the speaker. This chip was necessary since using a normal potentiometer requires being within reaching distance. The digital potentiometer that I used for this project could be interfaced via the Arduino SPI Library, and by transferring a value to the correct address in the chip the resistance would change.

## Parts List

* 2 x 4.7k Ohm Resistors
* 1 x 220 Ohm Resistor
* 2 x Push buttons
* 1 x 433 MHz RF Transmitter
* 1 x 433 MHz RF Receiver
* 1 x LED
* 1 x Speaker
* 1 x Digital Potentiometer (AD8403 A10 was used)
* 2 x Arduino Uno

## Methodology

I separated my project into three stages.
1. RF Communication
2. Digital Potentiometer
3. Integration of circuits from Stages 1 and 2.

##### 1.
In stage one, I created a simple circuit using the RF transmitter and receiver, two Arduinos, and an LED. To use the VirtualWire library you must download the library and follow [instructions](http://www.airspayce.com/mikem/arduino/VirtualWire.pdf). Then at the beginning of the code for both the transmitting Arduino and receiving Arduino, include the library `#include <VirtualWire.h> //for RF communication`.

Pictured at the top of the page, is one RF transmitter (left) and one RF receiver (right). To set up the transmitter a wire from the pin labeled "DATA" must be connected to a digital pin on the Arduino, then the pin labeled "GND" is connected to ground and "VCC" gets connected to the 5 Volt power supply from the Arduino. The following code is placed in the void setup() to initialize the transmitter.

`  vw_set_ptt_inverted(true);`

`  vw_setup(2000);`

`  vw_set_tx_pin(transPin);`

`  analogReference(DEFAULT);`

Once the setup is done, there are two main functions from the VirtualWire library that can be used to send out data. `vw_send(message, messageLength);` where message is an array of bytes and messageLength is the number of bytes being sent, and `vw_wait_tx()` is the functions that will wait until the message is transmitted.

The receiver has four pins. From left to right they are "GND", two data pins in the middle, and "VCC". "GND" is wired to ground, "VCC" is connected to 5V, and one of the middle data pins goes to a digital pin of the Arduino. To begin receiving data, the following lines of code should be written in void setup().

`  vw_set_ptt_inverted(true);`

`  vw_setup(2000);`

`  vw_set_rx_pin(recPin);`

`  vw_rx_start(); //start receiving data`

The function I chose to use from the VirtualWire library `vw_get_message(message, &messageLength)` where message and messageLength were initialized outside void loop(), returns a boolean value (true/false) and stores the received message in the byte array variable message.


##### 2.
The next step towards building my project was to create a circuit that tested the Digital Potentiometer. 
how did I integrate the digiPot and speaker? then the digitPot circuit and the RF?

## [Finished Product](https://drive.google.com/open?id=0B2oOLvbjrUlyZjlFTFZBcEFXVEdhb1dRbWRyaTN5QTZCdXFR)

[Video](https://drive.google.com/open?id=0B2oOLvbjrUlyRUZldE80VjdNbVk)

## References

[Digital Potentiometer Data Sheet](http://www.analog.com/media/en/technical-documentation/data-sheets/AD8400_8402_8403.pdf)

[VirtualWire Library](https://www.pjrc.com/teensy/td_libs_VirtualWire.html)

[SPI Library](https://www.arduino.cc/en/reference/SPI)