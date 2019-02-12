Data classes in this project (`MyTrace` and `MyLog`) have the ability to be saved in a readable text format, which is useful for transparency and compatibility with analysis software. The data classes not only store numeric values, but also metadata which contains additional information. The additional information can include the state of instruments during the acquisition, as in the case of `MyTrace`, or time labels, as in the case of `MyLog`. This additional information is stored and handled in the form of `MyMetadata` objects.

The main function of `MyMetadata` is saving and loading complex data structures in a readable format. Metadata is organized as a set of "fields", each of which includes a set of "parameters". Parameters are saved with their values and comments that briefly explain their meaning. The values of parameters can be not only simple variables, but also structures, arrays or any combinations of the above. 

Example of metadata for `MyTrace`:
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
Here there are 4 fields: "Info", "AcquiringInstrument" and "DPO3034". 

## Methods

### this=MyMetadata(varargin)  
Constructor with formatting options specified as optional name-value pairs

### save(this, filename)

### load(this, filename)

### addField(this, field_name)
Create a new field.

### addParam(this, field_name, param_name, value, varargin)
Add parameter to a field.

### addObjProp(this, Obj, tag, varargin)
Equivalent to `addParam(this, field_name, tag, Obj.(tag), varargin)` for metadata with single field. This is a useful abbreviation, e.g., when manually creating metadata from instrument properties.

### addMetadata(this, Metadata)
Combine two metadata objects in one (add all the fields of another `MyMetadata` object to this one).