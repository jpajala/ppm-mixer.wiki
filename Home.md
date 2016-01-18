#PPM Mixer

This Arduino software is intended to mix two ppm streams into one.

* **Input 1** is an old Graupner MC-12 35MHZ radio, 35MHz radio part disabled and FrSky 2.4GHz module installed. Graupner Radio output is an inverted PPM signal, channels 1..7
* **Input 2** is FatShark goggles. Fatshark goggles gives head tracking signal in channels 5..7, other channes have middle value

* **Output** is connected to FrSky DHT TX Module's ppm input.

##Mixer rules

* If Input 1 is missing no output is generated
* If Input 2 is missing, Input 1 is used as output (channel 8 value in the middle)
* If both Inputs are present, then output is as Input 1 except Input 2 overrides it in channels 6..8

##Arduino Hardware

HW to run this software is Arduino Pro Mini 16MHz 5V.
* Input 1 connected to D8
* Input 2 connected to D3
* Output connected to D9


##SOFTWARE DESCRIPTION

All functionality is based on Timer1 and change interrupt.

Change interrupt of pin D3 is used to interrupt when FatShark goggles PPM 
signal changes value. When the interrupt happens, the interrupt routine
checks if the signal was going up or down, and records the Timer1 value of 
the event. The main loop does the calculation of signal times etc.
**NOTE**: Only one interrupt is used to make sure there are no multiple interrupt 
requests simultaneously, which would ruin the timing.

Input Capture module is used to precisely record PPM stream outputted by the
Graupner radio in pin D8. The module stores the Timer 1 value when the
change occurred, and main loop monitors the Input Capture Interrupt flag,
and stores the time value into variables after it has been noticed. Also, 
signal times are computed.

Output compare module is used to generate output PPM stream.  
Main loop monitors the Output Capture Interrupt flag, and gives instructions
to generate next section of the pulse, i.e. Timer 1 value at the time of
next event, and whether to set or clear the output pin.

##FAIL SAFE

Monitoring of the input signals has been implemented, to make sure old 
signal values are not used too long time. 

For example, a detached wire coming from Graupner radio will disable the PPM
output totally, to ensure the receiver of the model will go into failsafe
mode.
However, removing the Fatshark input will just disable overriding the
Graupner radio signals of channels 6 and 7.


![Arduino Pro Mini](https://github.com/jpajala/ppm-mixer/blob/master/Doc/ArduinoProMini.png)


![Hacked Transmitter](https://github.com/jpajala/ppm-mixer/blob/master/Doc/HackedTransmitter.png)