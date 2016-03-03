## Supported platforms

In theory, `telemetry` is compatible with any [mbed enabled platform](https://developer.mbed.org/platforms/).

At the moment, this represents 85 different boards from 12 different manufacturers (ARM, Atmel, NXP, Maxim, Nordic, etc.)

If you have used without any problem telemetry on Mbed, feel free to open a ticket with the label `share-your-project` and I will add it to the [official list](Projects-using-telemetry).

## MBED setup instructions

1. Create a new empty project
2. Import [`BufferedSerial`](https://developer.mbed.org/users/sam_grove/code/BufferedSerial/) library (inside the online IDE, use the import wizard then search "BufferedSerial")
3. Import [`telemetry`](https://developer.mbed.org/users/Overdrivr/code/telemetry/) (inside the online IDE, use the import wizard then search "telemetry". For now it is on page 2).
4. Create a `main.cpp` file and start coding !

See next the [*tutorial for Mbed*](Tutorial-(Mbed))