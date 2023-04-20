## Function generator

In addition to the oscilloscope function itself, the PicoScope includes a signal generator, mostly built around an AD9833 chip. This is used for calibration and testing purposes, and also has value by itself as a function generator.

This is the used breakout:

![AD9833](https://github.com/AV-Martinez/PicoScope/blob/main/Images/AD9833.png)

The AD9833 allows the generation of sine, triangle and square signals with a wide frequency spectrum, but the duty cycle of the square signal cannot be modified. To work around this, a PWM signal derived from the RP2040 itself can be output on the same connector.

![Funcion Generator source selection](https://github.com/AV-Martinez/PicoScope/blob/main/Images/Circuit%20-%20FuncGen-Selector%20scheme.png)

## Input stage

The input stage consists of a buffered compensated attenuator which allows signals of more than 3.3 volts (maximum allowed by the RP2040 ADC circuitry) to be analyzed. The maximum allowed input signal is 5 Volts.

Compensated attenuators are described at length here: [https://www.analog.com/en/analog-dialogue/studentzone/studentzone-november-2018.html](https://www.analog.com/en/analog-dialogue/studentzone/studentzone-november-2018.html). 

* The input resistors are chosen as a compromise between availability, an input impedance of around 1 MOhm, and a proper attenuation of a 5V signal (maximum allowed).
* The capacitors are chosen for proper under / over compensation balance across the frequency bandwidth. C1 value was determined experimentally.
* The Schottky diodes provide additional overvoltage protection.

Note that the voltage follower is powered at 5V (which is available in the RP2040 breakout board). When powered at 5V, the output of the LM358 is limited to 3.5V, which won't fry RP2040's ADC. 

![Input stage](https://github.com/AV-Martinez/PicoScope/blob/main/Images/Circuit%20-%20Input%20stage%20scheme.png)

## Triggering circuit

The triggering circuit monitors the signal entering the RP2040's ADC to detect a pass through the average level. The average level calculator is built around an LM385 voltage follower which separates the signal from the RC averaging circuit.

The output of the averaging circuit is continuously compared with the input signal by the LM311 comparator, eventually generating a change in the level which is fed to an RP2040 input pin ("trigger pin"). Note that the output of the LM311 is open collector, so a pullup is required.

![Triggering circuit](https://github.com/AV-Martinez/PicoScope/blob/main/Images/Circuit%20-%20Trigger%20circuit%20scheme.png)

## Construction

A Raspberry Pi Pico Zero breakout board was used for construction:

![Raspberry Pi Pico Zero](https://github.com/AV-Martinez/PicoScope/blob/main/Images/RaspberryPiPicoZero.png)

In addition to the pins devoted to capture trigger and analog signals, four additional pins are used to connect LEDs to show:

* General activity (i.e. when commands are received from the Python code), located at the top of the box.
* Signal expected (oscilloscope channels) or available (function generator), located at the jacks panel.

The input/output connectors are built around standard 3.5mm audio jacks. They are smaller, cheaper and more flexible to use than the normal BNC connectors typically found in oscilloscopes. No signal degradation is observed at the working frequencies for using audio jacks.

The prototype is built using universal perfboard with this design:

![PCB design](https://github.com/AV-Martinez/PicoScope/blob/main/Images/PCB%20design.png)

The following pictures show some construction steps:

<a href="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Board0.jpg"><img src="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Board0.jpg" width=400></a>

<a href="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Board1.jpg"><img src="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Board1.jpg" width=400></a>

<a href="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Board2.jpg"><img src="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Board2.jpg" width=400></a>

<a href="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Box0.jpg"><img src="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Box0.jpg" width=400></a>

<a href="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Box1.jpg"><img src="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Box1.jpg" width=400></a>

<a href="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Box2.jpg"><img src="https://github.com/AV-Martinez/PicoScope/blob/main/Images/Box2.jpg" width=400></a>

