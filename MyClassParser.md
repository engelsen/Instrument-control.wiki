By convention the constructors of classes in this project typically can accept name-value pairs which specify values for  externally editable properties of this class. This functionality is implemented using `MyClassParser`, which is an extension of MATLAB built-in `inputParser`. 


All the methods of `inputParser` work with `MyClassParser`. 


## this = MyClassParser(obj)
Create an instance of `MyClassParser`. If the optional `obj` argument is supplied, properties of this object are added to the parser scheme using `addClassProperties`.  


### addClassProperties(this, obj)
Add properties of `obj` to the parser scheme. A property has to satisfy the following criteria to be added:
1. Have `public` set access or grant set access to `MyClassParser` class.
1. Have a default value, which helps to determine the kind of test function is to be used by 
 the parser.


### processInputs(this, obj, varargin)
Parse `varargin` and assign results to the properties of `obj`.
