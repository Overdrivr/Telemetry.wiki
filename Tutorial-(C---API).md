First, define a `TM_state` structure that you will use as a storage space for variables you want to write from your desktop
*Note: This will soon not be a requirement*
```c
import "telemetry.h"

struct TM_state {
  // Later, we will add writeable parameters in here
};
```
Instanciate `TM_state` and the `Telemetry` class

```c
void main()
{
    TM_state myState;
    Telemetry TM(&state);
```

Immediately start publishing on a topic
```c
   TM.publish_i32("foo",123);
```

Full code

If you connect to the device with pytelemetrycli, you can run a few commands to observe the result desktop-side: 
*todo : animated ttty gif*

```bash
 >: ls
foo
 >: print foo
123
```
Now, it is nice to be able to write on topics from the desktop to update in real-time your embedded application.

First, on the embedded code, create a function will the following signature. Here we will call it `process`

```c
void process(TM_state * state, TM_data * data)
{
    // For now, do nothing
}
```

To be notified when a topic is received, subscribe this function to Telemetry
```c
   // in main()
   TM.subscribe(process);
```

Each time a new frame will be received, Telemetry will call the `process` function.

To modify parameters, Telemetry provides the TM_state structure. Any parameter you add to this structure will be accessible both from the `main` function and the `process` function.

First, Modify add a new parameter `bar` to the TM_state structure definition.

```c
struct TM_state {
  uint32_t bar;
};
```

In `main` function, let's init bar to 0;
```c
void main()
{
    TM_state myState;
    myState.bar = 0; // Init to 0
    Telemetry TM(&state);
```

Then, modify the process function to set `bar` to 1 when a frame is received.
```c
void process(TM_state * state, TM_data * data)
{
    state->bar = 1;
}
```

Full code
Now, connect to the device with pytelemetrycli, and run the following: 
*todo : animated ttty gif*
```bash
>: ls
foo
>: plot foo
>: pub foo setbarto1 --s
```
You plot should look like this
PLOT