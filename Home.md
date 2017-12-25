# Welcome to the RackMonitor wiki!

## Raspberry Pi server rack monitor.

### The story begins with a hot server rack underneath the stairs....
I found myself with a need to monitor the temperature of several servers in my home lab rack. I have heat issues in my rack. I have added a pwm fan controller with a temperature sensor hoping this would be sufficient. It does not appear to be. I need to keep the door open most of the time otherwise it will over heat and start breaking things. 

I have a simple LCD thermometer with max and min readings in the rack. This does not show me how the temperature varies over time. Just the highest and lowest from the last time I reset it (whenever that was!). I was looking for a low cost straightforward solution and had some previous experience with a raspberry pi. 

Looking around I discovered that several people who had created guides to demonstrate With the use of some DS18B20 1 wire digital temperature sensors, the influxdata stack, grafana and a simple python script I was able to acheive just that. This is the tail of my adventure. Hopefully there will be enough detail for a beginner to follow (I'll make no claims of expertise myself).

This blog post is where much of my information came from and should be referenced:

https://www.modmypi.com/blog/ds18b20-one-wire-digital-temperature-sensor-and-the-raspberry-pi

I happened upon a 5 pack of pre-wired waterproof DS18B20 thermometer probes. Most of the search results in your favourite search engine or ebay are suitable for this project.

***

## What do I need?
To complete this project you will need the following:
* **Raspberry Pi + sd card** - I used a model 3B with the Noobs 16gb microsd card.
* **DS18B20 Temperature probe(s)** - One or more depending on your project and budget, I used pre-wired waterproof units but the transistor style package will also work.
* **1 x 4.7k&Omega; resistor** - unless you have one you are likely to need to buy many...
* **3 x Female-Female dupont Jumper wires of different colours** - I recommend red, black and yellow
* **Screw terminal/connector block**

If you wish to make a connector board to allow you to easily replace/re-wire the probes, you will also need:
* **SIL header pin strips**
* **dupont connectors and crimps**
* **0.25mm crimping tool**
* **Vero board** - Local electronics shop or ebay
* **Soldering Iron and solder**


## What needs to be done?
Hardware:
* **Build connector board**
Software:
* **[[Set-up the Raspberry Pi]]**
* **Clone this git repository**
* **[[Install the metrics stack]]**
* **[[Configure the sensors]]**
* **Configure data collection**
* **Configure grafana dashboards - https://grafana.com/dashboards/1443**