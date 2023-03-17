There are two types of examples:
* Code examples by [Arduino](https://github.com/baqwas/giga/wiki/Arduino)
* [Exercises]() by yours truly

The following Arduino sketches were run on the GIGA board:
* [Blink](#blink)
* [Hello Blinks](#helloblinks)


These sketches are not dependent on any specific Arduino IDE.

## <a name="blink">Blink</a>
This sketch is the Basic Arduino Blink example. The main purpose of this sketch is to assess whether:
* The board has the correct OS
* Code can be compiled and uploaded to the board

## <a name="helloblinks">Hello Blinks</a>
This sketch illustrates the use of the scheduler to run three separate tasks:
* loop - the main task where the state of LED1 is flipped every second
* loop2 - the second task where the state of LED2 is flipped every one-tenth of one second
* loop3 - the third task that reads input characters to toggle the state of LED3

setup() initiates the execution of the auxiliary tasks, loop2 and loop3, with the startLoop() method. The primary task is effectively default loop function.

```mermaid
  sequenceDiagram
    participant S as setup
    participant L2 as loop2
    participant L3 as loop3
    participant L as loop
    S->>+L2: launch 2nd task
    L2->>-S: started
    S->>+L3: launch 3rd task
    L3->>-S: started
    S->>+L: transfer control
    L3->>+L: yield
    L2->>+L: yield
    L->>-L3: coopt
    L->>-L2: coopt

```

The Serial Monitor has two roles:
* display messages from the sketch
* permit user to enter characters (_viz_. 0 or 1) to toggle the state of LED3