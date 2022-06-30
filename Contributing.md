# Contributing to FLOWSA
FLOWSA contributions are managed through a standard GitHub process, by [forking](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) this repository, making changes, and creating a pull request in the main repository for an administrator review.

Please use separate commits for different functional changes to allow for git cherry-pick.

# Creating a Flow-By-Activity Dataset

1. Write "instructions" for how to find the original data source being imported (i.e. a webpage). Write the instructions in a yaml file in the [flowbyactivitymethods](https://github.com/USEPA/flowsa/tree/master/flowsa/methods/flowbyactivitymethods) folder. See the [README](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbyactivitymethods/README.md) for configuration information of the yaml.

1. Write any functions needed to help pull, parse, and format the data in a single [script](https://github.com/USEPA/flowsa/tree/master/flowsa/data_source_scripts) with the same SourceName as that used in the flowbyactivitymethods yaml. Any functions written in this script should be called on in the method yaml.

1. Generate the Flow-By-Activity dataset by running [flowbyactivity.py](https://github.com/USEPA/flowsa/blob/master/flowsa/flowbyactivity.py). This file houses the script that calls on the information in the flowbyactivitymethods yaml (1) and the functions specific to a data source (2).
1. Update the [source catalog yaml](https://github.com/USEPA/flowsa/blob/master/flowsa/data/source_catalog.yaml) with the information specific to the dataset. 
 
## FlowByActivity Naming Convention
Source dataset names are consistent across (1) the FlowByActivity dataset 'SourceName' columns, (2) the parquet file names,
(3) the Crosswalk file names, and (4) the Source Catalog information. Source names are comprised of two or three components.
The first part of the name is the agency that published the data. The second component is the name or acronym
of the published dataset. The third piece of the naming schema, if it exists, is the topic of data parsed from the 
original dataset. Of the four FlowByActivity datasets imported from the U.S. Department of Agriculture (USDA), three are
data pulled from the same dataset, the Census of Agriculture (CoA). To make data easier to find, the CoA data is separated 
by topic (Cropland, Livestock, Product Market Value). As the FlowByActivity datasets are grouped by topic, some of the 
parquets contain multiple class types, meaning the Class type should be specified when calling on the data. The
USDA_CoA_Cropland dataframe includes acreage information for crops (Class = Land) and the number of farms that grow a
particular crop (Class = Other). 

## Creating a Flow-By-Activity Crosswalk
A crosswalk linking a Flow-By-Activity's unique FlowNames to NAICS is required for each Flow-By-Activity.

1. Generate a csv mapping each activity name in the Flow-By-Activity to NAICS 2012 codes and save in the [activitytosectormapping](https://github.com/USEPA/flowsa/tree/master/flowsa/data/activitytosectormapping) folder. These mapping files are only necessary for datasets that are not already NAICS based. It must be specified if the activities are NAICS-like in the [Source Catalog](https://github.com/USEPA/flowsa/blob/master/flowsa/data/source_catalog.yaml). 
    * Most mapping files are created with a .py file in the [Scripts](https://github.com/USEPA/flowsa/tree/master/scripts/FlowByActivity_Crosswalks) folder, some crosswalks are created manually. 
    * The mapping files do not include ratios for how an activity is mapped to a NAICS code in the event there are more than one NAICS related to an activity. Instead, ratios are created through the Flow-By-Sector methodology. 
1. If you create any of your own NAICS codes outside of the official NAICS, the NAICS crosswalk must be recreated by running the functions in [writeNAICScrosswalk.py](https://github.com/USEPA/flowsa/blob/master/scripts/writeNAICScrosswalk.py).

# Creating a Flow-By-Sector Dataset

1. Write "instructions" for how to attribute environmental data in the Flow-By-Activity datasets to North American Industrial Classification (NAICS) Codes. Write the instructions in a yaml file in the [flowbysectormethods](https://github.com/USEPA/flowsa/tree/master/flowsa/methods/flowbysectormethods) folder. See the [README](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbysectormethods/README.md) for configuration information of the yaml.
    * Data in a Flow-By-Activity dataset are converted to NAICS based on the values in the 'FlowName' column. There are two options for identifying which 'FlowNames' to allocate in an activity set in the method yaml. The first method is to manually list out the FlowNames in the flowbysectormethods yaml. The second option is to create a csv with FlowNames and the activity set they belong to, saving the csv in the [flowbysectoractivitysets](https://github.com/USEPA/flowsa/tree/master/flowsa/methods/flowbysectoractivitysets) folder. The scripts to generate the flowbysectoractivitysets are written in the [Scripts](https://github.com/USEPA/flowsa/tree/master/scripts/FlowBySector_Activity_Sets) folder. 

1. Add any functions required to help allocate a Flow-By-Activity dataset to NAICS in the same py [file](https://github.com/USEPA/flowsa/tree/master/flowsa/data_source_scripts) used to generate the Flow-By-Activity. These functions are optional, dependent on the data source.

1. Generate the Flow-By-Sector dataset by running [flowbyfunctions.py](https://github.com/USEPA/flowsa/blob/master/flowsa/flowbyfunctions.py), the script that calls on the information and functions specified in the flowbysectormethods yaml. 

# Flow-By-Activity and Flow-By-Sector Naming Convention
See explanation [here](https://github.com/USEPA/esupy/wiki/File-Naming-Structure).

# NAICS Crosswalk
Included in the package is a [NAICS Crosswalk](https://github.com/USEPA/flowsa/blob/master/flowsa/data/NAICS_Crosswalk_TimeSeries.csv), which maps NAICS across years for 2002, 2007, 2012, and 2017. All Flow-By-Sector dataframes are mapped to NAICS 2012 Codes. The basis of the crosswalk comes from [USEEIO's mapping](https://github.com/USEPA/useeior/blob/master/data/MasterCrosswalk2012.rda), which includes mapping NAICS to BEA codes. 

The NAICS crosswalk contains some 7-digit NAICS 2012 Codes, which are not official [US Census Codes](https://www.census.gov/naics/). These 7-digit codes are used to help link datasets when available data is only a component of a 6-digt NAICS (such as the [USDA Irrigation and Water Management Survey](https://github.com/USEPA/flowsa/blob/master/flowsa/data/activitytosectormapping/NAICS_Crosswalk_USDA_IWMS.csv) and the [USDA Census of Agriculture](https://github.com/USEPA/flowsa/blob/master/flowsa/data/activitytosectormapping/NAICS_Crosswalk_USDA_CoA_Cropland.csv)). The 7-digit codes can be aggregated to official NAICS, if specified in the FBS methodology. 

If you create any of your own NAICS codes, the NAICS crosswalk must be recreated by running the functions in [writeNAICSCrosswalk.py](https://github.com/USEPA/flowsa/blob/master/scripts/writeNAICScrosswalk.py).