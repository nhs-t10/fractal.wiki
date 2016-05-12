Organs contain [[Tissues]]. They represent a real mechanism on the robot, and contain public methods which move these mechanisms to accomplish their use. They are controlled by [[Controllers]] by being passed in as an argument. They implement `Component` and thus require a `test()` method.

* DriveTrain
 - TreadDriveTrain
 - TwoWheelDriveTrain
* Instruments (sensor array) (static)