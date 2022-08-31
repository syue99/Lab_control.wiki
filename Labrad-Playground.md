# Labrad Playground
Although having learnt about the sever/client structure, you might still be confused how labrad is used in reality. In this page, we talk about how you combine with different servers/clients to do simple tasks and get familiar with the system. Usually to run any job, we need a server to provide services and a client to display/save/request tasks. This makes a simplest three layers structure that occurs in Labrad. The fig below illustrate a rough idea how different server/client makes the three layers of labrad where you use your pc to control different instruments. 

<img width="913" alt="Screen Shot 2022-05-01 at 9 32 46 PM" src="https://user-images.githubusercontent.com/35937780/166175432-86372202-fba9-44dc-89b8-a3425e592754.png">


## Start with Datavault and Real Simple grapher.
Although you can start the labrad even without any servers, you still need to run some basic servers and clients to get it do something. We always start with some simple data storing and display features first (basically manually record data from an imaginary experiment and get the "fake" data display and saved). 
<img width="1235" alt="Screen Shot 2022-05-01 at 9 38 38 PM" src="https://user-images.githubusercontent.com/35937780/166174634-2423e578-733e-4d5c-993c-3584f496e240.png">

Fig above shows the structures and the servers/clients used when we want to do the task described above. Note that when dealing with actual tasks servers/clients are more in a structure like graph here instead of the graph above(as it is too general). In order to do that, we need to start real simple grapher(RSG) and datavault and create a new dataset. We can then add data to datavault and also select the data in RSG. All these operations can be found in the [datavault](data-vault) and [RSG](rsg) wiki respectively. You can also try to fit the data using RSG. The fig below shows the a Gaussian fitting of some "fake" data we added into the datavault(on a linux PC so UI might look a bit different).

<img width="630" alt="Screen Shot 2022-05-01 at 9 44 49 PM" src="https://user-images.githubusercontent.com/35937780/166174983-0480f2fa-04d8-4768-923e-16789573484a.png">

## Add a Pulser into the system
With a pulser added into the system, things become more interesting. 