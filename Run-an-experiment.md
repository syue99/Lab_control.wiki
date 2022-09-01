In this page we talk about the logic and steps when we run a real experiment using the Labrad. Please check out [playground](Labrad-Playground) for a more fundamental introduction on how to different [clients and servers](Servers-and-Clients) are used in labrad to do a simple toy experiment.

# Overview

## Clients and Servers: A recap in the experiment prospective
Different than the [toy experiment](Labrad-Playground#add-a-pulser-into-the-system-a-toy-experiment) with a minimalistic fashion of the servers, a real experiment often wants a variety of servers and clients. Of course we eventually need to use all servers and clients in various experiments, but a rough classification of the "Core" servers that basically needs in every experiment include the followings:
![experiment](https://user-images.githubusercontent.com/35937780/187826155-da527942-c7ad-4b53-a1b9-5689d157ae83.png)

* [Abstract Devices Servers](Abstract-Device-Servers): These are servers that are not associated with a specific piece of hardware, but handle tasks such as loading initial values, or running experiments, etc.(e.g. Manager, Datavault, ParameterVault, etc.)
  * Labrad Manager: Talks with all servers and schedule tasks 
  * DataVault: Cope with all experimental data that we want to display/fit on RSG
  * ParameterVault: Cope with all experimental parameters, can log/query parameters so that we can keep track of all the independent variables we fix in an experiment
  * Script Scanner: A server for doing experiment properly. This script standardize the process for doing a hardware timing experiment so that you implement the experiment-related steps in an experiment file. We will focus a lot on how to use it in this section
* Control instrument Servers: These servers connected to the hardware that controls the experiment (e.g. AOM, switches) and we use them to change the independent variables we care in an experiment
  * Pulser: control TTL/DDS, heart of our experiment
  * AWG: control more complicated analog signals of the experiment: key to do gates, address multi-frequencies that we needed
* Measure Instrument Servers: These servers connected to the hardware that measure the experiment, they are also needed in the real time experiment
  * PMT: Used to detect photons emitted by ions, no spatial degree of freedom
  * Camera: Used to detect photons emitted by ions, has spatial degree of freedom 
* Instrument Clients: These clients are used for displaying the instrument status/feedbacks of the experiments
  * DDS/TTL Combined GUI: Used to display/control the pulser's TTL/DDS features
  * PMT GUI: Used to display latest PMT data in real time
  * Camera GUI(AndorVideo): Used to control and see images taken from a camera. This is not a client by itself though
* Grapher: The clients for displaying and fitting experimental data quickly after the experiment. Experimental data update in real time.
* Monitor Instrument Servers(Optional): These servers are used for monitoring the experiments' parameters. Sometimes include some feedback controls (e.g. PID) to stabilize some paramters. (e.g. wavemeters, drift trackers, [Picoscope](Picoscope)...)

## Hardware timing: Revisit to the pulser sequences

## Script Scanner: How an experiment file is executed

# Examples: 
## Write a scan-1d experiment (with camera) based on experiment class

# Future TO-DOs: