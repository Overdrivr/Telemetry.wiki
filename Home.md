This wiki will guide you on how to setup and use telemetry in your next embedded project.

## setup
### on supported platforms
[Setup on mbed][1]

TODO: Setup on Arduino

[1]: https://github.com/Overdrivr/Telemetry/wiki/Installation-(mbed)

### on a new platform
Requirement : Buffered UART library
TODO: Add a new platform

# Utilisation
## C++ API
Simpler to use than C api
## C API

First, define a `TM_state` structure that you will use as a storage space for variables you want to write from your desktop
*Note: This will soon not be a requirement*
```c
struct TM_state {
  // Add writeable variables in here
};
```

Then, the transport (any library that will interface with a communication hardware) must be initialized. The goal is to tell `telemetry` where to read and write communication data.

Your buffered UART or custom library must have the following definition:

```c
int32_t read(void * buf, uint32_t sizeToRead)
int32_t write(void * buf, uint32_t sizeToWrite)
int32_t readable()
int32_t writeable()
```
If it doesn't, simply write a quick wrapper with those functions.

Once you have those 4 functions available, you must instanciate a `TM_transport` data structure (defined by `telemetry`). This structure contains 4 function pointers:

```c
typedef struct TM_transport TM_transport;
struct TM_transport {
  int32_t (*read)(void * buf, uint32_t sizeToRead);
  int32_t (*readable)();
  int32_t (*write)(void * buf, uint32_t sizeToWrite);
  int32_t (*writeable)();
};
```
If you've noticed, the signature of each function in `TM_transport` matches the one of `read`,`write`,`readable`,`writeable`. 

in main.c, this allows you to instanciate a `TM_transport` data structure (defined by `telemetry`) and initialize by simply writing
```c
void main()
{
    TM_transport transport;
    transport.read = read;// Give to each function pointer the function from your UART or wrapper library
    transport.write = write;
    transport.readable = readable;
    transport.writeable = writeable;
```

Instanciate `TM_state`

```c
    TM_state myState;
```

Perform the initialization

```c
   init_telemetry(&state &transport);
```

And immediately start publishing on a topic
```c
   publish_i32("foo",123);
```
And that's it.

If you connect to the device with pytelemetrycli, you can run a few commands to observe the result desktop-side: 
*todo : animated ttty gif*

```bash
 >: ls
foo
 >: print foo
123
```

Here is an overview of the complete script.
<script src="https://gist.github.com/Overdrivr/6c0a9eac19b235fce347.js"></script>
