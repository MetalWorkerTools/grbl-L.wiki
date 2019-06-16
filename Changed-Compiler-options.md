### Summary of the changed compiler options in the _**config.h**_ file.
**This Page is under construction**

***
## Enabled options:
Allowing to home X, Y and Z axis separately.  
_**#define HOMING_SINGLE_AXIS_COMMANDS // Default disabled. Uncomment to enable.**_
  
Electrical interference caused by powering the lathe on and off (starting the spindle motor), can trigger the limit switches. By enabling GRBL software debounce, false triggers can be prevented.  
_**#define ENABLE_SOFTWARE_DEBOUNCE	// Default disabled. Uncomment to enable.**_
***
## Disabled options:  
None