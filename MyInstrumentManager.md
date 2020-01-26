GUI for handling `InstrumentList`

![](https://github.com/engelsen/Instrument-control/wiki/figures/InstrumentManager.png)

Fields "interface" and "address" are supplied to the instrument object constructor as primary arguments. By convention, there arguments are omitted when the corresponding fields are empty. In general the meaning of these fields is class-dependent (their use is defined by the class implementation). For the values acceptable in the most common case, i.e. if the control class is derived from [`MyInstrument`](MyInstrument), see the page dedicated to the superclass.

"Show in Daq" checkbox defines if the instruments appear in the drop-down menu of the GUI of `MyDaq`.

In "Menu title" it is possible to specify the displayed name of the instrument, which is not restricted to be a valid MALTAB variable name different to the the actual name of the instrument. If this field is empty, the actual instrument name is displayed.

"Startup options" invokes a dialog to specify arguments that are supplied to the instrument constructor on startup as name-value pairs. The number of these arguments is arbitrary and their values are stored in local settings.

New instruments can be found using "Find instruments" tab.
**Important**: devices only appear in this tab if they are connected in NI MAX, but the device address can always be specified manually in the "Properties" tab.

Changes made to the `InstrumentList` using `InstrumentManager` need to be manually saved by pressing "Save changes" (or Crtl+s).  
