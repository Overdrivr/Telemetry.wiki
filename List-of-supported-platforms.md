## C++

[ARM Mbed](https://developer.mbed.org/) is officially supported.

Mbed is an interesting platform for may reasons:
* supports a wide range of devices, with cheap and powerful boards 
* requires no software to install, can start coding immediately
* extremely easy to use for anyone

Arduino will soon be supported.
 
## C
There is no platform **officially** supported in C, because that would require to support individual boards and represents an impossible amount of work.

However, you can use Telemetry in C-language without issue. You will just need to write the device-specific routines, which is not very complicated. See the [instructions](1).

[1] : https://github.com/Overdrivr/Telemetry/wiki/Setup-on-a-new-platform