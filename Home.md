Welcome to the wiki for exercises with Arduino GIGA R1 WiFi!

This site is a repository for very simple and introductory exercises with the Arduino GIGA R1 WiFi board.

# Features

# Exercises
The following Arduino sketches were run the GIGA board:
* Blink
* Hello Blinks

These sketches are not dependent on any specific Arduino IDE.

## Blink
This sketch is the Basic Arduino Blink example. The main purpose of this sketch is to assess whether:
* The board has the correct OS
* Code can be compiled and uploaded to the board

## Hello Blinks
This sketch illustrates the use of the scheduler to run three separate tasks:
* loop - the main task where the state of LED1 is flipped every second
* loop2 - the second task where the state of LED2 is flipped every one-tenth of one second
* loop3 - the third task that reads input characters to toggle the state of LED3

The Serial Monitor has two roles:
* display messages from the sketch
* permit user to enter characters (_viz_. 0 or 1) to toggle the state of LED3


# References
[Arduino GIGA R1 WiFi Overview](https://docs.arduino.cc/hardware/giga-r1-wifi)
