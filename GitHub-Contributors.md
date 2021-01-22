# Contributors
Add code to the package by forking this repository. 

## Creating a FlowByActivity Dataset
Creating a FlowByActivity dataset requires three files, where “datasource” is the name of your dataset.

1. [flowsa/data/flowbyactivitymethods/datasource.yaml](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbyactivitymethods) \
Specific instructions on where to get the data (i.e. webpage)

1. [flowsa/datasource.py](https://github.com/USEPA/flowsa/tree/master/flowsa) \
Functions written specifically for the datasource to help pull, parse, and format the data

1. [flowsa/flowbyactivity.py](https://github.com/USEPA/flowsa/blob/master/flowsa/flowbyactivity.py) \
Houses the script that calls on the information in files (1) and (2) to create the FlowByActivity dataframe \
User will need to update the imports to include functions from newly created file (2)
<br />
After creating a new FlowByActivity dataframe, users should update

1. [flowsa/data/source_catalog.yaml](https://github.com/USEPA/flowsa/blob/master/flowsa/data/source_catalog.yaml) 
