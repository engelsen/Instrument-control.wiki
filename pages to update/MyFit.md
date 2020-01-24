# MyFit

The main goal of `MyFit` is to be a generalizeable fitting program where it is simple to add new fits. It has sliders to adjust initial parameters, and the corresponding function can be viewed along with the data in a plot. The GUI is fully programmatically generated. To learn how to add a new fit to the class, read the `addFit` and `createFitsStruct` documentation.

### this=MyFit(varargin)

The constructor function. Has only optional inputs to be provided in the form `ParameterName`, `ParameterValue`. The optional inputs are as follows:

`fit_name`: The fit name to be used. This determines which fit the class is initialized with. The default is `linear`. The valid fit names are `linear`, `quadratic`, `exponential`, `lorentzian` and `gaussian`.   
`Data`: This is a `MyTrace` object that contains the data to be fitted to. The data can be provided directly by giving a `MyTrace` object as input or by providing the optional `x` and `y` inputs.  
`Fit`: This is a `MyTrace` object that contains the `xf` and `yf` values of the fitted output. It can also be initialized by the user if desired.  
`x` and `y`: If these optional inputs are given and the `Data` MyTrace object is not, `x` and `y` are put into the `Data` field of the class.
`enable_gui`: If enabled, the GUI is created.
`enable_plot`: If enabled, the class will automatically plot the fit function with initial parameters as well as the fitted function after the fit is performed.  
`plot_handle`: The plot handle the class will plot in.
`base_dir`: Base directory for saving.   
`session_name`: Folder name in which the files are put.   
`session_name`: File name for the files saved.   

### addFit(this, fit_name, fit_function, fit_tex, fit_params, fit_param_names)

Adds a model to the list of models. This is the main function used to add new models to the program. Examples can be found in the `createFitStruct` function. The function automatically generates an anonymous function corresponding to the model, to aid the plotting of the model with the given initial parameters from the GUI.

Explanation of input parameters:   
`fit_name`: The name given to the fit. This is used to initialize the class with the correct model. Should be a string.   
`fit_function`: The function used to fit, with fit parameters. Should be written in standard MATLAB form. Should be a string.   
`fit_tex`: The TeX string for display in the GUI. This is what is displayed at the top of the window. Should be a string.   
`fit_params`: A list of the fit parameters used in the fit function. Should be a cell of strings. Must be valid variable names.   
`fit_param_names`: The names (for the GUI) of each fit parameter. Should be a cell of strings.   

### createFitStruct(this)

Uses the `addFit` function to populate the `struct` which contains the details of each model. This serves as a list of the models available in the class. It is here that extra models should be added. Functionally, it works by creating a `struct` containing information about all the available fits. The `createGui` function uses this struct and the user's choice of fit to generate the GUI.

If a new fit is added, for standard functionality it will suffice to add it here. You would probably also want to add a new function for generating initial parameters under `genInitParams`. If you wish to customize the fitting routine, edit the `fitTrace` method. If it is desired to add some extra parameters (under the userpanel) for display after fitting, the `createUserGuiStruct` function should be edited, as well as the `calcUserParams` function.

### createUserGuiStruct(this)

This `struct` effectively gives the `createGui` function instructions on how to make the user panel in the GUI. The user panel is organized in different tabs, each of which have fields for editing or displaying variables. In the `UserGui` `struct`, these are organized in two substructures named `Fields` and `Tabs`. A tab is added by adding a new field under `this.UserGui.Tabs`. Every tab must have a `tab_title` (a string) field and a `Children` field (a cell). The fields are added using the `addUserField` function.

### addUserField(this, parent, tag, title, init_val,varargin)

Required parameters:  
`parent`: The parent tab for the user field. The tab must be created prior to creating the field.   
`tag`: The tag is the variable name of the GUI element. This must be a unique name, no other GUI element can have the same name.  
`title`: This is the text written to the left of the field in the GUI.   
`init_val`: This is the initial value of the field during startup.  

Optional name-value pairs:  
`enable_flag`: This lets you add a field which cannot be edited. Default value is 'on'. If you wish to have an uneditable field, set this to 'off'.    
`Callback`: This lets you add a callback for the user field, which is run whenever the field is edited.    
`conv_factor`: This lets you have a conversion factor for display purposes. E.g. if you want the field to be in MHz, you can set this to 1e6.   

The function adds a new field to a tab in the user panel. This is done by adding new fields to the `UserGui` `struct`, which is then read by `createGui` during initialization of the GUI. Every user field has an associated dynamic property which is added during initialization of the class. This dynamic property is a dependent property, which uses the GUI value as a single point of truth. The dynamic properties are added using the function `addUserProp` and use the generic set and get functions `getUserVal` and `setUserVal`. 

### calcUserParams(this)

This function is called after fitting to calculate the user parameters associated with the fit. New calculation routines can be added here if new user properties are added to the fit. Note that some of the calculations use the `CalVals` structure, which stores calibration values supplied externally. The main example here is the `line_spacing` variable, which is commonly pushed into `MyFit` from `MyDaq` using the reference cursors, for e.g. calibration of absolute frequency.

### initCalVals(this)

This function simply sets the initial values of the `CalVals` struct, which is used to provide calibration values to the `calcUserParams` function.

### fitTrace (this)

Performs the fit to the data, depending on the chosen model. Also triggers the `NewFit` event that other objects can use to hook into the `MyFit` framework.

### doFit (this)

Performs the fit (unless it is a `polyfit`) with the corresponding initial parameters, upper and lower bounds. Stores the metadata in the class.

### genInitParams(this)

Generates initial parameters depending on the data and the chosen model. The functions that make the initial parameters are not class functions and simply take `x` and `y` as inputs.

### createGui(this)

This function creates the GUI. It uses sliders from Java (`JSlider`) through the `uicomponent` package. It also relies on GUI Layouts from the `uix` package to make the GUI resizeable. Notably, it is capable of generating a GUI from any fit function and has a `switch/case` block for customization according to fit function. The panels at the bottom allow adjustment of the initial parameters through edit boxes and slider bars. If `enable_plot` is on and a `plot_handle` is provided to the class, the fit function described by the given initial parameters is plotted live in the given `plot_handle`. This allows the user to compare the initial parameters to the data in a hopefully intuitive way.

### plotInitFun(this)

This function plots the model using the given initial parameters. It is called by the callback function of the edit boxes and sliders of the GUI. It is optimized to plot quickly, to give the user low delay when interacting with the GUI.