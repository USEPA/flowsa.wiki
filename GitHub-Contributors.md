# Contributing to flowsa
flowsa contributions are managed through a standard GitHub process, by [forking](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) this repository, making changes, and creating a pull request in the main repository for an administrator review.
 
## Description of flowsa Outputs
Datasets from flowsa are saved as parquets in one of two formats, either as a [FlowByActivity](https://github.com/USEPA/flowsa#flowbyactivity-datasets) or a [FlowBySector](https://github.com/USEPA/flowsa#flowbysector-datasets). Follow the respective links for a list of available datasets.

### Creating a FlowByActivity Dataset

1. Write "instructions" for how to find the original data source being imported (i.e. a webpage). Write out the instructions in a yaml file in the [flowbyactivitymethods](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbyactivitymethods) folder. See the [README](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbyactivitymethods/README.md) for configuration information of the yaml.

1. Write any functions needed to help pull, parse, and format the data in a single [script](https://github.com/USEPA/flowsa/tree/master/flowsa) with the same SourceName as that used in the flowbyactivitymethods yaml. Any functions written in this script should be called on in the method yaml. Each function name should be unique, not only in the script for the SourceName, but unique to the entire package.

1. Generate the FlowByActivity datset by running [flowbyactivity.py](https://github.com/USEPA/flowsa/blob/master/flowsa/flowbyactivity.py). This file houses the script that calls on the information in the flowbyactivitymethods yaml (1) and the functions specific to a data source (2).
    * Prior to running flowbyactivity.py, update the imports statements at the beginning of the file to include functions from newly created file (2).
1. Update the [source catalog yaml](https://github.com/USEPA/flowsa/blob/master/flowsa/data/source_catalog.yaml) with the information specific to the dataset. 
 
#### When developing a FlowByActivity Dataset, keep in mind:
1. Maintain a consistent naming schema across all files (such as "USGS_NWIS_WU")

#### Exceptions to the traditional mode of creating a FlowByActivity
Within the package, there are cases where a csv of a data source is directly loaded into flowsa and stored in an [External Data](https://github.com/USEPA/flowsa/tree/master/flowsa/data/external_data) folder. These exceptions occur when data has already been scraped and parsed for a different project. As the data is saved in flowsa and not imported from an external source, like a website, rather than running FlowByActivity.py, a separate script is written in the [scripts](https://github.com/USEPA/flowsa/tree/master/scripts/FlowByActivity_Datasets) folder. 
* An example of creating a FlowByActivity dataset using an individual script is the [2014 Generator-Based Characterization of Commercial Sector Disposal and Diversion in California](https://github.com/USEPA/flowsa/blob/master/scripts/FlowByActivity_Datasets/write_FBA_California_Commercial_bySector.py).

### Creating a FlowByActivity Crosswalk
A crosswalk linking a FlowByActivity's unique FlowNames to NAICS is required for each FlowByActivity.

1. Generate a csv mapping each activity name in the FlowByActivity to NAICS 2012 codes and save in the [activitytosectormapping](https://github.com/USEPA/flowsa/tree/master/flowsa/data/activitytosectormapping) folder. These mapping files are only necessary for datasets that are not already NAICS based. It must be specified if the activities are NAICS-like in the [Source Catalog](https://github.com/USEPA/flowsa/blob/master/flowsa/data/source_catalog.yaml). 
    * Each mapping file is created with a .py file in the [Scripts](https://github.com/USEPA/flowsa/tree/master/scripts/FlowByActivity_Crosswalks) folder. 
    * The mapping files do not include ratios for how an activity is mapped to a NAICS code in the event there are more than one NAICS related to an activity. Instead, ratios are created through the FlowBySector methodology. 

### Creating a FlowBySector Dataset

1. Write "instructions" for how to attribute environmental data in the FlowByActivity datasets to North American Industrial Classification (NAICS) Codes. Write out the instructions in a yaml file in the [flowbysectormethods](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbysectormethods) folder. See the [README](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbysectormethods/README.md) for configuration information of the yaml.
    * Data in a FlowByActivity dataset are converted to NAICS based on the values in the 'FlowName' column. There are two options for identifying which 'FlowNames' to allocate in an activity set in the method yaml. The first method is to manually list out the FlowNames in the flowbysectormethods yaml. The second option is to create a csv with FlowNames and the activity set they belong to, saving the csv in the [flowbysectoractivitysets](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbysectoractivitysets) folder. The scripts to generate the flowbysectoractivitysets are written in the [Scripts](https://github.com/USEPA/flowsa/tree/master/scripts/FlowBySector_Activity_Sets) folder. 

1. Add any functions required to help allocate a FlowByActivity dataset to NAICS in the same py [file](https://github.com/USEPA/flowsa/tree/master/flowsa) used to generate the FlowByActivity. These functions are optional, dependent on the data source.

1. Generate the FlowBySector dataset by running [flowbyfunctions.py](https://github.com/USEPA/flowsa/blob/master/flowsa/flowbyfunctions.py), the script that calls on the information and functions specified in the flowbysectormethods yaml. 
    * User must update the import statements to include functions from the .py, if exists

### Flow-By-Sector and Flow-By-Activity Naming Convention
See explanation [here](https://github.com/USEPA/esupy/wiki/File-Naming-Structure).

## NAICS Crosswalk
Included in the package is a [NAICS Crosswalk](https://github.com/USEPA/flowsa/blob/master/flowsa/data/NAICS_Crosswalk.csv), which maps NAICS across years for 2002, 2007, 2012, and 2017. All FlowBySector dataframes are mapped to NAICS 2012 Codes. The basis of the crosswalk comes from [USEEIO's mapping](https://github.com/USEPA/useeior/blob/master/inst/extdata/Crosswalk_MasterCrosswalk.csv), which includes mapping NAICS to BEA codes. 

The NAICS crosswalk contains some 7-digit NAICS 2012 Codes, which are not official [US Census Codes](https://www.census.gov/cgi-bin/sssd/naics/naicsrch). These 7-digit codes are used temporarily to help link datasets when available data is only a component of a 6-digt NAICS (such as the [USDA Irrigation and Water Management Survey](https://github.com/USEPA/flowsa/blob/master/flowsa/data/activitytosectormapping/Crosswalk_USDA_ERS_FIWS_toNAICS.csv) and the [USDA Census of Agriculture](https://github.com/USEPA/flowsa/blob/master/flowsa/data/activitytosectormapping/Crosswalk_USDA_CoA_Cropland_toNAICS.csv)). The 7-digit codes are aggregated to official 6-digit codes. 

## Troubleshooting
If you encounter the error "pkgresoures.DistributionNotFound: The 'flowsa' distribution was not found and is required by the application":
1. In the command line, change directory to parent directory for github projects
1. Run: pip install -e flowsa
