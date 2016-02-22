*Feel free to edit this page if you want to share your project.*
## Mbed

Project                    | Platform              | Description
---------------------------|-----------------------|------------
[sensor demonstration][1]  | NXP-KL25Z             | Publishes capacitive slider value on topic `touch`, accelerometer values on `acc/x`,`acc/y`,`acc/z`.
[bluetooth controlled car][2]| NXP-KL25Z + FRDM-TFC shield and car | An electric small-scale car that can be controlled with two channels `direction`,`throttle` from the computer. Computer python script available at (to be published) github.com/Overdrivr/telemetry-examples
[sensor readings][3]       |NXP-KL25Z + FRDM-TFC shield and car | Publishes all available data from Freescale Cup Shield sensors and features a modified version of the FRDM-TFC shield library that also measures HBridge A/B current feedback from motors.
[publish array data][4]    |Any Mbed platform      | Publishes an array of 16 entries on topic `sin`. The array contains a 16-sample time shifting window on a sine function. You can use the command line interface to visualize the result on the PC.

[1]: https://developer.mbed.org/users/Overdrivr/code/telemetry_sensors_demo/
[2]: https://developer.mbed.org/users/Overdrivr/code/telemetry_car_demo/
[3]: https://developer.mbed.org/users/Overdrivr/code/telemetry_demo_FRDM-TFC/rev/9f07b14821b0
[4]: https://developer.mbed.org/users/Overdrivr/code/telemetry_indexed_data_demo/