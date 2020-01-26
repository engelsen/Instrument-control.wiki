# Metadata

Data classes in this project (`MyTrace` and `MyLog`) have the ability to be saved in a readable text format, which is useful for transparency and compatibility with analysis software. The data classes store numeric values plus metadata. The metadata can contain the information about which instrument was used to acquire the data, when it was acquired and what were the measurement conditions (states of other instruments), as in the case of `MyTrace`, or time labels, as in the case of `MyLog`. This additional information is stored and passed between objects in the form of `MyMetadata` objects.

## Textual representation
The main function of `MyMetadata` is saving and loading complex data structures in a readable format. Every `MyMetadata` object has title and contains a set of parameters, which in turn can be simple variables, structures, arrays or any combinations of the above. Multiple metadata objects containing different groups of properties can be concatenated in an array.

An array of metadata objects, say called `MdtArr`, can be converted to character string using `mdt2str` method as
```matlab
mdt2str(MdtArr)
```
The same string representation of metadata can be directly saved to a file as
```matlab
save(MdtArr, filename)
```

Loading metadata from file is done using static method `load` as
```matlab
MdtArr = MyMetadata.load(filename)
```
When loading a new metadata array is created.

Example metadata of a `MyTrace` object:
```
==Info== 	
Name1 	Time    	
Name2 	Voltage 	
Unit1 	s       	
Unit2 	V       	

==AcquiringInstrument==
Name 	DPO3034 	

==DPO3034==
idn          	TEKTRONIX,DPO3034,C013397,CF:91.1CT FV:v2.23   	
channel      	2          	% Channel from which the data is transferred  	
point_no     	100000     	% Numbers of points in the scope trace
time_scale   	0.01       	% Time scale (s/div)     	
trig_slope   	RISE       	 	
acq_state    	1          	% State of data acquisition by the scope
acq_mode     	HIRES      	% Acquisition mode: sample, peak detect, high resolution, average or envelope
offset1      	0          	% (V)
scale1       	0.05       	% Channel y scale (V/div)
....
```
Here there 3 metadata objects, titled "Info", "AcquiringInstrument" and "DPO3034", respectively.

## Specifying metadata parameters
The typical process flow for using metadata inside an object is the following
1. Create a new metadata object
1. Define parameters using `addParam` statements
1. Every time the metadata is requested from outside of the class, update the values of metadata parameters and return a copy of the metadata object.

Parameters can be added to metadata using the commands
```matlab
addParam(this, param_name, value, varargin)
```
and
```matlab
addObjProp(this, Obj, tag, varargin)`
```
the latter being equivalent to `addParam(this, tag, Obj.(tag), varargin)`. A comment to the metadata parameter line can be supplied in varargin.

Example: add parameter named "wavelength"
```matlab
addParam(Mdt, 'wavelength', 0, 'comment', '(nm), in vacuum');
```
