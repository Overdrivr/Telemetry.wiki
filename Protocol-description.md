### More about the protocol

The protocol is loosely inspired on the [Publish-Subscribe][1] pattern. It differs on mainly on a single point ; with `telemetry`, both ends of the channel are in the same time publishers and subscribers. Basically, both PC and embedded application can send and receive data.  

Such approach enables an extremely clean architecture, and the very loose coupling between both devices makes the code and processing much simpler. Each end of the communication channel is not aware of the other one. It just processes any received data, and publishes its own data without worrying about the other. 

Beyond code simplicity, there is one major advantage with `telemetry`. **The same codebase is used both on laptop or embedded system**. 

There is no master, no slave, no client, no server. simply because there is no need to enforce one. You can implement any with `telemetry`. The consequence, even though the protocol is presented for PC <-> Embedded communications, is that it can actually be used for Embedded <-> Embedded communications or PC <-> PC communications. 

[1]: https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern