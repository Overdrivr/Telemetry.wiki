`telemetry` is a communication protocol library.

In practice, it provides a set of functions to you, the developer, to improve communication between a laptop and an embedded board (Arduino for instance).

### Why `telemetry` ?

`telemetry` fills the gap for several overlapping problems:
* How can you send a command to a remote application using a single function call ?
* How can you receive and easily plot remote application data for fast prototyping ?
* How can you organize the exchanged data which can be of very different nature inside a single app ?
* How can you do all of the above, in real-time, and without impacting the embedded application in terms of speed / RAM / FLASH ?

If you have already done embedded development in the past, you may have struggled to exchange data between efficiently between your PC application and the embedded application. `telemetry` solves this problem for good so you can focus on actually developing application logic.

### Principle
Data is exchanged through a point-to-point communication channel (for now, serial ports through wire or bluetooth).
To identify each piece of information sent over the channel, `telemetry` lets you assign a label to it. This is called a `topic`.

```c
// topic here is 'someTopic'
// Data is unsigned integer with value 123
publish_u8("someTopic,123);
```

Thus, any communication frame sent by telemetry contains the topic (a string of characters) and the data itself (a number or a message). It also contains extra fields to ensure the frame was not corrupted, etc. We will come back to that later.

The channels are **uni-directional**. You can publish (= write) on topic `foo` from the PC to the embedded application. And in the same time you can also publish other values on same topic `foo`, but this time **in the other way around** (from the embedded to the PC), without any form of interference. **Channels are isolated**.
