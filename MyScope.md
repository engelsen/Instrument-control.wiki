# MyScope

`MyScope` is a subclass of `MyInstrument` for controlling oscilloscopes. Can connect to USB or TCPIP oscilloscopes. Utilizes SCPI commands.

## this=MyScope(name, interface, address, varargin)

Uses the `MyInstrument` constructor to construct the glass. Optional parameters to constructor:

`gui`: The string for loading a GUI for the class. Typically GuiScope.   
`axes_handle`: Handles for axes for plotting.

## readTrace(this)

Reads the trace corresponding to the class parameters. The trace is put into the `Trace` property of the class, which is a `MyTrace` object. 