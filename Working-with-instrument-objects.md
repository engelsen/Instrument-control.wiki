## Creating an instrument object
Although an instrument class can be instantiated directly, provided the interface and address of physical device are known,

```MATLAB
% This creates an instrument object that can be used
% from the command line
Instr = MyTekRsa('interface', interface, 'address', address);

% This creates a graphical interface for Instr using
% a method provided by MyGuiCont
createGui(Instr);
```

it is far more convenient to create instrument objects by using `runInstrument` function. This function is called as
```MATLAB
% This creates an instrument object only
Instr = runInstrument('RSA5000');
```
or

```MATLAB
% This creates an instrument object with GUI
Instr = runInstrument('RSA5000', 'enable_gui', true);
```
where 'RSA5000' is the name of the instrument in local settings.

`runInstrument` is a high-level function that creates instrument objects, adds them to `MyCollector` and performs their initialization. Namely, it does the following:
1. First of all, it checks if an instrument with the same name already exists in the collector. If it does, an the exiting object is returned by the function.
1. Creates a new instrument objects loading its interface, address and potentially other options from local settings.
1. Adds the newly created instrument to the collector.
1. Calls `openComm`, `idn` and `sync` methods if the instrument object has such.
1. If `enable_gui` is `true`, it creates GUI and displays the instrument name as figure title.

## Configuring instruments
Once an instrument object is created, settings its properties (*commands* of `MyInstrument`) from the command line will pass the new values to physical device and trigger the updating of GUI. For example setting
```matlab
Instr.span = 1e6; % Hz
```
will change the spectrum analyzer span. Notice that changing the span will also affect other properties, namely `start_freq` and `stop_freq`. In `MyInstrument` subclasses by default all commands are read out after one is set and in this way all class properties remain up to date. This behavior is controlled by `auto_sync` property and can be switched off by setting
```matlab
Instr.auto_sync = false;
```
which could be useful, for example, if the communication speed is critical.
