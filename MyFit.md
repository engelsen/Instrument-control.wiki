# MyFit

The main goal of `MyFit` is to be a generalizeable fitting program where it is simple to add new fits. It has sliders to adjust initial parameters, and the corresponding function can be viewed along with the data in a plot. 

## this=MyFit(varargin)

The constructor function. Has only optional inputs to be provided in the form `ParameterName`, `ParameterValue`. The optional inputs are as follows:

`fit_name`: The fit name to be used. This determines which fit the class is initialized with. The default is `linear`. The valid fit names are `linear`, `quadratic`, `exponential`, `lorentzian` and `gaussian`.   
`Data`: This is a `MyTrace` object that contains the data to be fitted to. The data can be provided directly by giving a `MyTrace` object as input or by providing the optional `x` and `y` inputs.  
`Fit`: This is a `MyTrace` object that contains the `xf` and `yf` values of the fitted output. It can also be initialized by the user if desired.  
`x` and `y`: If these optional inputs are given and the `Data` MyTrace object is not, `x` and `y` are put into the `Data` field of the class.
`enable_gui`: If enabled, the GUI is created.
`enable_plot`: If enabled, the class will automatically plot the fit function with initial parameters as well as the fitted function after the fit is performed.  
`plot_handle`: The plot handle the class will plot in.

## delete(this)

Delete function for the class. Cleans up lines plotted by the instance. Called by the close function of the GUI.

## createParser(this)

Creates the `inputParser` that is used to parse the inputs of the constructor function.

## parseInputs(this)

Takes the inputs given to the `inputParser` and puts them into the appropriate properties of the class.

## addFit(this)

Adds a model to the list of models. The function automatically generates an anonymous function corresponding to the model, to aid the plotting of the model with the given initial parameters from the GUI.

## createFitStruct(this)

Uses the `addFit` function to populate the `struct` which contains the details of each model. 

## plotFit(this)

Plots the currently saved fit using `MyTrace` capabilities. 

## fitTrace (this)

Performs the fit to the data, depending on the chosen model. Also triggers the `NewFit` event that other objects can use to hook into the `MyFit` framework.

## doFit (this)

Performs the fit (unless it is a `polyfit`) with the corresponding initial parameters, upper and lower bounds. Stores the metadata in the class.

## genInitParams(this)

Generates initial parameters depending on the data and the chosen model. The functions that make the initial parameters are not class functions and simply take `x` and `y` as inputs.

## createGui(this)

This function creates the GUI. It uses sliders from Java (`JSlider`) through the `uicomponent` package. It also relies on GUI Layouts from the `uix` package to make the GUI resizeable. Notably, it is capable of generating a GUI from any fit function and has a `switch/case` block for customization according to fit function. The panels at the bottom allow adjustment of the initial parameters through edit boxes and slider bars. If `enable_plot` is on and a `plot_handle` is provided to the class, the fit function described by the given initial parameters is plotted live in the given `plot_handle`. This allows the user to compare the initial parameters to the data in a hopefully intuitive way.

## updateGui(this)

Used to update the GUI if the initial parameters for the fit is changed elsewhere, one example being when a fit is performed and the new initial parameters are set to the fitted parameters.

## plotInitFun(this)

This function plots the model using the given initial parameters. It is called by the callback function of the edit boxes and sliders of the GUI. It is optimized to plot quickly, to give the user low delay when interacting with the GUI.