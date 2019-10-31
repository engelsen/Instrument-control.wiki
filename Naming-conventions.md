In the project the following conventions are widely adopted, understanding which facilitates the interpretation of code

* Simple variables are named all lowercase, with underscore separating words, for example: `photon_count`, `plot_time`. This is used for strings, numbers and arrays.
* Functions are named camelCase, first letter is small. For example: `plotSpectrum`, `acquireData`
* Classes, objects and structures (which can be subreferenced using ".") are named CamelCase with first letter big. For example: `MyTrace`, `Device`. Internally inside class methods the instance is referred to as `this`, all lowercase. The exception is methods inside MATLAB apps where the instance name `app` is partially enforced by AppDesigner and therefore we also use `app` for consistency.
* All classes from this project are called My____, for example, `MyTrace`, `MyInstrument`, `MyTekRsa`.
* Methods of classes are called by passing the object as the first argument and not by using "." notation, unless the method is static. For example, we write `readProperty(Rsa,'rbw')` and not `Rsa.readProperty('rbw')`.
* Built in MATLAB functions are never overloaded by class methods if the built in function is applicable to object (with the same configuration of arguments so that the built-in function can no longer be accessed). For example, in `MyTrace` method `plot` mimics the functionality of built-in `plot` function, which is not applicable to `MyTrace`, but we do not overload `length` function which already yields a meaningful result returning the number of elements in an array of `MyTrace`.  
* The 80 character limit is typically respected in the code files.
* Physical quantities are typically stored in their basic units, e.g. 1E9 Hz, instead of 1 GHz, then they can be scaled for display or fitting (often the MATLAB fit functions don't like when the numbers are too big or too small).
* The names of user interfaces for classes are formed by replacing "My" by "Gui", e.g. `GuiRsa`, `GuiDaq`.
