The package contains a number of classes that implement communication with various physical hardware. At the same time one of the main goals of this package is to provide a simple framework for creating new instrument classes and incorporating them in the data acquisition system with minimum effort.

By concept, every instrument class is made to provide access to an intensely used subset of the functionality of physical devices rather than to provide comprehensive remote access capabilities. Modern data acquisition hardware often has more than one mode of operation and hundreds of settings. If different functionalities of the same device are used for different purposes, it is recommended to create two independent instrument classes for the same device rather than a single large one. Aside from the benefit of reducing the complexity, such approach reduces communication delays, as the instrument classes are implemented in a way that they frequently read out all the device settings that they know about in order to ensure robust synchronization.

Below the basic procedures for the creation of new instrument classes are described. There is a few generic superclasses from which new instrument classes can inherent functionality:

* `MyInstrument` – handling parameters (referred to as *commands*) which must be synchronized between the instrument class and the physical device.
* `MyScpiInstrument` – extended functionality for *commands* of the instruments that support SCPI communication standard.
* `MyCommCont` – functionality for VISA, serial or TCPIP communication relying on textual commands.
* `MyDataSource` – transferring data traces to `MyDaq`.
* `MyGuiCont` – may be used if the class has an associated GUI, its purpose is organizing the storage of GUI object.

A new instrument class can, but does not need to be, a subclass of an arbitrary combination of those.


## SCPI instruments with VISA communication
In this case creating a new class is the simplest. A representative examples of such classes is `MyTekRsa`, by examining which most design patterns can be understood.

Creating a new class in this case consists of only three steps
1. Make a list `addCommand` statements with SCPI commands that refer to the relevant settings. These commands are conventionally placed in `createCommandList` method that is executed during the class construction.
2. If the instrument is supposed to acquire traces, create some kind of "readTrace" method that reads data from the device, assigns it to `Trace` property and triggers `NewData` event in order to send the data to `MyDaq`.
3. Adding parser to the constructor of the class. By convention, instrument classes should be able to accept name-value pairs that set their properties during the construction. This may be implemented using `MyClassParser`.
3. Adding `connect` and `createCommandList` statements to the constructor.

Example below shows the implementation of a simple class containing two commands, `trig_lev` and `trig_slope`
```matlab
classdef MyNewInstrClass < MyScpiInstrument & MyDataSource & MyCommCont

methods (Access = protected)
    function createCommandList(this)

        % trigger level
        addCommand(this, 'trig_lev', ':TRIGger:A:LEVel', 'default',1,...
            'fmt_spec','%e');

        % trigger slope. Although SCPI protocol is case-insensitive,
        % Defining acceptable values in val_list using mixed case
        % enables addCommand to recognize the short form,
        % like "ris" for "rise"  
        addCommand(this, 'trig_slope', ':TRIGger:A:EDGE:SLOpe',...
            'default', 'RISe', 'val_list',{'RISe','FALL'}, 'fmt_spec','%s');
    end
end

methods (Access = public)

    % Class constructor
    function this = MyNewInstrClass(varargin)

        % Parse varargin and assign the results to the class variables
        P = MyClassParser(this);
        processInputs(P, this, varargin{:});

        % Customize Trace and the other properties, e.g. device
        % communication parameters
        this.Trace.name_x = 'Time';
        this.Trace.name_y = 'Voltage';

        % Create communication object using a method from MyDataSource
        connect(this);              

        % Set up the list of communication commands
        createCommandList(this);
    end

    function readTrace(this)
        .... % Read x and y from the device

        this.Trace.x = x;
        this.Trace.y = y;
        triggerNewData(this);
    end
end
```   

## Non-SCPI instruments
Can still benefit from the functionality of other superclasses. An example of such is `MyPreifferTpg`. The main difference from the previous case is that the read and write functions must be supplied explicitly when adding commands.
```matlab
classdef MyPfeifferTpg < MyInstrument & MyCommCont & MyGuiCont

<<...>>

function createCommandList(this)
            addCommand(this, 'pressure', ...
                'readFcn', @this.readPressure, ...
                'default', [0, 0]);

            <<...>>
end
```

## Non-VISA instruments
Such instruments need to define their own communication methods mimicking those of `MyCommCont` in order to be compatible with some of the superclasses. The essential to duplicate methods are `idn`, `openComm`, `query(write)String` to be compatible with `MyInstrument`, and `query(write)Strings` to be compatible with `MyScpiInstrument`. An example of such class is `MyNewpTlb6700`.

```MATLAB
classdef MyNewpTlb6700 < MyScpiInstrument & MyGuiCont

<<...>>
function result = queryString(this, str)
      ...
end

function result = queryStrings(this, str)
      ...
end

function result = writeString(this, str)
      ...
end

function result = writeStrings(this, str)
      ...
end
```

## Instrument classes from scratch
Some instruments may be not derived from any of the superclasses in this package. Creating such instrument class is justified when
1. The goal of the instrument is not to acquire traces and send them to `MyDaq` but rather to provide information about the measurement conditions to other objects.
2. The physical device communicates with the computer in a way that is not compatible with `MyCommCont`, e.g. the communication is not text-based or there is no associated communication object.

Example of an isolated instrument class is `MyHfWs`, which is directly derived from the MATLAB built-in `handle` class
```matlab
classdef MyHfWs < handle
```
Its main purpose is to read out the laser wavelength and provide this information for the metadata of traces acquired by other instruments.

## Instruments with GUIs
Instruments with GUIs are subclasses of `MyGuiCont`. The purpose of this superclass is to standardize the way instrument objects create and store GUIs. By convention, this is all that instrument objects are allowed do with GUIs, in particular they should not directly manipulate any GUI elements, as the synchronization is handled by `MyGuiSync` objects within apps.

`MyGuiCont` provides public method `createGui` that starts an app with name stored under `gui_name` property. By default the GUI name is derived by replacing "My" by "Gui" in the class name, for example for a class named "MyAllmeter2000" is "GuiAllmeter2000".

Example definition of class `MyNewpTlb6700` that uses the same GUI as `MyNewpTlb6300`
```matlab
classdef MyNewpTlb6700 < MyScpiInstrument & MyGuiCont

<<...>>

methods (Access = public)
    function this = MyNewpTlb6700(varargin)

        <<...>>

        % Specify GUI name explicitly as the default value would be
        % GuiNewpTlb6700
        this.gui_name = 'GuiNewpTlb';
    end
end

<<...>>
```

A valid GUI app must accept the instrument object as first argument, inside `createGui` the following happens (with `this` being the instrument object): 
```matlab
this.Gui = feval(this.gui_name, this);
```

## Instruments with loggers
An instrument class can declare a public `createLogger` method (which is not enforced by any superclass), returning a `MyLogger` object. In this way a logger associated with the instrument will automatically appear in `MyDaqMenu`.

Example declaration from `MyPfeifferTpg`
```matlab
function Lg = createLogger(this, varargin)

    % This is the function executed periodically by the logger
    function p = MeasPressure()          

        % Sync the class properties which also will tirgger an
        % update of all the guis to which the instrument is linked
        sync(this);
        p = this.pressure;
    end

    Lg = MyLogger(varargin{:}, 'MeasFcn', @MeasPressure);

    % Assign names to the log table columns        
    pu = this.pressure_unit;
    Lg.Record.data_headers = {['P ch1 (' pu ')'], ['P ch2 (' pu ')']};
end
```
