# MyTrace

MyTrace is an object for storing traces of data with their associated units. It also has a method for saving the data.

## this=MyTrace(varargin)

## createParser(this)

The function creates an `inputParser` object for the class. This is used throughout to take options that modify the class properties. The optional parameters here are as follows:

`name`: The name of the class. This is used to make the save file. Default `'placeholder'`.    
`x`: The data points for the x-axis of the trace. Default `[]`.    
`y`: The data points for the y-axis of the trace. Default `[]`.  
`Color`: Field that contains the color of any plot made from the trace. Default blue.  
`Marker`: Marker type for plots. Default none.  
`LineStyle`: Linestyle for plots. Default line.  
`MarkerSize`: MarkerSize for plots. Default 6.  
`unit_x`: The unit for the x-axis. Default `'x'`.    
`unit_y`: The unit for the y-axis. Default `'y'`.   
`name_x`: The name of the quantity in `x`, e.g. frequency. Default `x`.   
`name_y`: The name of the quantity in `y`, e.g. voltage. Default `y`.  
`save_dir`: The directory the traces are saved in. Default is the current directory upon instantiation.  
`load_path`: The filepath the class loads from if you tell it to load. Default empty.  

## parseInputs(this, default_flag)

## loadTrace(this, file_path)

## save(this, varargin)

## plotTrace(this, plot_axes, varargin)