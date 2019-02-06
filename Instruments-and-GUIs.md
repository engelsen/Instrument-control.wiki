## Instantiation of GUIs
 
Each instrument class (with rare exceptions) has a corresponding graphical user interface which can be found in [GUIs folder](../../tree/master/GUIs). Instrument GUIs are implemented as MATLAB apps and use a generic and mostly programmatic framework to establish the correspondence between instrument object properties and GUI control elements.  

The level of generality of GUIs is higher or equal to that of the instrument classes, i.e. sometimes the same GUI can be used with different instrument classes but no instruments have more than one GUI. For example, `GuiScope` works with all of the scope classes. 

An instrument object is embedded in its GUI app under then name `app.Instr`. Typical instantiation of instrument with its GUI looks like this
```MATLAB
% This creates an instrument object that can be used from command line or in a script
Instr=MyRsa(interface, address); 

% This provides graphical interface
GI=GuiRsa(Instr); 
```
The convention is that after GUI is deleted (same as its figure is closed) the instrument object that is inside is deleted as well.

## Synchronization

Synchronization between the instrument object and GUI is event based and utilizes "links" between GUI elements and instrument properties. GUI is updated when it receives an event from the instrument and properties of the instrument object are set by GUI callbacks, which are programmatically created in many cases. The typical way it works is the following:

Links between properties and GUI controls are created using `linkGuiElement` statements
```MATLAB
% Establish synchronization between the 'wavelength' property of instrument and a uieditfield
linkGuiElement(app, app.WavelenEditField, '.Instr.wavelength'); 
```
The execution of this statement, broadly speaking, has two effects. First, `app.WavelenEditField.Value` is set to `app.Instr.wavelength` whenever `updateGui` function is called. Second, changing the value of `app.WavelenEditField` triggers a callback that sets `app.Instr.wavelength` to `app.WavelenEditField.Value`. Such link statements are assembled in `createLinks` methods of apps that are executed once during the app construction. The example below is for `MyZiRingdown` 
```MATLAB
function createLinks(app)
    linkGuiElement(...);
    linkGuiElement(...);
    linkGuiElement(...);
    ...
end

% App initialization function
function startupFcn(app, Instrument)
    app.Instr = Instrument; % Store the instrument object
    ...
    % Listen to instrument property changes
    app.Listeners.NewSetting=addlistener(app.Instr,'NewSetting',@(~,~)updateGui(app));        
    ...
    createLinks(app);
    updateGui(app); 
end
```  
In this example the instrument class defines an event `NewSetting` that is triggered whenever a new instrument setting is assigned (the change is typically confirmed by reading back the value from the physical device). We should stress here the fact that assignment of a single property triggers an update of all the GUI elements as in general instrument properties are not independent and changing one may affect some others. A good example of a set of dependent properties is `start_freq`, `stop_freq`, `span` and `center_freq` of MyRsa. Here setting `center_freq` clearly changes `start_freq` and `stop_freq`, which is adequately reflected by GUI controls since all the linked elements are updated when `center_freq` changes.  


## Capabilities of `linkGuiElement(app, Elem, tag)`
Any app-based GUI can use `linkGuiElement` in the way described above, not only instrument control panels. In general linking statements can refer to any sub-property of `app`, for example the following assignments are valid
```MATLAB
% Link control to the Period property of a timer object inside the app
linkGuiElement(app, app.UpdateintervalsEditField, '.UpdTimer.Period'); 

% Link control to the lower Y limit of the axes inside the app
linkGuiElement(app, app.yminEditField, '.Axes.YLim(1)'); 
```
Links can also be established with any uicontrols, not only edit fields.

`linkGuiElement` does not _always_ automatically assigns a callback for control value change. Rather it tries to automatically decide if such callback is indeed appropriate. In particular, a callback is not assigned if

1. `Elem` already has `ValueChangedFcn` defined in AppDesigner.
2. `Elem` is disabled or non-editable.
3. `tag` refers to a read-only, Constant or Abstract property of an object within app.
4. Name-value pair `'create_callback',false` is explicitly supplied to the function. 

`linkGuiElement` can handle assignment of a logical variable to `uilamp` in order to create an indicator, like in the example below
```MATLAB
% Switch between two lamp colors based on the value of logical variable 'recording'
% No callback is created in this case
linkGuiElement(app, app.RecordingLamp, '.Instr.recording');
```

The behavior of `linkGuiElement` can be further customized using name-value pairs
1. `in_proc_fcn` and `out_proc_fcn` - functions that are applied before the assignment to object property and before display, respectively. I.e. `app.(tag) = in_proc_fcn(Elem.Value)` and `Elem.Value=out_proc_fcn(app.(tag))`.
1. `input_presc` - a special case of processing function, with it the correspondence becomes `app.(tag) = Elem.Value/input_presc` and vice versa `Elem.Value=app.(tag)*input_presc`.
1. `elem_prop` - allows linking of other property than `Value` of the control, for example `Color`.
1. `init_val_list` - option that is relevant to `uidropdown` linked to a command of `MyScpiInstrument` subclass that has an associated list of acceptable values. With `init_val_list, true` the uidropdown content is initialized using the command list of values. 

## App utilities
`linkGuiElement` is one of the functions from [App utilities](../../tree/master/Utility%20functions/App%20utilities). This set of functions mimics methods of a superclass from which all the instrument GUIs could be derived (unfortunately, MATLAB does not support subcalssing of apps as for R2018a). The other functions include

1. `relinkGuiElement` - change the target property assigned to a GUI control element
1. `updateLinkedElement` and `updateLinkedGuiElements` - update the displayed value of one or all of the GUI elements, respectively. `updateLinkedElement` incorporates additional functionality rather than just assigning value, for example it can apply an arbitrary function before the assignment to ensure format correspondence. A single `updateLinkedElement` can be used for updating a limited number of elements more frequently than the others.
1. `updateGui`, pseudonym for `updateLinkedGuiElements`. The main idea is that this function can (but does not has to) be overloaded by an app method to incorporate additional functionality like updating accessibility of control elements or updating data in axes. 
1. `genericValueChanged` - generic callback function that is assigned by `linkGuiElement` to `app.Element.ValueChangedFcn`. 
1. `initInstrGui` - relevant for `MyScpiInstrument` subclasses. Does not do anything except for assigning listeners for `NewData` and `PropertyRead` events that update GUI.
1. `deleteInstrGui` - delete all listeners for synchronization events (which are expected to be stored in `app.Listeners` structure), delete the instrument object and clear the global variable name for the app.


## Details of implementation

Importantly, as of the release R2018a MATLAB apps do not officially support automatic assignment of callbacks. Therefore it needs to be done in a not very clean way by manually introducing a public wrapper for `createCallbackFcn` inside every app that uses the linking mechanism described here.
```MATLAB
methods (Access = public)     
    % Automatic callback assignment function
    function cb = createGenericCallback(app)
        cb = createCallbackFcn(app,...
            @(src, event)genericValueChanged(src, event), true);
    end
end
```
