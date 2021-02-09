# Contributors
Add code to the package by [forking](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) this repository. 

## Description of flowsa Outputs
Datasets from flowsa are saved as parquets in one of two formats, either as a [FlowByActivity](https://github.com/USEPA/flowsa#flowbyactivity-datasets) or a [FlowBySector](https://github.com/USEPA/flowsa#flowbysector-datasets). Follow the respective links for a list of available datasets.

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

## Creating a FlowBySector Dataset

Creating a FlowBySector dataset requires 3-5 files, where “datasource” is the name of your dataset.
1. [flowsa/data/flowbysectormethods/datasource.yaml](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbysectormethods) \
A yaml file with instructions on how to attribute environmental data to North American Industrial Classification (NAICS) Codes

1. [flowsa/data/activitytosectormapping/datasource.csv](https://github.com/USEPA/flowsa/tree/master/flowsa/data/activitytosectormapping) \
CSV crosswalks for activities to NAICS for all FlowByActivity datasets called on in the FlowBySector yaml

1. (Optional): [flowsa/data/flowbysectoractivitysets/datasource.csv](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbysectoractivitysets) \
A csv that contains the activity names that belong in each yaml activity set

1. (Optional): [flowsa/datasource.py](https://github.com/USEPA/flowsa/tree/master/flowsa) \
Functions written specifically for the datasource to help allocate data to NAICS

1. [flowsa/flowbyfunctions.py](https://github.com/USEPA/flowsa/blob/master/flowsa/flowbyfunctions.py)
Houses the script that calls on the information in files (1-4) to create the FlowBySector dataframe \
User will need to update the imports to include functions from file (4), if exists

