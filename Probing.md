To support the probe feature of CNCL, probe has been enabled. The probe pin is also used as synchronization pin. Be sure the synchronization pin is not active when you start a probe cycle.  
To make room for the probe function the Grbl commands to restore Grbl settings and data to defaults are disabled:
* $RST=$
* $RST=#
* $RST=* 
 