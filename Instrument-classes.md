The package contains a number of classes that implement communication with various physical hardware. At the same time one of the main goals of this package is to provide a simple framework for creating new instrument classes and incorporating them in the data acquisition system with minimum efforts. 

We describe below basic procedures that help to create new instrument classes.

## Isolated instruments
Some instruments may be not derived from any of the classes in this package, they do not send data to `MyDaq` in this case. Creating such instrument class is meaningful when it is intended not to acquire traces but to provide information about measurement conditions. For example, `MyHfWs` is a class that reads wavelength which is added to the metadata of all traces acquired by other instruments if this instrument is running.

## Subclasses of `MyInstrument`

## Subclasses of `MyScpiInstrument`
  
