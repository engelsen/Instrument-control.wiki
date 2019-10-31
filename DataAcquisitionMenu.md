`DataAcquisitionMenu` is a root GUI that provides interface to start new and manage existing instrument control objects, start `MyDaq` and change local settings.

## Programs tab
![](https://github.com/engelsen/Instrument-control/wiki/figures/DaqMenu-main-tab.png)

This is the main tab of `DataAcquisitionMenu`. It shows the list of measurement routines and instruments. This list is local for each computer, it is composed from two sources
1. "run" files located in the measurement base directory
1. Entries in the `InstrumentList` for which control class is indicated

A program from the list can be started by pushing the "Run" button. In the case of instruments it creates an instance of the instrument class and starts it together with control panel. "Run in background", on the opposite, does not start the control panel, but only adds the instrument instance to `MyCollector` so it can contribute to the measurement metadata.

`MyDaq` can be also started from this tab in the same way as other programs.

"Instrument manager" button opens [`InstrumentManager`](InstrumentManager) that can be used to add/remove instruments to the local configuration.

## "run" files
Users can add entries to the list, displayed in `DataAcquisitionMenu` and in the drop-down menu of the GUI of `MyDaq` by adding "run". Run files are MATLAB functions which have no input arguments, located in the local base directory and have names starting with "run". In general there are no further restrictions on the content of run files and operations it performs. `DataAcquisitionMenu` displays the comment headers of these files in the File header field.

Run files can carry additional information specified in their comment headers as `%property=value`. This information is processed by the utility function `menuFromRunFiles` that `DataAcquisitionMenu` and `MyDaq` use to compose the displayed lists. For example the statement
```matlab
%show_in_daq=false
```
results in that the run file is shown in `DataAcquisitionMenu` by not in the dropdown of `MyDaq` GUI.

Example of a "run" file:
```matlab
%data_source=true
%title=Ecdl850Scan

function runEcdl850Scan()

    % Get the unique instance of MyCollector
    C = MyCollector.instance();

    name = 'Ecdl850Scan';
    if ~ismember(name, C.running_instruments)

        % Create an instrument instance
        App = NewportTlbScan( ...
            'scope_name', 'Dpo4034nano2', ...
            'laser_name', 'ECDL850He3');

        % Add instrument to Collector
        addInstrument(C, name, App);

        % Display the instrument's name
        Fig = findFigure(App);
        if ~isempty(Fig)
           Fig.Name = char(name);
        else
           warning('No UIFigure found to assign the name')
        end

        % Apply color scheme
        applyLocalColorScheme(Fig);

        % Move the app figure to the center of the screen
        centerFigure(Fig);
    else
        disp([name ' is already running'])
        App = getInstrument(C, name);

        setFocus(App);
    end
end
```

## Analysis routine tab
![](https://github.com/engelsen/Instrument-control/wiki/figures/DaqMenu-analysis-routines-tab.png)

Entries in this table are used to initialize the analysis routine menu of `MyDaq`.

## Collector tab
![](https://github.com/engelsen/Instrument-control/wiki/figures/DaqMenu-collector-tab.png)

This tab can be used to view/remove the instrument objects in Collector (the instrument objects are added by running the programs from the main tab)
