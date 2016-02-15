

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

[Overview of the complete script](https://gist.github.com/Overdrivr/6c0a9eac19b235fce347)
