### This Page is under construction

Summary of the changed compiler options in the _**config.h**_ file.
***
## Enabled options:
Allowing to home X and Z axis separately.

_**#define HOMING_SINGLE_AXIS_COMMANDS // Default disabled. Uncomment to enable.**_

***

The electrical interference caused by powering the lathe (starting the spindle motor) can activate (trigger) the limit switches. By enabling the GRBL software debounce, false triggers can be prevented.

_**#define ENABLE_SOFTWARE_DEBOUNCE	// Default disabled. Uncomment to enable.**_
***
## Disabled options: