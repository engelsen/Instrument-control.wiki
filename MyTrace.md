`MyTrace` is an object for storing traces of data with their associated units and information about the conditions in which the trace is taken.

## Methods

### this=MyTrace(filename)
Create a new object. If the optional argument `filename` is supplied, `MyTrace` is loaded

### Trace=MyTrace.load(filename)

Loads a trace from the path specified by `filename`. The load function loads tab delimited traces and attempts to grab the units and labels from the metadata, given that it is saved in the correct format.

### save(this, varargin)

Saves the trace in the file as a tab delimited file with metadata header.

### plot(this, Ax, varargin)

Plots the trace on the axes given in the `Ax` handles. `MyTrace` objects keep record of all the axes they are plotted in and only replace data in plots whenever possible. This makes the use of this method to be faster than the use of generic MATLAB `plot(Ax, x, y)`.
