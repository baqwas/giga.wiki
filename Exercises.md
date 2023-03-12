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
    participant setup
    participant loop2
    participant loop3
    participant loop
    setup->>loop2: launch 2nd task
    loop2->>setup: started
    setup->>loop3: launch 3rd task
    loop3->>setup: started

    setup->>+loop: transfer control
    loop2->>loop: yield
    loop3->>loop: yield
```

The Serial Monitor has two roles:
* display messages from the sketch
* permit user to enter characters (_viz_. 0 or 1) to toggle the state of LED3