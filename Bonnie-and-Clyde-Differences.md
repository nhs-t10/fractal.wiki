The two robots, Bonnie and Clyde, have some hardware differences which must be accounted for in [[organ|Organs]] construction:

| Organ | Bonnie | Clyde |
| ------------- | ------------- | ------------- |
| Flicker  | `new Flicker(false, -1)` | `new Flicker(false, 1)` |
| Spinner  | `new Spinner(-1)` | `new Spinner(1)` |

| LiftSpinner  | `new Spinner(Hardware.LiftSpinner, 1)`  | none |
To maintain [[organ|Organs]] reusability, these differences must be accounted for in code. Putting these differences in [[organs|Organs]] makes it the easiest.