## Introduction

The Andor Camera server interfaces with Andor CCD Cameras. It talks to the Andor camera and also talks to the user via its accompanied PYQT GUI. It consists of 4 python files and a C SDK file (DLL) with the structure shown below:

<img width="606" alt="Screen Shot 2022-05-10 at 10 00 25 AM" src="https://user-images.githubusercontent.com/35937780/167646765-5bba2a3e-745e-4c7e-a77e-ed0f0773b1c2.png">

Note that the bottom Andor SDK can only be used on a Windows machine. To access the SDK in python we load the DLL library with `ctypes`.

### Running the server
To run the data-vault server, execute `python PATH-TO\servers\iXon_server\AndorServer.py`


## Installation

* Requires [pyqtgraph](http://www.pyqtgraph.org/)

* pyqtgraph works faster if there are c and c++ compilers installed on the machine. To get them on Windows, install [MinGW](http://www.mingw.org/). 

## Andor Server
As the Andor server is implemented based on the Andor SDK (in C), most of the features we introduced below is mainly implemented in the Andor SDK and we basically just called them and built the data pipeline. It would be hard to implemented them from scratch but most scientific cameras should have these features available in the SDK. If more than one features below are not supported by the SDK, we would be cautious using them. 

One might need to write a python wrapper if the original SDK does not support python, but it clearly would be better if the SDK/API support Python natively. Thanks to PyAndor (initially 3rd party, now official), we do not need to write python wrappers for Andor Camera.

### Key features
#### Live Display
Live Display is the most important features of a camera server. All cameras support this feature, but we need to integrate it into the Labrad system if we want to see ions and do spin-state detections at the same time, as otherwise Live display program and Labrad Clients for taking data will access camera simultaneously and cause deadlock problems. Once integrated into Labrad system, we can automatically pause the Live Display while taking data or even display the real time experimental data (it might be different format though) on the Live GUI. As a result, we need an API to return the camera shots with low latency. With that we can implement the live display feature and show it on a GUI (see later GUI Section). For Andor server, we implement the `AndorVideo` class at the `AndorVideo.py` file with all the Pyqt5 Widgets and features (e.g. save image, change ROI). One can check the GUI section for more details. With Labrad command line/script interface, one can also call `startLiveDisplay()` for starting live Display. 
#### Trigger to start
#### Readout Mode
In Andor Server one can set different Readout mode. Different modes have different binning/refreshing ways and results in features such as faster processing time/more accurate data. For example, if the readout mode refresh horizontally line by line then it might leave lines of shadows that looked like false signal (will find a fig later), but if it refresh randomly such problems can be solved. Overall readout mode is particularly important when finding ions (as we do not want be fouled by false signals) and spin-state detection (as we want high fidelity). The graph below shows the different modes Andor provides:

<img width="606" alt="Screen Shot 2022-05-10 at 5 53 01 PM" src="https://user-images.githubusercontent.com/35937780/167728558-f4205674-ef8d-4d9a-afe0-6cf8634056f0.png">

One can check out Andor User Guide for more details. In Andor servers they can be easily set and viewed by `Set_Read_Mode(string Mode)` and `Get_Read_Mode()` functions in the server menus. But note changing modes might not be required if the default mode is good enough. (e.g. for a fast CMOS with low noise and high refreshing speed)

#### Acquisition Mode (Kinetic Mode)
#### Set Shutter
#### Set ROI, Temp, Exposure 


## GUI
The server also provides a graphical user interface to view the streaming camera images. This is done directly instead of having a separate GUI client to speed up the display of live images. It can also set the exposure time, EM Gain, ROI of the camera and can save recording/images locally. All of the functionality can, of course, also be accessed through the server settings by calling server functions or change config file. This makes the GUI a semi-client as it is not an exact Client but carries a lot of the Client features. (Fred: This is because it is written by other people, personally I would write a client program for it.)


The graph below shows the basic layout of the GUI.
<img width="978" alt="Screen Shot 2022-05-10 at 11 53 14 PM" src="https://user-images.githubusercontent.com/35937780/167765883-7193cbc9-67e3-4a26-adea-0767e52c62af.png">


<img width="350" alt="Screen Shot 2022-05-10 at 11 55 40 PM" src="https://user-images.githubusercontent.com/35937780/167766079-47600158-34e5-43b5-b696-163f7a735669.png">


