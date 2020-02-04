`MyZiRingdown` is an interactive measurement routine that uses a Zurich Instruments lock-in amplifier (tested with MFLI and UHFLI) to record the energy decay of a resonator mode and infer its dissipation rate. The functionality of the routine is tailored for the characterization of mechanical resonators in which the typical energy decay times are longer than seconds, but the actual time resolution is only limited by the lock-in digitizer time step, an therefore it is also applicable for the characterization of shorter decays.

The standard mode of operation is the following. The measurement signal (say, proportional to the mechanical displacement) is supplied to an input of the lock-in amplifier. A drive signal is supplied to one of the outputs of the lock-in, which in turn is connected to an excitation device (e.g. a piezo, in the case of mechanical resonators). The frequency of the drive is swept across the mechanical resonance of interest, e.g. using the Sweeper tool in Zurich Instruments LabOne user interface. Once the mechanical resonance is excited and the input signal exceeds the threshold, the program begins the continuous acquisition of the measured signal demodulated inside the lock-in at the frequency at which the triggering event occurred.

The routine's GUI (`GuiZiRIngdown`) looks as follows:
![](https://github.com/engelsen/Instrument-control/wiki/figures/MyZiRingdown.png)
The main element is the plot of the digitizer record, which is acquired over "Record time" once the peak value in the input channel exceeds threshold and is continuously updated during the acquisition.  

Other controls additional functionality:
* Specifying "Downsampling factor" allows to **average** over a few subsequent points in the measurement record in order to reduce the amount of stored data while keeping the demodulation bandwidth high.  
* Adaptive demodulation frequency – enables the adaptive setting of the measurement demodulator center frequency while acquiring. This is useful to counteract the resonator mode frequency drift.
* Averaging tab – if the number of averages is set to n greater than one, the program tries to acquire n ringdowns and average them. If a `MyDaq` is listening to the ringdown program, all the acquired traces will be sent to it as well as the final averaged trace.
* Output trigger – supplying alternating voltages at an auxiliary output of the lock-in, which is useful for gated measurements when the continuous interaction of the system with probe is undesirable.

The numbers of the lock-in nodes used by `MyZiRIngdown`, including the oscillator and demodulator numbers, inputs and outputs etc. can be specified as input parameter-value pairs during the class instantiation. These settings can also be stored locally and configured under "Options" in the instrument entry in `MyInstrumentManager`.
