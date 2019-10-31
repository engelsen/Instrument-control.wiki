## ! This page is outdated

The package contains a number of classes that implement communication with various physical hardware. At the same time one of the main goals of this package is to provide a simple framework for creating new instrument classes and incorporating them in the data acquisition system with minimum efforts.

We describe below basic procedures that help to create new instrument classes.

The concept of instrument class is more to access the most intensely used subset of the functionality of physical device rather than to create a comprehensive user interface for it. Modern data acquisition hardware often has more than one mode of operation and hundreds of settings. If very different functionalities of the same device are used for different purposes, it is recommended to create two independent instrument classes for the same device rather than a single large one. Aside from the benefit of reducing the complexity, such approach reduces communication delays, as instrument classes typically read out all of the device settings that they know about in order to ensure robust operation.

## Subclasses of `MyScpiInstrument`
It is the easiest to add new instrument class to the package if the hardware supports SCPI communication language and the VISA protocol. Examples of such classes are `MyTekDpo` and `MyTekRsa`.

Making a new class in this case consists of only two steps
1. Make a list `addCommand` statements that contain SCPI commands referring to relevant settings. These commands are placed by convention in `createCommandList` method that is executed during the class construction.
2. If the instrument is supposed to acquire traces, create some kind of "readTrace" method that reads data from the device, assigns it to `Trace` property and triggers `NewData` event to send the data to `MyDaq`.

Example below shows the implementation of a simple class containing two commands, `trig_lev` and `trig_slope`
```matlab
methods (Access=protected)
    function createCommandList(this)
        % trigger level
        addCommand(this, 'trig_lev', ':TRIGger:A:LEVel', 'default',1,...
            'fmt_spec','%e');
        % trigger slope
        addCommand(this, 'trig_slope', ':TRIGger:A:EDGE:SLOpe',...
            'default', 'RISe', 'val_list',{'RISe','FALL'}, 'fmt_spec','%s');
        % Other commands can go next
    end
end

methods (Access=public)
    % Class constructor
    function this=MyNewInstrClass(interface, address, varargin)
        % Call the constructor of superclass explicitly
        this@MyScpiInstrument(interface, address, varargin{:});
        % Customize Trace and the other properties, e.g. device
        % communication parameters
        this.Trace.name_x='Time';
        this.Trace.name_y='Voltage';
    end

    function readTrace(this)
        .... % Read x and y from the device

        this.Trace.x = x;
        this.Trace.y = y;
        triggerNewData(this);
    end
end
```   

## Subclasses of `MyInstrument`
If an instrument does not communicate using SCPI commands but still uses VISA, serial or TCPIP protocol it is typically still useful to make it a subclass of [`MyInstrument`](MyInstrument), which is more generic than `MyScpiInstrument`. This class implements creation/deletion of the communication object and opening/closing communication.

## Subclasses of `MyDataSource`
Should be used when physical device uses a non-standard communication protocol but acquires traces.

## Isolated instruments
Some instruments may be not derived from any of the classes in this package. Creating such instrument class is meaningful when
1. The instrument is intended not to acquire measurement traces and send them to `MyDaq` but rather to provide information about measurement conditions.
2. The physical device uses a communication protocol that is not covered by `MyInstrument`

For example, `MyHfWs` is a class that reads wavelength which is added to the metadata of all traces acquired by other instruments if this instrument is running.
