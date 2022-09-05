In this page we talk about the logic and steps when we run a real experiment using the Labrad. Please check out [playground](Labrad-Playground) for a more fundamental introduction on how to different [clients and servers](Servers-and-Clients) are used in labrad to do a simple toy experiment.

# Backgrounds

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

### FPGA vs CPU
For any quantum experiment with ions, the operations are relatively short in the microsecond ~ millisecond levels. In order to do a quantum experiment, we desperately need a precise timing mechanism. A major problem with CPU is that the clock cycles of CPUs are dynamics, meaning the timing(inverse frequency) for a CPU can change as temperature/tasks changes. Also, due to the complicated nature of jobs a CPU takes care of, codes are executed by a scheduler program, which makes the timing of operations (e.g. changing the state of a TTL channel) to be indeterministic in the millisecond level. 

As a result, we need to use FPGA (in the pulser), a different kind of "CPU", to mark the timing precisely in the nanosecond level. This is also referred as the hardware timing, as in a FPGA the timing is controlled by the hardware after programming. FPGA also has a fixed clock speed around 100-1000 MHz, which makes it avoid all of the problems we discussed above. However, as we are still programming our experiment on a CPU based computer, we need to program a series of pulse sequences and send them to the FPGA so that the FPGA can execute them. For details of the programming you can check this [page](Pulser-server#programming-a-pulse-sequence-)

### Quantum Projection Noise: Repeat!
Another big thing to notice when doing quantum experiment is the quantum projection noise. As we all know, when measuring a qubit it will collapse to either a |0> or a |1> state. In fact, the quantum projection noise is kind of like an inverse problem of sampling from a binomial distribution: you need to sample N times in order to guess the p (prob of |0>) of the distribution. Therefore, in order to know the actual qubit state, we have to measure it for multiple times. So in reality we repeat the experiment and measure. This will result into a binomial distribution, and such distribution is vital when we are doing some certain experiment (e.g. calibrating the entangling gates). 

As a result, in an experiment we need to repeat and repeat. We do this by setting a constant number N so that the FPGA will repeatedly play the pulse sequence for N times. It will then notify the PC and return the data of N repetitions. The PC will then save the raw data and also process the data to make N data to a probability of p (prob of |0>) (after normalization) so that we know about the quantum states. 

### Scan: "Repeat" on Repeat!
When doing an experiment, we usually like to scan a list of points of a independent variable(s) and observe how the dependent variable changes. As a result, when the FPGA notify the PC that N experiments have been performed, it means that one point in the scan has been done. So then the PC will change the independent variable (usually a very similar pulses with one variable altered), and then "repeat"(or more precisely rerun with a different variable) the N experiments. The graph below shows the pipeline of what we described. 
![experiment flow](https://user-images.githubusercontent.com/35937780/188061120-4524c447-73a9-4155-8576-1da75f493078.png)
 
# Script Scanner and experiment classes: How to run an experiment
As you can see, doing a quantum experiment is not that easy. We need quite a lot of codes for doing an experiment. This includes the instructions to the FPGAs, the data processing tools (e.g. save the raw data, averaging and normalization...), sending data to datavault and plotting them on graphers. And this can become even more complicated if you meet exceptions in an experiment. (e.g. a device is disconnected, if you want to manually end the experiment). You certainly do not want some devices to get stuck after exception as this can kills your trap or lab. So as a result, you need some codes to deal with all these things. If this is the case, we will need to write really really long scripts, which is not a good idea as debugging can be impossible. Therefore, the script scanner is implemented to help solving this. With script scanner, you only to write the parts that are different for different experiments. The script scanner is going to take care the rest. 

The details of the script scanner server are in the page [script scanner](script_scanner), and in fact we haven't used many of the methods so far. So here we will talk about what methods we used in order to run an experiment. The graph below shows the structure of the experiment classes and how it interacts with the script scanner. From the bottom to top, we have sub-experiment functions (helper functions like doppler cooling sequence, calling AWG...), actual experiment classes (e.g. Scanning qubit lifetime with spin echo, Scanning frequency for a Ramsey experiment ...), scan classes (e.g. Scan_1D, Scan_1D_with_camera, Scan_2D, ...) and experiment class, experiment info class. The top two classes are fixed, it basically formats the experiment's format and how an experiment is executed (as shown by fig below below). As a result, the scan class and actual experiment both inherent from the experiment class, where we only need to implement the initialize, run, and final functions of the class to run the experiment. 

![experiment and script_scanner](https://user-images.githubusercontent.com/35937780/188332358-fbb724ae-c7c7-4173-93eb-a6ed4d596f08.png)
![experiment_flow_computer_logic](https://user-images.githubusercontent.com/35937780/188333105-e37cda31-a4b2-4c40-bb27-c5aa2b952cc3.png)


The scan classes are implemented so that we can reuse the data pipeline and structures when we scan an experiment. Basically the scan class will connect to the datavault, create a dataset of the experiment (with the name of the experiment + creation time), and run the initialization part of the actual experiment in the initialization process. It will run the actual experiment's run part with different scan values as we specified and push the data to the datavault in its own run part and will wrap up the actual experiment's finalize part and save the raw data of the experiment in its finalize part. we have variations of the scan class as we have different configurations that need different ways to build the data pipeline and execute the experiment (e.g. scan with PMT, 2D scan), but for most of the time we will stick with [scan_experiment_1D_camera.py](https://github.com/syue99/Lab_control/blob/Development/servers/script_scanner/scan_experiment_1D_camera.py) class, for which we will discuss in the section below.

With the help of the scan class, every time we want to run an experiment, we will need to implement the actual experiment class, mainly the initialize, run and finalize functions. We will open/shut down instruments in the initialize/finalize functions and implement the sequences and operations in the run functions. Note that the run functions will need to take (at least) a variable of scan value (as the scan class will pass in values) and return the experiment data (as the scan class will take it and send to the datavault). We will talk about a sample experiment in the section below too.

# Examples: 
## Write a scan-1d experiment (with camera) based on experiment class
Here is the code for the [experiment class](https://github.com/syue99/Lab_control/blob/master/servers/script_scanner/experiment.py)

```python
import traceback
import labrad
from treedict import TreeDict
from six import iteritems
from experiment_info import experiment_info


class experiment(experiment_info):

# initialization of the class
# you see we want to load cxn(command line for talking with labrad manager), pv(parameter), sc(script scanner), context(for labrad signals)

    def __init__(self, name=None, required_parameters=None, cxn=None,
                 min_progress=0.0, max_progress=100.0,):
        required_parameters = self.all_required_parameters()
        super(experiment, self).__init__(name, required_parameters)
        self.cxn = cxn
        self.pv = None
        self.sc = None
        self.context = None
        self.min_progress = min_progress
        self.max_progress = max_progress
        self.should_stop = False

# connect to cxn 
    def _connect(self):
        if self.cxn is None:
            try:
                self.cxn = labrad.connect()
            except Exception as error:
                error_message = error + '\n' + "Not able to connect to LabRAD"
                raise Exception(error_message)
        try:
            self.sc = self.cxn.servers['ScriptScanner']
        except KeyError as error:
            error_message = error + '\n' + "ScriptScanner is not running"
            raise KeyError(error_message)
        try:
            self.pv = self.cxn.servers['ParameterVault']
        except KeyError as error:
            error_message = error + '\n' + "ParameterVault is not running"
            raise KeyError(error_message)
        try:
            self.context = self.cxn.context()
        except Exception as error:
            error_message = error + '\n' + "self.cxn.context is not available"
            raise Exception(error_message)

# excuete an experiment, you start with connecting labrad, initialize, run, finalize (implemented by subclasses)
# If we meet exception, we try to catch the message and shut down the experiment properly
    def execute(self, ident):
        """Executes the experiment."""
        self.ident = ident
        try:
            self._connect()
            self._initialize(self.cxn, self.context, ident)
            self._run(self.cxn, self.context)
            self._finalize(self.cxn, self.context)
        except Exception as e:
            reason = traceback.format_exc()
            print(reason)
            if hasattr(self, 'sc'):
                self.sc.error_finish_confirmed(self.ident, reason)
        finally:
            if hasattr(self, 'cxn'):
                if self.cxn is not None:
                    self.cxn.disconnect()
                    self.cxn = None

    def _initialize(self, cxn, context, ident):
        self._load_required_parameters()
        self.initialize(cxn, context, ident)
        self.sc.launch_confirmed(ident)

    def _run(self, cxn, context):
        self.run(cxn, context)

    def _load_required_parameters(self, overwrite=False):
        d = self._load_parameters_dict(self.required_parameters)
        self.parameters.update(d, overwrite=overwrite)

    def _load_parameters_dict(self, params):
        """Loads the required parameter into a treedict."""
        d = TreeDict()
        for collection, parameter_name in params:
            try:
                value = self.pv.get_parameter(collection, parameter_name)
            except Exception as e:
                print(e)
                message = "In {}: Parameter {} not found among Parameter Vault parameters"
                raise Exception(message.format(self.name, (collection, parameter_name)))
            else:
                d['{0}.{1}'.format(collection, parameter_name)] = value
        return d

    def set_parameters(self, parameter_dict):
        """Can reload all parameter values from parameter_vault.
        Alternatively, can replace parameters with values from the provided parameter_dict.
        """
        if isinstance(parameter_dict, dict):
            udpate_dict = TreeDict()
            for (collection, parameter_name), value in iteritems(parameter_dict):
                udpate_dict['{0}.{1}'.format(collection, parameter_name)] = value
        elif isinstance(parameter_dict, TreeDict):
            udpate_dict = parameter_dict
        else:
            message = "Incorrect input type for the replacement dictionary"
            raise Exception(message)
        self.parameters.update(udpate_dict)

    def reload_some_parameters(self, params):
        d = self._load_parameters_dict(params)
        self.parameters.update(d)

    def reload_all_parameters(self):
        self._load_required_parameters(overwrite=True)

    def _finalize(self, cxn, context):
        self.finalize(cxn, context)
        self.sc.finish_confirmed(self.ident)

    # useful functions to be used in subclasses
    @classmethod
    def all_required_parameters(cls):
        return []

    def pause_or_stop(self):
        """Allows to pause and to stop the experiment."""
        self.should_stop = self.sc.pause_or_stop(self.ident)
        if self.should_stop:
            self.sc.stop_confirmed(self.ident)
        return self.should_stop

    def make_experiment(self, subexprt_cls):
        subexprt = subexprt_cls(cxn=self.cxn)
        subexprt._connect()
        subexprt._load_required_parameters()
        return subexprt

    def set_progress_limits(self, min_progress, max_progress):
        self.min_progress = min_progress
        self.max_progress = max_progress

    # functions to reimplement in the subclass
    def initialize(self, cxn, context, ident):
        """Implemented by the subclass."""

    def run(self, cxn, context, replacement_parameters={}):
        """Implemented by the subclass."""

    def finalize(self, cxn, context):
        """Implemented by the subclass."""
```
Here is the code for [scan experiment 1d with camera class](https://github.com/syue99/Lab_control/blob/Development/servers/script_scanner/scan_experiment_1D_camera.py)
```python
import numpy as np
from time import localtime, strftime
from labrad.units import WithUnit
from experiment import experiment


class scan_experiment_1D_camera(experiment):
    """Used to repeat an experiment multiple times."""

# script_cls = actual experiment, we also make the list for scan values here
    def __init__(self, script_cls, parameter, minim, maxim, steps, units):
        self.script_cls = script_cls
        self.parameter = parameter
        self.units = units
        self.scan_points = np.linspace(minim, maxim, steps)
        self.scan_points = [WithUnit(pt, units) for pt in self.scan_points]
        scan_name = self.name_format(script_cls.name)
        super(scan_experiment_1D_camera, self).__init__(scan_name)

# functions for making a name for the experiment (we load the actual experiment's parameter_name )        
    def name_format(self, scan_name):
    #Revised by Fred
        return 'Scanning {0} in {1}'.format(
            self.script_cls.parameter_name, scan_name)

# inherent from the initialize function of the experiment class, we run the initialize function of the actual experiment and also connect to datavault for data pipline
    def initialize(self, cxn, context, ident):
        self.script = self.make_experiment(self.script_cls)
        self.script.initialize(cxn, context, ident)
        self.navigate_data_vault(cxn, self.parameter, context)
        self.script.dirc = self.dirc

# We run the actual experiment with an input of a element in the scan value, we then build the data pipeline to datavault here
# For scan with camera, we have to implement the pipeline as the image data comes back as an array
 
    def run(self, cxn, context):
        for i, scan_value in enumerate(self.scan_points):
            if self.pause_or_stop():
                return
            #changed by Fred, only a sketchy fix, need to be fixed later
            self.script.set_parameters({('para1',"para2"): scan_value})
            self.script.set_progress_limits(
                100.0 * i / len(self.scan_points), 100.0 * (i + 1) / len(self.scan_points))
            result = self.script.run(cxn, context, scan_value)
            if self.script.should_stop:
                return
            if result is not None:
                #revised by Fred to add the feature of storing raw data
                #For now raw data is handled without going to the data_vault
                #When the image data is handled properly, we should also add raw data into the image class
                #the logic now is that result=[plotresult,raw] for plotresult=int/float, raw=np array
                #if the result=plotresult, then nothing changed
                if str(type(result))=="<class 'list'>":
                    result[1] = np.insert(result[1],0,scan_value[self.units])
                    self.raw_data.append(result[1]) 
                    result = result[2]
                #cxn.data_vault.add([scan_value[self.units], result], context=context)
                cxn.data_vault.add(result, context=context)
            self.update_progress(i)
            
            
            
#pass array of independent and dependent as ["name","unit"]
#Revised by Fred by adding parameter
    def navigate_data_vault(self, cxn, parameter, context):
        dv = cxn.data_vault
        local_time = localtime()
        dataset_name = self.name + strftime("%Y%b%d_%H%M_%S", local_time)
        directory = ['ScriptScanner']
        directory.extend([strftime("%Y%b%d", local_time), strftime("%H%M_%S", local_time)])
        #need this directory to save raw_data
        for text in directory:
            self.dirc=self.dirc+text+'.dir/'
        dv.cd(directory, True, context=context)
        dv.newmatrix(dataset_name, (1,200), 'f', context=context)
        dv.add_parameter('plotLive', True, context=context)
        for para in parameter.keys():
            dv.add_parameter(para, parameter[para], context=context)
        #add parameters used in the experiment
        for para in self.script.parameters:
            dv.add_parameter(para,self.script.parameters[para], context=context)
        #add scan points to the first element of the dataset_name
        # we set 300 as this is very close to the background noise
        scan_para = np.ones((1,200))*300
        #print(self.scan_points)
        scan_para[0,0] += self.scan_points[0][self.units]
        scan_para[0,1] += self.scan_points[len(self.scan_points)-1][self.units]
        scan_para[0,2] += len(self.scan_points)
        
        dv.add(scan_para,context = context)
            
    def update_progress(self, iteration):
        progress = self.min_progress + (self.max_progress - self.min_progress) * \
            float(iteration + 1.0) / len(self.scan_points)
        self.sc.script_set_progress(self.ident, progress)

    def finalize(self, cxn, context):
        self.raw_data=np.array(self.raw_data)
        #saves the raw_data into the same folder as the data vault data
        if self.raw_data !=[]:
            np.savetxt("../servers/data_vault/__data__/"+self.dirc+"raw_data.csv", self.raw_data, delimiter=",", fmt="%s")
        self.script.finalize(cxn, context)
```

# Future TO-DOs: