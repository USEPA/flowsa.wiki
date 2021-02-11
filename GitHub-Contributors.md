# Contributors
Add code to the package by [forking](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) this repository. 

## Description of flowsa Outputs
Datasets from flowsa are saved as parquets in one of two formats, either as a [FlowByActivity](https://github.com/USEPA/flowsa#flowbyactivity-datasets) or a [FlowBySector](https://github.com/USEPA/flowsa#flowbysector-datasets). Follow the respective links for a list of available datasets.

### Creating a FlowByActivity Dataset

1. Write "instructions" for how to find the original data source being imported (i.e. a webpage). Write out the instructions in a .yaml file in the [flowbyactivitymethods](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbyactivitymethods) folder. See the [README](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbyactivitymethods/README.md) for configuration information of the .yaml.

1. Write any functions needed to help pull, parse, and format the data in a single [script](https://github.com/USEPA/flowsa/tree/master/flowsa) with the same SourceName as that used in the flowbyactivitymethods yaml. Any functions written in this script should be called on in the method yaml. Each function name should be unique, not only in the script for the SourceName, but unique to the entire package.

1. Generate the FlowByActivity datset by running [flowbyactivity.py](https://github.com/USEPA/flowsa/blob/master/flowsa/flowbyactivity.py). This file houses the script that calls on the information in the flowbyactivitymethods yaml (1) and the functions specific to a data source (2).
    * Prior to running flowbyactivity.py, update the imports statements at the beginning of the file to include functions from newly created file (2).
1. Update the [source catalog yaml](https://github.com/USEPA/flowsa/blob/master/flowsa/data/source_catalog.yaml) with the information specific to the dataset. 
 
#### When developing a FlowByActivity Dataset, keep in mind:
1. Maintain a consistent naming schema across all files (such as "USGS_NWIS_WU")

#### Exceptions to the traditional mode of creating a FlowByActivity
Within the package, there are cases where a csv of a data source is directly loaded into flowsa and stored in an [External Data](https://github.com/USEPA/flowsa/tree/master/flowsa/data/external_data) folder. These exceptions occur when data has already been scraped and parsed for a different project. As the data is saved in flowsa and not imported from an external source, like a website, rather than running FlowByActivity.py, a separate script is written in the [scripts](https://github.com/USEPA/flowsa/tree/master/scripts/FlowByActivity_Datasets) folder. 
* An example of creating a FlowByActivity dataset using an individual script is the [2014 Generator-Based Characterization of Commercial Sector Disposal and Diversion in California](https://github.com/USEPA/flowsa/blob/master/scripts/FlowByActivity_Datasets/write_FBA_California_Commercial_bySector.py).

### Creating a FlowBySector Dataset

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

## Internal Data Files

### Method Files
1. [Flow By Activity Methods](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbyactivitymethods) Specific instructions on where to get the data (i.e. webpage)
1. [Flow By Sector Methods](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbysectormethods)

### Mapping Files
1. [Activity to Sector Mapping](https://github.com/USEPA/flowsa/tree/master/flowsa/data/activitytosectormapping) are csvs created by a user to map each activity name in a FlowByActivity to NAICS 2012 codes. These mapping files are only necessary for datasets that are not already NAICS based. It must be specified if the activities are NAICS-like in the [Source Catalog](https://github.com/USEPA/flowsa/blob/master/flowsa/data/source_catalog.yaml). Each mapping file is created with a .py file in the [Scripts](https://github.com/USEPA/flowsa/tree/master/scripts) folder. 

### Activity Sets
1. [Flow By Sector Activity Sets](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbysectoractivitysets)

### External Data
1. [External Data](https://github.com/USEPA/flowsa/tree/master/flowsa/data/external_data)

## NAICS Crosswalk
Included in the package is a [NAICS Crosswalk](https://github.com/USEPA/flowsa/blob/master/flowsa/data/NAICS_Crosswalk.csv), which maps NAICS across years for 2002, 2007, 2012, and 2017. All FlowBySector dataframes are mapped to NAICS 2012 Codes. The basis of the crosswalk comes from [USEEIO's mapping](https://github.com/USEPA/useeior/blob/master/inst/extdata/Crosswalk_MasterCrosswalk.csv), which includes mapping NAICS to BEA codes. 

The NAICS crosswalk contains some 7-digit NAICS 2012 Codes, which are not official [US Census Codes](https://www.census.gov/cgi-bin/sssd/naics/naicsrch). These 7-digit codes are used temporarily to help link datasets when available data is only a component of a 6-digt NAICS (such as the [USDA Irrigation and Water Management Survey](https://github.com/USEPA/flowsa/blob/master/flowsa/data/activitytosectormapping/Crosswalk_USDA_ERS_FIWS_toNAICS.csv) and the [USDA Census of Agriculture](https://github.com/USEPA/flowsa/blob/master/flowsa/data/activitytosectormapping/Crosswalk_USDA_CoA_Cropland_toNAICS.csv)). The 7-digit codes are aggregated to official 6-digit codes. 
