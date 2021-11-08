# Contributing to flowsa
flowsa contributions are managed through a standard GitHub process, by [forking](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) this repository, making changes, and creating a pull request in the main repository for an administrator review.

Please use separate commits for different functional changes to allow for git cherry-pick.
 
## Description of flowsa Outputs
Datasets from flowsa are saved as parquets in one of two formats, either as a [Flow-By-Activity](https://github.com/USEPA/flowsa#flowbyactivity-datasets) or a [Flow-By-Sector](https://github.com/USEPA/flowsa#flowbysector-datasets). Follow the respective links for a list of available datasets.

### Terms

_flows_: represent the physical movement of material, energy, entities or money as input or output to or between activities.
The terms __flows__ comes from life cycle assessment (ISO 14044).

_sectors_: generally these are economic sectors generating economic activity, but are extended
here to include households and institutional end users. Using the BEA definitions in input-output
tables, these can be either _industries_ or _commodities_.

_attribution_: The sectors through which activity uses, produces or receives the flows (input or output).

### Creating a Flow-By-Activity Dataset

1. Write "instructions" for how to find the original data source being imported (i.e. a webpage). Write the instructions in a yaml file in the [flowbyactivitymethods](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbyactivitymethods) folder. See the [README](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbyactivitymethods/README.md) for configuration information of the yaml.

1. Write any functions needed to help pull, parse, and format the data in a single [script](https://github.com/USEPA/flowsa/tree/master/flowsa) with the same SourceName as that used in the flowbyactivitymethods yaml. Any functions written in this script should be called on in the method yaml.

1. Generate the Flow-By-Activity datset by running [flowbyactivity.py](https://github.com/USEPA/flowsa/blob/master/flowsa/flowbyactivity.py). This file houses the script that calls on the information in the flowbyactivitymethods yaml (1) and the functions specific to a data source (2).
1. Update the [source catalog yaml](https://github.com/USEPA/flowsa/blob/master/flowsa/data/source_catalog.yaml) with the information specific to the dataset. 
 
#### FlowByActivity Naming Convention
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

#### API Keys
To create some Flow-By-Activity datasets, a user must register and create a personalized API key. The API key must be saved as a .txt in a user's local directory ([how to find local directory](https://github.com/USEPA/flowsa/wiki/Data-Storage#local-storage)), within a folder labeled "API_Keys". The .txt requires a set name in the form of the host name and '_API_KEY.txt' like 'Census_API_KEY.txt'. The function for how the API key is loaded is located [here](https://github.com/USEPA/flowsa/blob/master/flowsa/common.py#L96).
Flow-By-Activity datasets that require an API key:
1. [Census_CBP](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbyactivitymethods/Census_CBP.yaml)
1. [Census_PEP_Population](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbyactivitymethods/Census_PEP_Population.yaml)
1. [USDA_CoA_Cropland](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbyactivitymethods/USDA_CoA_Cropland.yaml)
1. [USDA_CoA_Cropland_NAICS](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbyactivitymethods/USDA_CoA_Cropland_NAICS.yaml)
1. [USDA_CoA_Livestock](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbyactivitymethods/USDA_CoA_Livestock.yaml)
1. [USDA_IWMS](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbyactivitymethods/USDA_IWMS.yaml)

To create an API key for:
1. Census_API_KEY.txt go [here](https://www.census.gov/data/developers/updates/new-discovery-tool.html)
2. USDA_Quickstats_API_KEY.txt go [here](https://quickstats.nass.usda.gov/api)

### Creating a Flow-By-Activity Crosswalk
A crosswalk linking a Flow-By-Activity's unique FlowNames to NAICS is required for each Flow-By-Activity.

1. Generate a csv mapping each activity name in the Flow-By-Activity to NAICS 2012 codes and save in the [activitytosectormapping](https://github.com/USEPA/flowsa/tree/master/flowsa/data/activitytosectormapping) folder. These mapping files are only necessary for datasets that are not already NAICS based. It must be specified if the activities are NAICS-like in the [Source Catalog](https://github.com/USEPA/flowsa/blob/master/flowsa/data/source_catalog.yaml). 
    * Each mapping file is created with a .py file in the [Scripts](https://github.com/USEPA/flowsa/tree/master/scripts/FlowByActivity_Crosswalks) folder. 
    * The mapping files do not include ratios for how an activity is mapped to a NAICS code in the event there are more than one NAICS related to an activity. Instead, ratios are created through the Flow-By-Sector methodology. 

### Creating a Flow-By-Sector Dataset

1. Write "instructions" for how to attribute environmental data in the Flow-By-Activity datasets to North American Industrial Classification (NAICS) Codes. Write the instructions in a yaml file in the [flowbysectormethods](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbysectormethods) folder. See the [README](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbysectormethods/README.md) for configuration information of the yaml.
    * Data in a Flow-By-Activity dataset are converted to NAICS based on the values in the 'FlowName' column. There are two options for identifying which 'FlowNames' to allocate in an activity set in the method yaml. The first method is to manually list out the FlowNames in the flowbysectormethods yaml. The second option is to create a csv with FlowNames and the activity set they belong to, saving the csv in the [flowbysectoractivitysets](https://github.com/USEPA/flowsa/tree/master/flowsa/data/flowbysectoractivitysets) folder. The scripts to generate the flowbysectoractivitysets are written in the [Scripts](https://github.com/USEPA/flowsa/tree/master/scripts/FlowBySector_Activity_Sets) folder. 

1. Add any functions required to help allocate a Flow-By-Activity dataset to NAICS in the same py [file](https://github.com/USEPA/flowsa/tree/master/flowsa) used to generate the Flow-By-Activity. These functions are optional, dependent on the data source.

1. Generate the Flow-By-Sector dataset by running [flowbyfunctions.py](https://github.com/USEPA/flowsa/blob/master/flowsa/flowbyfunctions.py), the script that calls on the information and functions specified in the flowbysectormethods yaml. 

### Flow-By-Activity and Flow-By-Sector Naming Convention
See explanation [here](https://github.com/USEPA/esupy/wiki/File-Naming-Structure).

## NAICS Crosswalk
Included in the package is a [NAICS Crosswalk](https://github.com/USEPA/flowsa/blob/master/flowsa/data/NAICS_Crosswalk.csv), which maps NAICS across years for 2002, 2007, 2012, and 2017. All Flow-By-Sector dataframes are mapped to NAICS 2012 Codes. The basis of the crosswalk comes from [USEEIO's mapping](https://github.com/USEPA/useeior/blob/master/inst/extdata/Crosswalk_MasterCrosswalk.csv), which includes mapping NAICS to BEA codes. 

The NAICS crosswalk contains some 7-digit NAICS 2012 Codes, which are not official [US Census Codes](https://www.census.gov/cgi-bin/sssd/naics/naicsrch). These 7-digit codes are used temporarily to help link datasets when available data is only a component of a 6-digt NAICS (such as the [USDA Irrigation and Water Management Survey](https://github.com/USEPA/flowsa/blob/master/flowsa/data/activitytosectormapping/Crosswalk_USDA_ERS_FIWS_toNAICS.csv) and the [USDA Census of Agriculture](https://github.com/USEPA/flowsa/blob/master/flowsa/data/activitytosectormapping/Crosswalk_USDA_CoA_Cropland_toNAICS.csv)). The 7-digit codes are aggregated to official 6-digit codes. 

If you create any of your own NAICS codes, the NAICS crosswalk must be recreated by running the function [`update_naics_crosswalk`](https://github.com/USEPA/flowsa/blob/master/scripts/write_NAICS_from_useeior.py#L136).

## Troubleshooting
If you encounter the error "pkgresoures.DistributionNotFound: The 'flowsa' distribution was not found and is required by the application":
1. In the command line, change directory to parent directory for github projects
1. Run: pip install -e flowsa

If you are coding as a developer and get errors importing functions from fedelemflowlist, esupy, or StEWI, install editable packages
1. In the command line, change directory to parent directory for github projects
1. Run: pip install -e Federal-LCA-Commons-Elementary-Flow-List
1. Run: pip install -e esupy
1. Run: pip install -e standardizedinventories

