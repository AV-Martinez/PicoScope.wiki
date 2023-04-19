## PC side

The Python code is a tkinter application structured around three objects: Oscilloscope, Function Generator and Settings. It depends on the pySerial module which can be installed with <code>pip3 install pySerial</code> if needed

Download the Python code to any folder and type:

<code>python PicoScope.py</code>

On the first execution, a PicoScope.ini file will be created. Note that, when using the oscilloscope for the first time, a warning message will warn about the lack of calibration. Calibration consists of feeding a variable frequency signal of known amplitude into each channel and understanding how the amplitude varies across the frequency range. 


## RP2040 side