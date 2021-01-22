Creating a FlowByActivity dataset requires three files, where “datasource” is the name of your dataset.

1. flowsa/data/flowbyactivitymethods/datasource.yaml \
Specific instructions on where to get the data (i.e. webpage)

1. flowsa/datasource.py \
Functions written specifically for the datasource to help pull, parse, and format the data

1. flowsa/flowbyactivity.py \
Houses the script that calls on the information in files (1) and (2) to create the FlowByActivity dataframe
<br />
After creating a new FlowByActivity dataframe, users should update

1. flowsa/data/source_catalog.yaml 
