## Introduction
An arbitrary wave generator (AWG) is a key part of our experiment, especially for quantum gate operations. Here at NYU we use [Keysight M3201A](https://www.keysight.com/us/en/product/M3201A/pxie-arbitrary-waveform-generator-500-msa-s-16-bit-200-mhz.html) and [Keysight M3201A](https://www.keysight.com/us/en/product/M3202A/pxie-arbitrary-waveform-generator-1-gsa-s-14-bit-400-mhz.html) for our AWG card and this server (keysight_awg) is thus implemented for these two AWG cards. The AWG is used in a similar way as a [DDS](Pulser-server), as we use it to control the analog signals of our experiment (mainly to AOMs and then modulate our laser light). But the difference between a DDS and an AWG is that it can take in an array of time-series data and output exactly what the array specifies with a time resolution of 1 or 2 ns. On the other hand, a DDS usually takes in inputs of frequency domain parameters such as a frequency, an amplitude, and a phase and outputs a sinewave with these parameters. So an AWG can have more degrees of freedom and is especially helpful when we need complicated pulses that modulate multiple frequencies together (e.g. a Molmer-Sorensen gate). 

#### **Running the server**
There are multiple ways of running LabRAD server. The easiest is to run this python script itself. At the end of this script, you will see

```python
if __name__ == "__main__":
    from labrad import util
    util.runServer( Keysightawg() )
```

So if you run this script in the command_line like `python PATH-TO\servers\control_instruments\awg\keysightawg.py` it will run this chunk of code.

## keysight_awg Server
Similar to most other labrad servers, the awg server also calls the python API given by the manufacturer of the instrument (Keysight SD1) to realize different functions we need. Given the complicated configurations of an awg card, we will give a brief introduction to the AWG hardware, and the corresponding API respectively. We then talk about the functions of the awg server in detail. 

### Keysight AWG
If you want to learn more about how the awg work in detail (e.g. modulation, trigger, prescale e.t.c), feel free to check out the Keysight user manual section 1.2 [9018-04448.pdf](https://github.com/syue99/Lab_control/files/9419494/9018-04448.pdf).
#### Hardware Structure and Output modes
As shown by the figure below, a keysight AWG card has four channels of output (x=4). Every output channel consists of a function generator (sine wave, square wave, triangular wave) and a dual AWG generator, and these two generators can either be used separately or together via a fancy digital mixer. 
![AWG](https://user-images.githubusercontent.com/35937780/186524925-1fc3e55b-446b-4ac8-84fa-8e7ea259c2d3.PNG)

As a result, the awg card supports the following output modes:
1. Function generator (FG) output
2. AWG direct output
3. Amplitude modulation output (use FG for the carrier signal and use AWG for the amplitude)
4. Phase modulation output (Similar to 3, not used by us)
5. IQ modulation output (use FG for the carrier and two AWGs for the modulation)

We use the modes 1,2,3,5 on our servers. 

#### Triggers and Queue
The keysight AWG has an external sma port for the external trigger. It also has digital pins that can be used as external triggers but we haven't played with them yet. So currently we can only trigger one channel without reconfiguration. (The software part for the pins is ready by keysight, we have to test the hardware and make the connection if we want to use this feature later). 

The trigger is quite important for us to use the AWG in the experiment. Although in certain experiments (e.g. Rabi scan, Continous Sideband Cooling) we can use a TTL, a switch to control the timing of the AWG, in these scenarios the AWG will just keep playing some waves repeatedly. This cannot work if the waves have time asymmetries, which is the case for all quantum gate experiments (e.g. if we start at the first gate or start with the nth gate leads to different results). As a result, we leave the trigger to the channel that controls the gates, and we will talk in detail in the later sections when talking about the servers. 

The trigger is also important as it can be used to control the queue of an AWG. Similar to the pulser, we also first program the waveforms and push the waveforms to chips on the AWG before the experiment so that the FPGA can do the timing during an experiment. As the AWG has a quite large RAM for this (1GB if I remembered correctly), you can push multiple waveforms on the AWG and use triggers to play them one by one. This is particularly useful when we want to play multiple different complicated waveforms in an experiment (e.g. in-circuit measurement but without conditioning logic). Although we did not implement it in our server, it is ready in the API and has been tested. 

![AWG_queue](https://user-images.githubusercontent.com/35937780/186529160-1a6f9479-16c3-4ed5-b221-ee27dac7b9a5.PNG)

The graph above is an example of a combination of queue and triggers(beside the external trigger we used). Note that for a more complicated queue (e.g. with conditioning logic that Quantum Error Correction needed), we should be able to implement using the HVI packages keysight provided. We didn't play with it as this is an additional software we didn't purchase. Check out 
[9018-04449.pdf](https://github.com/syue99/Lab_control/files/9419621/9018-04449.pdf) for more. 

#### Prescaling, Sampling Rates and Precisions

Th




