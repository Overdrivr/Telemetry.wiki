## Supported platforms

In theory, `telemetry` is compatible with any [Mbed enabled platform](https://developer.mbed.org/platforms/).

At the moment, this represents 85 different boards from 12 different manufacturers (ARM, Atmel, NXP, Maxim, Nordic, etc.)

If you have used without any problem telemetry on Mbed, feel free to append your project at the end of this page.

## MBED setup instructions

1. Create a new empty project
2. Import mbed official library (import -> from import wizard then search "mbed")
3. Import [BufferedSerial](https://developer.mbed.org/users/sam_grove/code/BufferedSerial/) library
4. Import [telemetry](https://developer.mbed.org/users/Overdrivr/code/telemetry/)
5. Create a main.cpp file and start coding !

## Warning

## Projects using telemetry on Mbed

Project                    | Platform              | Description
---------------------------|-----------------------|------------
[telemetry_sensor_demo][1] | NXP KL25Z             | Publishes capacitive slider value on topic `touch`, accelerometer values on `acc:x`,`acc:y`,`acc:z` and an arbitrary topic `throttle`. Subscribed to topic `throttle`, that will accept float32 values and publish changes on same topic.

[1]: (https://developer.mbed.org/users/Overdrivr/code/telemetry_sensors_demo/)