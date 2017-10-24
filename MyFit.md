# MyFit

The main goal of `MyFit` is to be a generalizeable fitting program where it is simple to add new fits. It has sliders to adjust initial parameters, and the corresponding function can be viewed along with the data in a plot. 

## this=MyFit(varargin)

The constructor function. Has only optional inputs to be provided in the form `ParameterName`, `ParameterValue`. The optional inputs are as follows:

`fit_name`: The fit name to be used. This determines which fit the class is initialized with. The default is `linear`. The valid fit names are `linear`, `quadratic`, `exponential`, `lorentzian` and `gaussian`.   


## createGui(this)

This function creates the GUI. It uses sliders from Java (`JSlider`) through the `uicomponent` package. It also relies on GUI Layouts from the `uix` package to make the GUI resizeable. Notably, it is capable of generating a GUI from any fit function and has a `switch/case` block for customization according to fit function. The panels at the bottom allow adjustment of the initial parameters through edit boxes and slider bars. If `enable_plot` is on and a `plot_handle` is provided to the class, the fit function described by the given initial parameters is plotted live in the given `plot_handle`. This allows the user to compare the initial parameters to the data in a hopefully intuitive way.