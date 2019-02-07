Root GUI that provides interface to run instrument control panels and `MyDaq`, change local settings, change settings of `MyCollector` and get an overview of instrument classes.

## Programs tab

This is the main tab of `DataAcquisitionMenu`. It shows the list of measurement routines and instruments. This list is local for each computer, entries in it are generated from two sources
1. "run" files located in the measurement base directory
1. Entries in the `InstrumentList` for which control class is indicated

A program from the list can be started by pushing the "Run" button. In the case of instruments it creates an instance of the instrument class and starts it together with control panel. "Run in background", on the opposite, does not start the control panel, but only adds the instrument instance to `MyCollector`.
 
`MyDaq` can be also started from this tab

## "run" files