# awesome features

We believe the combination of:

* [`Pytelemetry`](https://github.com/Overdrivr/pytelemetry)[![PyPI version](https://badge.fury.io/py/pytelemetry.svg)](https://badge.fury.io/py/pytelemetry)
* [`Telemetry`](https://github.com/Overdrivr/telemetry) (Mbed, Arduino, or any platform really)
* and eventually the almighty command line interface [`Pytelemetrycli`](https://github.com/Overdrivr/pytelemetrycli)[![PyPI version](https://badge.fury.io/py/pytelemetrycli.svg)](https://badge.fury.io/py/pytelemetrycli)

is awesome for enabling your next-communication based project with an embedded device. 

But why should you believe us ? Here is a non-exhaustive list.

#### A clean syntax for the embedded protocol

```c
#include "telemetry/Telemetry.hpp"

int main()
{
   Telemetry TM;

   for( ; ; )
   {
       TM.pub("someTopic","Hello, World !");
   }

}
``` 

#### ... that talks to a simple command line interface

```bash
:> serial com20
Connected to com20 at [9600] bauds.
:> ls
someTopic
:> print someTopic
Hello, World !
:> print someTopic --amount 3
Hello, World !
Hello, World !
Hello, World !
```

#### supporting also standard data types

```c
#include "telemetry/Telemetry.hpp"

int main()
{
   Telemetry TM;
   int8_t i;
   uint16_t j; 
   float f;
   for( ; ; )
   {
       i++;    j = i * 10;   f = i / 100.0;
       TM.pub_i8("foo",i);
       TM.pub_u16("bar",j);
       TM.pub_f32("qux",f);
       // also i16, i32, u16, u32, etc...
   }
}
``` 
#### ... plotted in real-time from the command line with a single command

![Preview of the real-time plots](https://raw.githubusercontent.com/Overdrivr/pytelemetrycli/master/graph.png)

#### telemetry also supports sending data arrays using a unique topic-based indexing
```c
#include "telemetry/Telemetry.hpp"

int main()
{
   Telemetry TM;
   float myarray[5] = {0.1, 0.5, -0.45, 0.9, -1.3};
   for( ; ; )
   {
       TM.pub_f32("foo:0",myarray[0]);
       TM.pub_f32("foo:1",myarray[1]);
       TM.pub_f32("foo:2",myarray[2]);
       TM.pub_f32("foo:3",myarray[3]);
       TM.pub_f32("foo:4",myarray[4]);
   }
}
``` 

#### that is also natively understood by the plots that use the index for x axis
![Preview of the real-time plots](https://raw.githubusercontent.com/Overdrivr/pytelemetrycli/master/graph.png)

#### Telemetry enables writing parameters from the PC in an absolutely safe manner

```c
#include "telemetry/Telemetry.hpp"

struct TM_state {
   int8_t myParameter;
};

void process(TM_state * state, TM_msg * msg)
{
    int8_t received;
    if(emplace_i8(mgs, &received)) // Write on any received topic
    {
        state->myParameter = (received <= 5) ? received : 5 ; // Only write if safe (e.g. < 5)
    }
}

int main()
{
   Telemetry TM;
   TM_state state;
   Tm.subscribe(process, &state); // Pass `state` data to the process function 
   
   for( ; ; )
   {
       TM.update(); // state.myParameter updated in process(..) and also accessible in main
   }
}
``` 

#### ... where the command line interface allows you to write the value in a single command

```bash
:> serial com20
Connected to com20 at [9600] bauds.
:> pub anyTopicwhatever 3 --i8
```

#### ... or a python script also using a clean and very linear syntax
```python
    from pytelemetry import Pytelemetry
    from pytelemetry.transports.serialtransport import *

    transport = SerialTransport()
    tlm = Pytelemetry(transport)

    transport.connect({'port': 'com20', 'baudrate': 9600})

    tlm.publish('sometopicWhatever',4,'int8')

    transport.disconnect()
```

#### Telemetry also lets you write parameters only for a given received topic

```c
#include "telemetry/Telemetry.hpp"

struct TM_state {
   int8_t myParameter;
};

void process(TM_state * state, TM_msg * msg)
{
    int8_t received;
    if(emplace_i8(mgs, &received))
    {
        if(strcmp(msg->topic, "foobar") == 0) // Write parameter only for received topic `foobar`
        {
             state->myParameter = received;
        }
        
    }
}

int main()
{
   Telemetry TM;
   TM_state state;
   Tm.subscribe(process, &state); // Pass `state` data to the process function 
   
   for( ; ; )
   {
       TM.update(); // state.myParameter updated in process(..) and also accessible in main
   }
}
``` 

#### and also

* a ultra-portable library, written in pure C (with C++ bindings for Mbed and soon Arduino)
* a well tested library, [going towards battle-tested](https://github.com/Overdrivr/Telemetry/branches).
* support of Mbed (and soon) Arduino, which translates into 200+ different boards supported
* fully logged raw and undecoded data stream, that will enable later a live-replay of a session inside the CLI
* use of modern and powerful technologies such as Gradle for build and automation, Appveyor for Continuous Integration and testing

#### in the future

* support of Arduino
* replay / step-by-step / pause a logged session
* all repositories under continuous integration
* topics groups using topics-based syntax with slash character `foo/bar`, `foo/qux`

#### Where to start ?

Head [to the wiki](wiki) and read the setup instructions. Shout for help on gitter [![Join the chat at https://gitter.im/Overdrivr/pytelemetry](https://badges.gitter.im/Overdrivr/pytelemetry.svg)](https://gitter.im/Overdrivr/pytelemetry?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)  if you are stuck somewhere.
