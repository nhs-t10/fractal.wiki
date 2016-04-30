Controllers translate human or autonomous input into [[organ|Organs]] actions. Human input can be taken from the [[ControlParser|Control Query Language]], while autonomous input can be taken from sensor [[Tissues]]/[[Organs]]. These inputs are then processed by [[Neurons]].

All controllers contain a `tick()` boolean, which will perform methods on all relevant organs. Returning `true` means the controller no longer needs to be ticked, which is useful for [[Autonomous]]-related opmodes where different actions are "phased" out.

In autonomous-related opmodes, you may want to use *supercontrollers* for situations requiring multiple controllers ticking at once (approach a beacon and read sensor values while waving a servo arm rapidly). The supercontroller is the one which is ultimately registered into the autonomous opmode, so once that supercontroller has finished its task, it will return `true`.

They are static classes which take nonstatic organs as arguments. This is for the sake of reusability for the organs (if you have multiple controllers doing things to the drivetrain, for example). Most controllers correspond to different [[Organs]]. However, there can be multiple controllers for a given organ, for instance multiple macros to turn a specific number of degrees on the drivetrain organ.

If you have certain team-based contingencies, such as "move arm to the left if on blue, right if on red", these should absolutely be defined in specialized Controllers. The contingency itself could be an argument (`Team.RED` vs `Team.BLUE`).

* OneStickDrive