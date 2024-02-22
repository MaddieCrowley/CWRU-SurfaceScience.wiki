# Welcome to the CWRU-SurfaceScience wiki!

This wiki includes a basic overview of National Instruments DAQmx and the Python package [nidaqmx](https://nidaqmx-python.readthedocs.io/en/latest/) in this project.
## An overview of data acquisition (DAQ) systems

The general, basic usage of a DAQ:

* Reading analog voltages
* Outputting analog voltages
* Reading digital (logic level high or logic level low) voltages
* Outputting digital voltages

DAQs are very flexible devices that can be used for a wide array of automation, measurement, and data logging applications. Think of them as essentially very expensive, complex, multichannel volt (and/or current) meters and supplies. For this project, the digital section of these devices was unused, so I am going to skip over that part. The analog section is critical to the automation of the experiment.
## DAQs in this experiment

The DAQ used in this experiment is a National Instruments USB-6351. This device is used to read the voltages from the experiment while sending voltages corresponding to the eV for each step. For this to function, a voltage must be output on one of the analog output channels, then a voltage read back on one of the analog input channels. In order to do this, the basis of nidaqmx must be used, tasks.
## Tasks

Tasks are how you tell National Instruments DAQs what you want them to do. They include important information such as:

* What device should be used if there are multiple DAQs connected (for this experiment there is only one, Dev1)
* What channel should be used (either analog in (ai) channels or analog out (ao) channels)
* What voltage range should be expected (used to select the voltage range on the DAQ itself) for both ai and ao channels

The first step in usage of tasks is to create a task. This lets the DAQ know that you are expecting it to do something with this channel and to provide the program with a name for this task when you ask it to do something. Multiple tasks can be created at once, using syntax that can be found in the python code for this project. After the creation of one or multiple tasks, the tasks can then be called upon to (depending on the channel type) read or write voltages. This is done with taskName.read() or taskName.write(voltage). Side note, after a task has been executed, it should be closed to prevent expanding memory upon subsequent creations of the same task if the task is created in a loop. However, I found this to be, potentially as a result of how the code was written, automatically handled, but it is good practice for anyone creating their own program.

In the program, the code creates two task at once since creating one task following another closes the previously created task, at least with Python and nidaqmx, I found it does. These two tasks include one for outputting a voltage and one for reading a voltage. The channels used are ao0 and ai0. The program then writes to the ao0 channel, setting it to the voltage calculated for a corresponding eV value. It then reads the voltage from ai0 as the corresponding amplitude at that eV value. It steps through every value until it reaches the stop value.

The program then calls the graphing function to display the resulting dataset and saves the data as a .csv file so that it can be further analyzed.