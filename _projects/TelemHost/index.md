--- 
layout: post 
title: TelemHost - Ethernet PCB for Data Acquisition 
description: Improved the routing for the ethernet electronics traces by ensuring all ethernet traces were impedance matched using Altium's differential routing tools. Ensured impedance matched high speed ethernet traces were properly referenced to ground, and CAN bus routing was routed properly. 
skills: 
    - High Frequency Routing
    - Impedance matching 
    - PCB Routing 
    - Altium Designer 
main-image:  /Website_Telemhost7.png 

--- 

--- 
### PCB Topology of TelemHost (Top view)
{% include image-gallery.html images="Website_Telemhost7.png" 
height="400" %}
This is an imgage of the topology of the TelemHost PCB as seen from the top view 
<br>
---

### PCB Topology of TelemHost (Rear View)
{% include image-gallery.html images="Website_Telemhost8.png" 
height="400" %}
This is an image of the topology of the TelemHost PCB as seen from the bottom view 
<br>
--- 

# What Exactly Does the TelemHost Do? 
The TelemHost is a PCB that processes live telemetry data from external sensors throughout the car via the CAN bus, and it transfers live data via an ethernet router off the PCB while storing backup data on an SD card mounted on the PCB. In addition, the PCB collects real time position and acceleration data via a specialized sensor called Xsens, which communicates with the microcontroller via UARt. 
<br>

When receiving signals, the TelemHost receives digital signals from the router which gets preprocessed by the STM32 MCU before the preprocessed digital signals get sent to the PHY. The PHY then sends analog data to a transformer for galvanic isolation, impedance matching and voltage balancing before they are sent to the router and an SD card on the receiving end. 
<br>

When transmitting signals, the STM32 MCU on the TelemHost preprocesses digital output signals before the preprocessed digital signals get sent to the PHY, before passing through the same transformer and to the RJ45 to be transmitted over the router.
<br>

The ethernet PHY recieves its clock signals from the MCU to have a transfer speed of 100Mbps, which is enough to handle large prolonged data transfer and it follows a standard operating ethernet speed. 
<br>
--- 

## Ethernet Circuitry Overview
{% include image-gallery.html images="Website_Telemhost4.png" 
height="400" %}
<br>
---

## High Frequency Routing 
There are 4 receive data lines (RXD0, RXD1, RXD2, RXD3) and 4 transmit data lines (TXD0, TXD1, TXD2, TXD3) as well as clock and control strobe lines Clock and control strobes (RX_CLK, RX_DV, TX_CLK, TX_EN) on the digital side that move from the MCU to the PHY. 
<br>

On the analog side from the PHY to the router, there are two differentially paired signals, whcih are RX +/- and TX +/-. These signals have to be differntially paired, in order to reject common mode noise before transmission and to ensure extreme impedance matching by coupling the traces close together. 
<br>

During the process of hihg frequency routing, I had to pay close attention to length matching my digital signals with the lengths of the clock signal traces, as well as maintaining a 100 ohm total trace impedance within the traces to prevent EMI and signal reflection. To do this, I used the differential pair length tuning tool in Altium Designer to ensure the lengths of my signals were the same by using accordion and trombone routing. In addition, I made sure to apply a solid ground plane below all of my high frequency routing to provide a set current return path for all my signals.
<br>
---

{% include image-gallery.html images="Website_Telemhost3.png" 
height="400" %}
This is an example of some of the high frequency routing for the Ethernet Rx and Tx signals on the bottom layer of the PCB. Note the tromboning and length matching techniques used on the PCB. 
<br>
--- 


## CAN Bus Routing 
When routing the CAN bus, I had to add two CAN transcievers for converting differentially routed signals from the external CAN bus to digital data values that get routed to the MCU. There are two different transceivers due to accomodate for two different CAN lines, with one being TCAN or the bus lines we use for overall data coillection, and ECAN, which is another data bus line to take in and record data from an device that checks for the power draw of the car's high voltage battery. 
<br>
---

{% include image-gallery.html images="Website_Telemhost5.png" 
height="400" %}
This is an image of the CAN transcievers on the schematic sheet 
<br>
--- 

{% include image-gallery.html images="Website_Telemhost6.png" 
height="400" %}
Image of the routing for the TCAN transceiver, showing differential signals being converted into digital signals for the MCU 
<br>
---