Tissues are the basic building blocks of the hardware on the robot. They are abstractions of the modern robotics api, but can be extended more easily for the sake of debugging or low-level feature additions. They implement `Component` and thus require a `test()` method.

* Motors
 - Motor
  * Encoder Motor
  * Normal Motor
 - Servo
  * Continuous Servo
  * Normal Servo
* Sensors
 - IMU
 - Color
 - Ultrasonic