Things which must be initialized in the top level opmode:

##Hardware Map

```java
Hardware.init(hardwareMap);
```

##Control Parser

*only if teleop*

```java
ControlParser.init(gamepad1, gamepad2, Controls.Shift);
```

##Logger

```java
Logger.init(telemetry);
```