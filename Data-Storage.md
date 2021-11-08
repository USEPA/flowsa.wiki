# Local Storage
As a developer, all Flow-By-Activity and Flow-By-Sector [files](https://github.com/USEPA/flowsa/wiki/GitHub-Contributors) are stored locally, outside the package. To check where the files are stored, run the following code in the python console: \
`import appdirs` \
`appdirs.user_data_dir()`

## Troubleshooting
Ensure you have 6 folders within your local directory:
1. flowsa/API_Keys
1. flowsa/Bibliography
1. flowsa/FlowByActivity
1. flowsa/FlowBySector
1. flowsa/FlowBySectorMethodAnalysis
1. flowsa/Log

# Remote Storage
Final Flow-By-Activity and Flow-By-Sector output files for each version of flowsa are stored on [Data Commons](https://edap-ord-data-commons.s3.amazonaws.com/index.html?prefix=flowsa/), an Amazon AWS s3 server. Data files are stored in parquet format, as this file type is smaller and faster to read than traditional file types, such as a csv. Please refer to this [example](https://github.com/USEPA/flowsa/wiki/Example-Code#reading-parquet-files) on how to read a parquet and convert to a csv.

Storing files on a remote server enables use of these files by other tools, such as [useeior](https://github.com/USEPA/useeior), without requiring a user to have python installed.