## Introduction
Data-Vault server is responsible for storing the experiment data and provides a convenient way to add/modify datasets in the labrad environment. 
To run the data-vault server, execute PATH-TO\pydux-master\lib\control\servers\data_vault\data_vault.py
Basic operations like creating dataset, adding data points, and editing existing datasets is shown in the snippet below
```python
import labrad
cxn = labrad.connect()
cxn.data_vault.new('Half-Life', [('x', 'in')], [('y','','in')]) ## creates a new,empty dataset called 'Half-Life-0000n' with parameters x and y. 
cxn.data_vault.add([[1,3],[2,4]]) ## add data points
cxn.data_vault.open_appendable("00001 - Half-Life") ## open file in append mode
cxn.data_vault.variables() ## list of variables with their units in the form of [(xVariableName,'unit'),('yVariableName','unit')]
```
There is also the option of specifying parameters, units, among other features. 