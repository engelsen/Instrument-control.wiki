## MyGuiSync

The App Designer tool in MATLAB is an efficient way to create user interfaces. However, when the number of variables (most commonly object properties) to be controlled by GUI becomes large, their handling is not so easy any more. The package contains a utility class, `MyGuiSync`, that is intended to address this problem.

The class implements correspondence between object properties and GUI elements: whenever an object property changes its value, the linked GUI elements are updated and whenever the user changes the value of GUI element, the object property is updated. Tracking the changes of object properties is implemented using PostSet callbacks for properties that are SetObservable, those which are not are synchronized with GUI elements whenever any other linked property changes.    

The main advantages of using ``MyGuiSync`` are the following:

1. The underlying object has no knowledge of GUI, which reduces its complexity, allows to focus on the functionality and simplifies debugging.
1. There is no need to manually create callbacks for all the object properties that need to be interfaced in the GUI, which reduces complexity of the GUI. For example, some instrument classes contain tens of properties that need to be interfaced, and defining corresponding callbacks manually would be an arduous and repetitive task.

In addition, there are a number of time-saving features, including
1. The existing of GUI can be linked to the existing of object – when one is deleted then the other one is deleted as well.
1. Multiple GUIs can be linked to different properties of one object at the same time.
1. If an instrument command is linked to a GUI element which has a lists of values, then this list is populated from the list of values of the command.
1. "Editable" status of GUI elements is handled automatically based on the write access of linked object properties.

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

        % Link the Title property of GaugePanel1 to the first element of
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
Notice the following
* None of the elements in this GUI are editable, but if they were, addLink statements would automatically create ValueChanged callbacks.
* Links can be established not only for object properties, but for sub-properties, elements of arrays, structure fields or any combination of the above.
* There are output processing functions that are applied to the values of properties before they are assigned to the values of GUI elements. This can be done, for example, to convert numeric values to strings or to customize the display of strings as in the code above.
