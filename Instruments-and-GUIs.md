# ! This page is outdated

## Instantiation of GUIs

Each instrument class (with rare exception) has a corresponding graphical user interface in [GUIs folder](../../tree/master/GUIs). Instrument GUIs are implemented as MATLAB apps and use a generic and mostly programmatic framework to establish the correspondence between instrument object properties and GUI control elements.  

Typically, instantiation of an instrument with its GUI looks like this:
```MATLAB
% This creates an instrument object that can be used
% from the command line
Instr = MyRsa('interface', interface, 'address', address);

% This invokes graphical interface
createGui(Instr);
```
The convention is that after the GUI is deleted (same as if its figure is closed) the instrument object inside is deleted as well.
