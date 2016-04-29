Controllers control organs using human or autonomous input. Human input can be taken from the [[ControlParser|Control Query Language]], while autonomous input can be taken from sensor [[Tissues]]. These inputs are then processed by [[Neurons]].

They extend the abstract class `Controller` to be easily iterable.

Most controllers correspond to different [[Organs]]. However, there can be multiple controllers for a given organ, for instance multiple macros to turn a specific number of degrees on the drivetrain organ.

* OneStickDrive