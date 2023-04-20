## PC side

The Python code is a tkinter application structured around three objects: Oscilloscope, Function Generator and Settings. It depends on the pySerial module which can be installed with <code>pip3 install pySerial</code> if needed

Download the Python code to any folder and type <code>python PicoScope.py</code>

On the first execution, a PicoScope.ini file will be created. Note that, when using the oscilloscope for the first time, a message will warn about the lack of calibration. Calibration consists of feeding a variable frequency signal of known amplitude into each channel and understanding how the amplitude varies across the frequency range. 

![Main window](https://github.com/AV-Martinez/PicoScope/blob/main/Images/PicoScope%20-%20Main.png)

![Settings window](https://github.com/AV-Martinez/PicoScope/blob/main/Images/PicoScope%20-%20Settings.png)

![Function Generator](https://github.com/AV-Martinez/PicoScope/blob/main/Images/PicoScope%20-%20FuncGen.png)

![Oscilloscope](https://github.com/AV-Martinez/PicoScope/blob/main/Images/PicoScope%20-%20Osc.png)

Operation notes:
* The measured frequency will vary from green to red depending on the quality of the measurement.
* The ETS mode is only available for horizontal divisions less or equal to 50 us.
* In ETS mode, only one channel can be displayed at a time.

## RP2040 side

Download the files in the Arduino code folder to a <code>PicoScope</code> folder in your sketchbook path. 

The NeoPixel in the Raspberry Pico Zero breakout board is controlled using the Adafruit NeoPixel library. This library has been deployed as part of the overall code to avoid the dependency in the Arduino environment.

<b>Important note:</b> The CPU frequency must be adjusted to 250 MHz before compilation and upload. This is critical for the ETS mode to work properly, since it is based on precise timing that can only be accomplished by executing a specific number of <code>nop</code> instructions.

