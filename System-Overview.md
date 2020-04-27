# System Overview
Our standalone respiratory monitor is based on commercial units such as the [Philips NM3 Respiratory Profile Monitor](https://www.usa.philips.com/healthcare/product/HCNOCTN100/nm3-respiratory-profile-monitor). The main components of our system are outlined here:
## Monitor Hardware
The backbone of our system is a Raspberry Pi 4 with a touchscreen monitor. These units are cheap (<$60 typically), have more than enough computing power for our needs, and are readily available in the 1,000s. While they offer only commercial-grade reliability and security they are quite reliable and easily replaceable. 

## Pressure Monitoring
Our system uses two [LPS33HW](https://www.st.com/resource/en/datasheet/lps33hw.pdf) absolute pressure sensors from STMicroelectronics. These are commercial surface mount water-resistant digital sensors developed primarily for weather stations. Our system uses two of these sensors which we interface to using [Adafruit 4414](https://www.adafruit.com/product/4414) interface boards. Adafruit provides opensource circuit diagrams, documentation, and python libraries for easy interfacing between these sensors and the microproccessor.

## Flow Measurement
Our design packages two of the LPS33HW absolute pressure sensors in a custom enclosure to measure the differential pressure across an off-the-shelf flow transducer. This flow transducer acts as a [Venturi](https://en.wikipedia.org/wiki/Venturi_effect) tube which slightly restricts the flow through it, creating a repeatable differential pressure as a function of the airway flow. Our design uses commercial [pneumotach](https://www.validyne.com/blog/basics-pneumotach-flow-measurement/) mouthpieces for spirometers, used in clinical settings to measure lung capacity. 

We use commercial spirometer mouthpieces rather than designing a custom flow transducer because they are readily available in bulk, cheap, repeatable, delivered in individual sterile packages, and are already FDA approved for medical use. Our design uses [SDI SmartSense](https://www.sdidiagnostics.com/products/82-supplies/flow-sensors/smartsense) mouthpieces built for the Midmark IQSpiro digital spirometer.

## Alarms
We use the Pi to drive audible and visual alarms at the bedside, and are developing output communication signals which can be relayed to external monitoring systems such as the [Open Ventilator Remote Monitoring](https://github.com/Open-Ventilator-Remote-Monitoring/docs/wiki) system which would allow the system to be monitored remotely and reduce practitioner exposure to infected patients where possible.

## Hardware and System Diagram
[System Overview Diagram](https://github.com/open-respiratory-monitor/project-documents/blob/master/system_overview/Vent%20Monitor%20Overview%20Rev5.pdf)
[[https://github.com/open-respiratory-monitor/project-documents/blob/master/system_overview/Vent%20Monitor%20Overview%20Rev5.png]]