The package contains a number of classes that implement communication with various physical hardware. At the same time one of the main goals of this package is to provide a simple framework for creating new instrument classes and incorporating them in the data acquisition system with minimum efforts. 

We describe below basic procedures that help to create new instrument classes.

## Isolated instruments
Some instruments may be not derived from any of the classes in this package, they do not send data to `MyDaq` in this case. Creating such instrument class is meaningful when it is intended not to acquire traces but to provide information about measurement conditions. For example, `MyHfWs` is a class that reads wavelength which is added to the metadata of all traces acquired by other instruments if this instrument is running.

## Subclasses of `MyInstrument`

## Subclasses of `MyScpiInstrument`
Adding a new instrument class that uses SCPI communication language and VISA protocol can be done the easiest

The concept of instrument class is more to access a small but most intensely used subset of the functionality of physical device rather than to create a comprehensive user interface for it. Modern data acquisition hardware often has more than one mode of operation and hundreds of settings. If very different functionalities of the same device are used for different purposes, it is recommended to create two independent instrument classes for it rather than a single large one. Aside from the benefit of reducing the complexity, such approach reduces communication delays, as instrument classes typically read out all of the device settings that they know about in order to ensure robust operation.   
