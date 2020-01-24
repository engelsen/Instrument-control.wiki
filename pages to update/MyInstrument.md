## !This page is completely outdated

`MyInstrument` is the superclass for instruments that use some kind of object for communication, like in the case of VISA, TCPIP or serial communication protocols. Its main features are generalized methods of reading, writing and connecting to instruments, as well as the deletion method for the objects, which ensures deletion and closing of the instrument object. In addition, the `addCommand`, `createCommandParser` and `writeProperty` functions are meant to ease implementation of commands in the subclasses.

## MyInstrument(interface, address, varargin)

Class constructor. Sets the name, interface and communication address of the device. Optional inputs is the GUI string, which gives the name of the .fig file used to create the GUI. The constructor sets the class property 'enable_gui' to true if a GUI string is given and false if a GUI string is not given. This flag can be used to implement optional commands for updating the GUI in the subclasses.

## addCommand(this, tag, command, varargin)

Usage:

    addCommand(this,'average_no','TRAC3:DPSA:AVER:COUN %d',',1,'attributes',{{'numeric'}},'write_flag',true);

The `addCommand` is the most basic method for the `commandParser`. Essentially, it adds a command to the `CommandList`, with an associated tag that can then be used to refer to the command later. The tag can also be the name of the property the parser modifies. Under `varargin` some optional properties can be set:

`default`: A default value for the property set by the command. This can be used to initialize the instrument.   
`attributes`: Sets the required attributes for the input to be written to the device.    
`write_flag`: This is a flag that says if true, there exists a class property associated with this command.    

## createCommandParser(this)

This function uses the `CommandList` to generate an `inputParser`.

## writeProperty(this, varargin)

Usage:

    writeProperty(this,'average_no',this.average_no);

This method writes the 'input' to the property associated with the tag. Multiple tags and inputs can be given.

## readProperty(this, varargin)

Usage:

    result=readProperty(this, 'average_no')

This method reads the property of the device associated with the tags you put in. Multiple tags can be given. The outcomes are stored in the `result` struct with fields given by the tags. Above, the answer from the instrument will be stored in `result.average_no`.

## openDevice(this)

Opens communication with the device.

## closeDevice(this)

Closes communication with the device.

## write(this, command)

Writes the string given in the command to the device.

## result=read(this, command)

Reads the string given in the command from the device and returns the outcome as result.

## bool=isopen(this)

Checks if the device object is open and returns true if it is and false if it is not.

## delete(this)

Class deconstructor. Closes and deletes the instrument object.
