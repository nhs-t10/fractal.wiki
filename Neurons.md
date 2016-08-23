Neurons are pure functions. They involve no hardware, instead taking in and returning values immediately.

Closely tied to [[controllers|Controllers]], they are used for sensor algorithms, input processing, etc. They can also be used for [[organ|Organs]] actions if necessary. A controller will utilize neurons to provide make assumptions from sensor values, or determine the speeds necessary for motors/servos.

No state is stored within them due to their static nature and need for purity. Instead, an organ or controller maintains this state if necessary. Often, there may not even be a need for an independent neuron, unless the code is complex enough to require separation from a hardware-bound class or just needed for reusability.

They can work well with PID controllers, as long as the pids are arguments.