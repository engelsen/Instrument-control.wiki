Each instrument class (with rare exceptions) has a corresponding graphical user interface which can be found in [\GUIs folder](../blob/master/GUIs). Instrument GUIs are implemented as MATLAB apps and use a generic and mostly programmatic framework to establish the correspondence between instrument object properties and GUI control elements.  

The level of generality of GUIs is higher or equal to that of the instrument classes, i.e. sometimes the same GUI can be used with different instrument classes but no instruments have more than one GUI. For example, `GuiScope` works with all of the scope classes. 

An instrument object is embedded in its GUI app under then name `app.Instr`. Typical instantiation of instrument with its GUI looks like this
```MATLAB
Instr=MyRsa(interface, address); % This creates an instrument object that can work independently
GI=GuiRsa(Instr); % This provides a graphical front-end
```
The convention is that after GUI is deleted (same as its figure is closed) the instrument object that is inside is deleted as well.

Synchronization between the instrument object and GUI is event based and uitilizes "links" between GUI elements and instrument properties. GUI is updated when it receives an event from the instrument and properties of the instrument object are set by GUI callbacks, which are programmatically created in many cases. The typical way it works (taking the example of `MyScpiInstrument` subclass) is the following:

Links between properties and GUI controls are created using `linkGuiElement` statements
```MATLAB
linkGuiElement(app, app.WavelenEditField, '.Instr.wavelength'); % Establish synchronization between the `wavelength` property of instrument and a uieditfield
```
The execution of this statement, broadly speaking, has two effects. First, `app.WavelenEditField.Value` is set to `app.Instr.wavelength` whenever `updateGui` function is called. Second, changing the value of `app.WavelenEditField` triggers a callback that sets `app.Instr.wavelength` to `app.WavelenEditField.Value`.  

Linking statements can refer in general to any sub-property of app, for example the following statements are also valid
```MATLAB
linkGuiElement(app, app.UpdateintervalsEditField, '.UpdTimer.Period'); % Link control to the Period property of a timer object inside the app
linkGuiElement(app, app.yminEditField, '.Axes.YLim(1)'); % Link control to the lower Y limit of the axes inside the app
```
Links can also be established with any kinds of uicontrols, not only edit fields.    

The GUIs of some non-instrument objects like `MyLogger` and `MyZiRingdown` are implemented in the same way.