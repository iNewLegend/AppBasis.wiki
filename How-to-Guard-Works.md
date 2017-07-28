So,
How do The Guards Works.

## Some facts:
* Guards are loaded by the Core.php
* Guards are initialized before the controller.
* Guards are not strict.
* Guards are dynamic.

## Mechanism of work:

client: request a controller.

core constructor check is the guard exist in guards folder
by the name of requested controller.

if it exist its initialize the constructor of the guard
then your logic and throw when needed.


## Important:
add dependency injection of the guard itself into the controller for security reasons.