## Local base directory and local settings
The data acquisition system set up on a local computer stores its settings in the *local base directory* in a MATLAB file named `LocalInstrumentControlSettings.mat`. In fact, the local base directory is *defined* as the directory that contains this file (or which contains such file and first occurs on the MATLAB path).

Typically, there is no need to manipulate local settings from the command line, as they can be edited from GUIs. In particular, the information about connected instruments (their names, addresses, ways of communication etc) is stored as `InstrumentList` and can be edited using [`MyInstrumentManager`](MyInstrumentManager.md). The rest of the settings, including `AnalysisRoutineList` used by `MyDaq`, can be edited from the "settings" tab of `MyDaqMenu`.

Still for completeness we overview utility functions that can be used perform arbitrary manipulations with the settings. The name of the local base directory can be obtained by calling
```matlab
>> getLocalBaseDir()

ans =

    'C:\MATLAB Instrument Control Local'
```
Since the local directory is defined by the location of `LocalInstrumentControlSettings.mat`, it is sufficient to move this file (while keeping it on the MATLAB path) in order to change the local directory.

All the local settings are stored as structure fields in `LocalInstrumentControlSettings.mat`, they can be retrieved by `getLocalSettings` function. Called with no arguments this function returns the entire structure with settings:
```matlab
>> getLocalSettings()

ans =

  struct with fields:

    measurement_base_dir: 'M:\Measurement campaigns'
          InstrumentList: [1×2 MyInstrumentDescriptor]
     AnalysisRoutineList: [13×1 struct]
          DaqColorScheme: [1×1 struct]
             ColorScheme: [1×1 struct]
```

If a setting name is provided, only the corresponding value is returned:

```matlab
>> getLocalSettings('measurement_base_dir')

ans =

    'M:\Measurement campaigns'
```
The values of local settings can be set from the command line by calling

```matlab
setLocalSettings('setting_name', value)
```
A local setting can be removed by `rmLocalSettings('setting_name')`.
