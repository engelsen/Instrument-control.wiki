`MyRsa` is a subclass of `MyInstrument` for controlling real time spectrum analyzers. In addition to the methods mentioned below, it also contains set functions (which sanitize inputs and update the GUI) and get functions for dependent variables. There are also callbacks for changing RSA settings.

## MyRsa(name, interface, address, varargin)

The class constructor. Contains all the options of the `MyInstrument` constructor.

## connectTCPIP(this)

Connects to an RSA by TCPIP using the parameters supplied by the user. This creates the `Device` object of the class.

## createCommandList(this)

Creates the `CommandList` for the device, using the `addCommand` function from the `MyInstrument` class.

## reinitDevice(this)

Reinitializes the RSA using the standard initial values set in `createCommandList`. Also sets the RSA to read continuously.

## readStatus(this)

Reads the properties of the device and updates the GUI.

## readSingle(this)

Reads a single trace from the RSA using the currently set parameters. Calculates the power spectrum from the acquired data (units V/Hz). The data is saved in a `MyTrace` object.

