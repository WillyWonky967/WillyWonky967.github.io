---
layout: post
title: TelemNode - PCB For Sensor Data Acquisition and Telemetry 
description: Created a PCB that records analog sensor data recording physical measurements such as temperature, speed, or angles of components around an FSAE car into an MCU before trasmitting the digitized data via CAN from the MCU. I calculated the cutoff frequencies for anti-aliasing filters for the sensor inputs into MCU in order to prevent aliasing and preserve signal integrity. 
skills: 
  - Differential Routing 
  - CAN Communication 
  - Altium PCB Layout 
  - Analog Filter Design 

main-image: /Website_Telemnode8.png
--- 

--- 

### TelemNode Images
{% include image-gallery.html images="Website_Telemnode9.png" height="500" %}
This is the 2D view of the TelemNode PCB
<br>
--- 

{% include image-gallery.html images="Website_Telemnode8.png" height="500" %}
This is the top view of the TelemNode PCB
<br>
---

{% include image-gallery.html images="Website_Telemnode10.png" height="500" %}
This is the bottom view of the TelemNode PCB 
<br>
---

## Anti Aliasing Filter Description 
When data is received from the sensors, the data signals pass through a series of hardware RC filters as well as a digital IIR filter in the STM32 microcontroller, which act as anti aliasing filters. Because frequencies higher than the filter's Nyquist frequency will fold back into our data and corrupt it, I created these filters to prevent signal aliasing. The hardware low pass RC filters attenuate frequencies above the cutoff frequency and the Nyquist, while the IIR filter handles frequencies that aren't fully attenuated by the RC filter. 
<br>
---

## Analog Filter Design Choices 
The cutoff frequency of the hardware low pass RC anti aliasing filters were set to 2 - 5 times that of the signal's bandwidth frequency, in order to prevent signals at the signal bandwidth frequency from being attenuated. The Nyquist frequency was set based on the sampling frequency of the microcontroller ADC, where the microcontroller ADC was set high in the kHz range to allow for oversampling. By doing this, the window for signal rolloff by the anti aliasing filter was made extremely large, allowing for strong attenuation in the window, as well as providing a large window for filtering from the IIR filter. 
<br>
---

{% include image-gallery.html images="Website_Telemnode11.png" height="500" %}
This is an example of what the RC anti aliasing filters look like, using the anti aliasing filters for the shock angle sensors as the example. 
<br>
---

{% include image-gallery.html images="Website_Telemnode14.png" height="500" %}
Bode plot showcasing a hypothetical low pass anti aliasing filter that has a cutoff frequency of 10 Hz and a Nyquist frequency of 500 Hz.
- Frequencies within the passband pass through without any or little attenuation.
- Frequencies within the blue region are attenuated partially before being filtered by the digital filter.
- Frequencies within the red region are fully attenuated and crushed by the filter, which fully blocks very high frequencies from entering the ADC and corrupting data with aliased values. 
<br>
---

## Square Wave Filter Design 
In Hall Effect sensors, the device switches rapidly switches on and off as magnetic poles move past the sensor, which produces a kind of square wave. However, the Nyquist frequency found using the methods above is not suitable for these square waves, as the cutoff frequency fitlers out all frequencies above the first harmonic of a sinusoidal wave. This is detrimental to the signal integrity of square waves produced by Hall Effect sensors, because square waves are composed of multiple odd numbered harmonics, which are odd multiples of the fundamental frequency. By getting rid of the odd harmonics which shape the square wave, the shape of the square wave ends up becoming distorted. 
---

{% include image-gallery.html images="SquareWaveHarmonics.jpg" height="500" %}
This is a picture of how odd harmonics form square waves, with frequencies up to the third harmonic are needed to maintain the overall shape fo the wave. As a result of this, I chose to use the third harmonic as the cutoff frequency of the filter, to maintain the shape of the square wave. By doing this, I was able to maintain signal integrity for the square waves from the Hall Effect sensors. 
---

## CAN Communication
Because the purpose of the TelemNode PCB is to collect data from various sensors throughout the car such as strain gauges and wheel speed sensors, the TelemNode transmits and receives messages via the CAN bus, which is the protocol all sensors and microcontrollers on the car use to communicate with each other. When dealing with routing the CAN Bus, I had to add a CAN transciever to convert the differentially routed CAN signals from the CAN bus external to the PCB from the rest of the car into digital values routed into the MCU to be processed. 
<br>

Signals coming out of the hardware RC filters into the ADC get filtered by a digital IIR filter before being decimated to transmit at lower frequencies in order to not overload the CAN bus. 
<br>

---

{% include image-gallery.html images="Website_Telemnode15.png" height="500" %}
Image of the CAN transciever on the PCB in 2d view 
---

# PCB Design Strategies 
## Heirarichal Design 
In my strategy for desinging the PCB, I used heirarcichal design to my advantage, by creating a child class for the strain gauge amplifiers, which was replicated throughout the design to amplify the outputs of all the strain gauges in my project. By using child classes, I was able to save time and space with the design of the schematic 
<br>
---
{% include image-gallery.html images="Website_Telemnode4.png" height="500" %}
This is an image of the top layer heirarchy showing how all strain gauge amplifiers are child circuits of the same parent circuit 
<br>
---
{% include image-gallery.html images="Website_Telemnode6.png" height="500" %}
This is the circuit topology of the parent strain gauge amplifier circuit 
<br>

## Rooms
When it came to laying out the PCB, I used a room in order to capture the layout of the strain gauge amplifier circuit configuration, and I copied the layout throughout the PCB, in order to save time on routing by replicating the same circuit that was constantly repeated. 
<br>
---
{% include image-gallery.html images="Website_Telemnode12.png" height="500" %}
This is an image of all the duplicates of the strain gauge amplifier room laid out on the PCB in 3D view, where every clone of the room has the same identical layout. 
<br>
---
{% include image-gallery.html images="Website_telemnode13.png" height="500" %}
This is an image of all the dupplicates of the strain gauge amplifier room laid out on the PCB in 2D view. 
<br>
---

## Analog and Digital Separation 
The digital and analog traces and electronics on the board were placed on opposite sides of the board, in order to prevent crosstalk between power lines and vital digital lines as possible. 
---