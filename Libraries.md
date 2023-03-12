## Scheduler
The Scheduler library enables the Arduino to run multiple tasks concurrently without interrupting each other. It conforms to the cooperative scheduler model with the CPU switching from one task to another upon receiving control from the tasks through the **yield()** method. 

### Include
`#include <Scheduler.h>`

### Methods
The methods in this library are:
* [Scheduler.startLoop()](https://www.arduino.cc/reference/en/libraries/scheduler/scheduler.startloop)
* [yield()](https://www.arduino.cc/reference/en/libraries/scheduler/yield)