# Welcome to the RackMonitor wiki!

## Raspberry Pi server rack monitor.

### The story begins with a hot server rack underneath the stairs....
I found myself with a need to monitor the temperature of several servers in my home lab rack. I was looking for a low cost solution and had some experience with a raspberry pi. With the use of some DS18B20 1 wire digital temperature sensors, the influxdata stack, grafana and a simple python script I was able to acheive just that. This is the tail of my adventure. Hopefully there will be enough detail for a beginner to follow (I'll make no claims of expertise myself).

This blog post is where much of my information came from and should be referenced:

https://www.modmypi.com/blog/ds18b20-one-wire-digital-temperature-sensor-and-the-raspberry-pi

I happened upon a 5 pack of pre-wired waterproof DS18B20 thermometer probes. Most of the search results in your favourite search engine or ebay are suitable for this project.

## What do I need?
To complete this project you will need the following:
* Raspberry Pi + sd card - I used a model 3B with the Noobs 16gb microsd card.
* DS18B20 Temperature probe(s) - One or more depending on your project and budget, I used pre-wired but the transistor style package will also work.
* 1 x 4.7k&Omega; resistor - unless you have one you are likely to need to buy many...
* Female-Female dupont Jumper wires - You can find these on ebay
* Vero board - Local electronics shop or ebau
* SIL header pin strips - Also on ebay

## What needs to be done?
* Set-up the Raspberry Pi
* Clone this git repository
* Install the metrics stack
* Configure 