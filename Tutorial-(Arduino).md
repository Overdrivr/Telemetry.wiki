This tutorial will guide you on how to use `Telemetry` on your Arduino.

By the end of this tutorial, you will able to receive any kind of data from the Arduino, plot it in a graph, send data to the Arduino and update some variables in real-time. 

If you don't know yet how to install `Telemetry` on Arduino, see the [previous tutorial](Installation-(Arduino)).


## Publishing

In a first time, we will only send some data, for instance, the value of a variable, from the Arduino.

With Telemetry, sending data is called `publishing`.

In your blank .ino file, import the library and instanciate it.

```c
#include <Telemetry.h>

Telemetry TM;

```

Initialize it. By default, `Telemetry` will configure the serial port (UART) a baudrate of 9600 bauds.

```c
void setup() {
  TM.begin(9600);
}
```

In the loop function, let's publish a string continously.

```c
void loop() {
  TM.pub("Hello","world");
  delay(1000);  // wait for a second
}
```

In this example, we have only published a string. This can be useful for sending error messages to the computer.

*Note*: By default, do not send strings that are longer than 128 characters, otherwise they will be truncated.

[*Full code*](https://github.com/Overdrivr/Telemetry-examples/blob/master/arduino/ex01_publish/ex01_publish.ino)

If you connect to the device with pytelemetrycli, you can run a few commands to observe the result desktop-side: 
*todo : animated ttty gif*

```bash
 >: ls -s
# Will list all available ports. Take the one for Arduino
 >: serial comXX
Connected to port comXX at [9600] bauds
 >: ls
Hello
 >: print Hello
World
```

## Subscribing
*Note: In writing*
### Minimal code
At this point, you know how to send the data from the device to the computer. But what about the other way around ?

`telemetry` can notify you by calling one of your own custom function every time a frame is received.
This is called subscribing. 

Example from the [Telemetry-examples](https://github.com/Overdrivr/Telemetry-examples/blob/master/arduino/ex05_subscribe/ex03_subscribe.ino) repository:

``` cpp
#include <Telemetry.h>

// Put writeable parameters in this struct
struct TM_state
{
  int32_t someParam;
};

// Function called each time a new frame is received by Telemetry
void on_new_frame(TM_state* state, TM_msg * msg){
  state->someParam += 1; // Received one more frame
}

Telemetry TM;
TM_state myParameters;

void setup() {
  // Init the writeable parameter
  myParameters.someParam = 0;
  
  TM.begin(115200);

  // Subscribe our function to be notified when a new frame is
  // received
  TM.sub(on_new_frame, &myParameters);
}

void loop() {
  TM.pub_i32("feedback",myParameters.someParam);
  TM.update();
  delay(10); 
}
```

You may also want to check at this point the [list of examples](https://github.com/Overdrivr/Telemetry/wiki/Projects-using-telemetry).