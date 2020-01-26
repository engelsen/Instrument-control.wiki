## MyGuiSync

The App Designer tool in MATLAB is an efficient way to create user interfaces. Nevertheless, when the number of variables (most commonly object properties) to be interfaced by GUI is large, the handling of callbacks one by one may be not so convenient. The utility class `MyGuiSync` is intended to address this problem.

The class implements a mechanism to establish the correspondence between object properties and GUI elements: whenever an object property changes its value, the linked GUI elements are updated and whenever the user changes the value of GUI element, the object property is updated. Tracking the changes of object properties which are SetObservable is done with the help of PostSet callbacks, those properties which are not SetObservable are synchronized with GUI elements whenever any other linked property changes.   

The main advantages of using ``MyGuiSync`` are the following:

1. The underlying object to be interfaced has no knowledge of GUI, which reduces its complexity, allows to focus on the functionality and simplifies debugging.
1. There is no need to manually create callbacks for all the object properties that need to be represented in the GUI, which reduces the complexity of the GUI. For example, some instrument classes contain tens of properties, and defining all the associated callbacks manually would be an arduous and repetitive task.

In addition, there are a number of time-saving features, including
1. The existing of GUI can be linked to the existing of object – when one is deleted then the other one is deleted as well.
1. Multiple GUIs can be linked to different properties of one object at the same time.
1. If an instrument command is linked to a GUI element which has a lists of values, then this list is populated from the list of values of the command.
1. "Editable" status of GUI elements is handled automatically based on the write access of linked object properties.

## GUI links
The main functional part of `MyGuiSync` is `addLink` method with syntax
```matlab
addLink(this, Elem, prop_ref, varargin)
```
This method is used to declare, usually during the startup function of the app GUI, that an object property and the value of a GUI element need to be synchronized. In its simplest form the method accepts two arguments, the handle of the GUI element and the path to the desired property. In the example below,

```matlab
addLink(app.GuiSync, app.SpanHzEditField, 'Instr.span');
```
the "Value" property of SpanHz edit field is linked to the "span" property of an instrument object that is stored within the app (if one wanted to refer to this property from inside the app one would type "app.Instr.span", that's all that `addLink` needs to know).

The single line of code above does the following
1. A callback for PostSet event triggered by "span" property is created which updates the GUI element whenever the value of span changes.
1. A "ValueChangedFcn" is created for the GUI element, which updates the class property whenever a new value is inputed by the user.

The behavior of `addLink` can be customized by specifying options as name-value arguments. Some of the options are described below.

## addLink

Links can be established not only for simple object properties, but for sub-properties, elements of arrays, structure fields or any combination of them. For example the following assignments are valid
```MATLAB
% Link control to the Period property of a timer object inside the app
addLink(app.GuiSync, app.UpdateintervalsEditField, '.UpdTimer.Period');

% Link control to the lower Y limit of the axes inside the app
addLink(app.GuiSync, app.yminEditField, '.Axes.YLim(1)');
```

`addLink` does not _always_ assign a callback for control value change. Rather it tries to decide if such callback is indeed appropriate. A callback is not assigned if

1. `Elem` already has `ValueChangedFcn` defined in AppDesigner.
2. `Elem` is disabled or non-editable.
3. `prop_ref` refers to a read-only, Constant or Abstract property of an object within app.
4. Name-value pair `'create_elem_callback', false` is explicitly supplied to the function.

`addLink` can handle assignment of a logical variable to `uilamp` in order to create an indicator, like in the example below
```MATLAB
% Switch between two lamp colors based on the value of logical
% variable 'recording'. No callback is created in this case
addLink(app.GuiSync, app.RecordingLamp, '.Instr.recording');
```

The behavior of `addLink` can be customized by specifying options as name-value arguments. Some of the options are listed below.

1. `inputProcessingFcn` and `outputProcessingFcn` – functions that are applied before the assignment to object property and before the display, respectively. I.e. `app.(prop_ref) = inputProcessingFcn(Elem.Value)` and `Elem.Value = outputProcessingFcn(app.(prop_ref))`.
1. `input_prescaler` – a special case of processing function, with it the correspondence becomes `app.(prop_ref) = Elem.Value/input_prescaler` and vice versa `Elem.Value = app.(prop_ref)*input_prescaler`.
1. `elem_prop` – allows linking of other property than `Value` of the control, for example `Color`.
1. `map` – defines a simple mapping. For example, specifying
`addLink(app.GuiSync, app.LogscaleyMenu, 'Axes.YScale', 'map', {{'log', 'linear'}, {'on', 'off'}})`
allows to control the appearance of y axis of a plot by `Checked` property of a `uimenu`.

## Example GUI
For example we consider a simple GUI for the Pfeiffer gauge controller represented by the class `MyPfeifferTpg` (the GUI is `GuiPfeifferTpg`).

For instrument objects, by convention the GUI must take an object instance as its first argument.

The instrument GUI looks as follows
![](https://github.com/engelsen/Instrument-control/wiki/figures/GuiPfeifferTpg.png)

The code of the GUI app looks like this
```matlab
  <<...>>

properties (GetAccess = public, SetAccess = protected)
    GuiSync
    Instr   % Instance of MyPfeifferTpg object
end

methods (Access = private)

    % Method containing the list of linking statements establishing
    % the correspondence between instrument properties and GUI elements
    function createLinks(app)

        % Link the value of PDisp1 text edit field to the first
        % element of array of pressure readings
        addLink(app.GuiSync, app.PDisp1, 'Instr.pressure(1)', ...
            'outputProcessingFcn', @app.printPressure);

        % Link the "Title" property of GaugePanel1 to the first element of
        % the cell containing the pressure reading status strings
        addLink(app.GuiSync, app.GaugePanel1, 'Instr.gauge_stat{1}', ...
            'elem_prop', 'Title', ...
            'outputProcessingFcn', @app.printStat1);

        <<...>>
    end

    function str = printPressure(app, p)
        str = sprintf('%.2e %s', p, app.Instr.pressure_unit);
    end

    function str = printStat1(app, stat)
        str = sprintf('Gauge 1: %s, %s', app.Instr.gauge_id{1}, stat);
    end

    <<...>>
end

% Callbacks that handle component events
methods (Access = private)

    % Code that executes after component creation
    function startupFcn(app, Instrument)

        % Store the instance of MyPfeifferTpg object
        app.Instr = Instrument;

        % Supply the instrument object and specify it as app kernel,
        % which means that the app should be closed if the object
        %is deleted externally
        app.GuiSync = MyGuiSync(app, 'KernelObj', Instrument);

        createLinks(app);
    end
end
```
Note the following aspects
* In this example, none of the GUI elements are editable, so `addLink` statements do not create ValueChanged callbacks.
* Links can be established not only for object properties, but for sub-properties, elements of arrays, structure fields or any combination of the above.
* There are output processing functions that are applied to the values of properties before they are assigned to the values of GUI elements. This can be done, for example, to convert numeric values to strings or to customize the display of strings as in the code above.
* The gauge status string is linked to the "Title" property of a panels by specifying `elem_prop, 'Title'`. By default, `elem_prop` is equal to `'Value'`, so when linking to the "Value" property of a GUI element this option does not need to be specified explicitly.
