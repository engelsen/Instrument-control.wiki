## Overview

The main goal of this project is to create an object oriented way of controlling instruments from MATLAB, then pairing this with a `MyDaq` program that allows for fitting and cursory processing of the data before saving. 

The main entities of the project are

1. Instrument classes (most of which are derived from `MyInstrument`) that communicate with physical devices, acquire data and send it to `MyCollector` using `NewData` event.
2. `MyCollector`, an object that always runs in the background and keeps track of all the instrument objects that are presently running. When an instrument object records new data trace, `MyCollector` receives a notification, collects the information about the state of the instruments that are presently running (these records are called "measurement headers"), and transmits this data further to `MyDaq` by triggering a `NewDataWithHeaders` event.   
3. `MyDaq` that collects, displays and saves data traces together with the information about conditions (instrument parameters) at which they are acquired.

Furthermore, there is a number of tools that extend the basic functionality, including
1. `MyFit` implements interactive fitting procedures, e.g. employed in `MyDaq`.
2. `MyLogger` can be used for for recording, saving and displaying measurements taken over periodic intervals of time, e.g. pressure or temperature readings.


## Getting started
1. Run `Setup.mlapp` which will create a local base directory for the software that contains a file with local settings and script-like "run files" for custom programs.
2. Run `DataAcquisitionMenu` and add instruments using `InstrumentManager`


## Supported devices
The list below provides correspondence between instrument classes and physical devices with which they were tested with. Classes may also be compatible with other devices of the same vendor and similar model.  

* `MyDpo` -  scopes Tektronix DPO4034, DPO3034
* `MyDso` - scope Agilent DSO7034A
* `MyTbs` -  scope Tektronix TBS2074
* `MyTds` -  scope 2-channel Tektronix TDS
* `MyRsa` - real-time spectrum analyzers Tektronix RSA5106, RSA5103
* `MyNa` - network analyzer Agilent E5061B
* `MyTpg` -  pressure gauge controllers Pfeiffer TPG262, TPG362
* `MyTlb6300` - tunable diode laser controller NewFocus TLB6300
* `MyTlb6700` - tunable diode laser controller NewFocus TLB6700
* `MyHfWs` - wavelengthmeter HighFinesse WS6-200
* `MyPm` - powermeter Thorlabs PM100D
* `MyLakeshore336` - temperature controller Lakeshore Model 336
* `MyZiLi` - lock-in amplifiers Zurich Instruments UHFLI and MFLI

## Project structure


## Full list of content

GUI utilities
1. [`DataAcquisitionMenu`](../blob/master/DataAcquisitionMenu) - root GUI that provides interface to start instrument control panels, `Daq` and any other routines specified by "run" files in the local base directory.
2. `InstrumentManager` - app-based interface to local settings that store the information about connected instruments and their parameters.

Data structures
1. 
