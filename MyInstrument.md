# MyInstrument

MyInstrument is the superclass for all the instruments. Its main features are generalized methods of reading, writing and connecting to instruments, as well as the deletion method for the objects, which ensures deletion and closing of the instrument object. In addition, the addCommand, createCommandParser and writeProperty functions are meant to ease implementation of commands in the subclasses.

## addCommand(this, tag, command, varargin)

Usage:
    
    addCommand(this,'average_no','TRAC3:DPSA:AVER:COUN %d',',1,'attributes',{{'numeric'}},'write_flag',true);

The addCommand is the most basic method for the commandParser. Essentially, it adds a command to the CommandList, with an associated tag that can then be used to refer to the command later. The tag can also be the name of the property the parser modifies. Under varargin some optional properties can be set:

default: A default value for the property set by the command. This can be used to initialize the instrument.
attributes: Sets the required attributes for the input to be written to the device.
write_flag: This is a flag that says if true, there exists a class property associated with this command.

## createCommandParser(this)

This function uses the CommandList to generate an inputParser.

## writeProperty(this, varargin)

Usage:
    
    writeProperty(this,'average_no',this.average_no);

This method writes the 'input' to the property associated with the tag. Multiple tags and inputs can be given.