## Introduction
Data-Vault server is responsible for storing the experiment data and provides a convenient way to add/modify datasets in the labrad environment. It handles most of our experiment data, including PMT data(usually 30x2) and processed camera data (30x120 array). Note raw camera data is saved locally without going to datavault for saving workload of the system.

Our Datavault should be similar to those of other groups, but we spent some time running the array data pipeline(its real name). Also, we add some h5 compatibility on the data pipeline, BUT we eventually didn't use it and it's on a stage of NOT TESTED. 

### Running the server
To run the data-vault server, execute `python PATH-TO\servers\data_vault\data_vault_tables.py`

### Basic operations
Basic operations like creating dataset, adding data points, and editing existing datasets is shown in the snippet below
```python
import labrad
#initiate a client program
cxn = labrad.connect()
cxn.data_vault.new('Half-Life', [('x', 'in')], [('y','','in')]) ## creates a new,empty dataset called 'Half-Life-0000n' with parameters x and y. 
cxn.data_vault.add([[1,3],[2,4]]) ## add data points
cxn.data_vault.open_appendable("00001 - Half-Life") ## open file in append mode
cxn.data_vault.variables() ## list of variables with their units in the form of [(xVariableName,'unit'),('yVariableName','unit')]
```
There is also the option of specifying parameters, units, among other features. The data created can be viewed in the Real Simple Graphers. See playground [page](Labrad-Playground) for more details.

## DataVault Class
We will briefly talk about the DataVault class structures in order for users to understand how data pipeline flows through Datavault server. For general info regarding the Labrad Server, check [pulser server wiki](Pulser-Server) and [how to write a server](Writing-LabRAD-Servers).

