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

setup() initiates the execution of the auxiliary tasks, loop2 and loop3, with the startLoop() method. The primary task is effectively default loop function.

The Serial Monitor has two roles:
* display messages from the sketch
* permit user to enter characters (_viz_. 0 or 1) to toggle the state of LED3

# Libraries
## Scheduler
The Scheduler library enables the Arduino to run multiple tasks concurrently without interrupting each other. It conforms to the cooperative scheduler model with the CPU switching from one task to another upon receiving control from the tasks through the **yield()** method. 

### Include
`#include <Scheduler.h>`

### Methods
The methods in this library are:
* [Scheduler.startLoop()](https://www.arduino.cc/reference/en/libraries/scheduler/scheduler.startloop)
* [yield()](https://www.arduino.cc/reference/en/libraries/scheduler/yield)

# [Project Management](https://github.com/baqwas/giga/wiki/Project-Management)

# References
[Arduino GIGA R1 WiFi Overview](https://docs.arduino.cc/hardware/giga-r1-wifi)

[Scheduler](https://www.arduino.cc/reference/en/libraries/scheduler/)
