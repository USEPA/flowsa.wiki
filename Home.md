# Project Objectives
FLOWSA has two objectives:
1. Import environmental (and other types of) data from publicly available datasets, formatting the data into a standardized table, a [Flow-By-Activity](https://github.com/USEPA/flowsa/blob/master/format%20specs/FlowByActivity.md) dataset. Flow-By-Activity datasets are largely unchanged from the original data source, with the exception of formatting. Data that are currently available in the Flow-By-Activity format are listed [here](https://github.com/USEPA/flowsa/wiki/Available-Data#flow-by-activity-datasets). See [Creating a Flow-By-Activity Dataset](https://github.com/USEPA/flowsa/wiki/GitHub-Contributors#creating-a-flowbyactivity-dataset) for details on methodology.

1. Attribute resource use, waste, emissions, and loss to 6-digit North American Industrial Classification (NAICS) Codes, formatting the data into a standardized [Flow-By-Sector](https://github.com/USEPA/flowsa/blob/master/format%20specs/FlowBySector.md) table. These new datasets are generally created using multiple Flow-By-Activity datasets. A list of available Flow-By-Sector datasets can be found [here](https://github.com/USEPA/flowsa/wiki/Available-Data#flow-by-sector-datasets), with a more detailed explanation of methodology found in [Creating a Flow-By-Sector Dataset](https://github.com/USEPA/flowsa/wiki/GitHub-Contributors#creating-a-flowbysector-dataset).

    * Flow-By-Sector example: The main data source for creating a ["Water" Flow-By-Sector](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbysectormethods/Water_national_2015_m1.yaml) table is the [USGS](https://waterdata.usgs.gov/nwis), which publishes national water withdrawal information for nine broad categories. One of these categories is "Irrigation Crop", which can only be [mapped](https://github.com/USEPA/flowsa/blob/master/flowsa/data/activitytosectormapping/Crosswalk_USGS_NWIS_WU_toNAICS.csv) to 3-digit NAICS ('111' and '112'). To reach the objective of mapping water withdrawal information to 6-digit NAICS, additional Flow-By-Activity datasets are called on for allocation purposes. In the case of "Irrigation Crop", acreage by crop type and water application rates (gal/acre) by crop type are multiplied to calculate water use by crop type at the 6-digit NAICS. A ratio is calculated for the quantity of water used by a crop out of the total water use calculated using the USDA datasets. This ratio is then multiplied by the USGS water withdrawal information for "Irrigation Crop", allocating the 3-digit NAICS to 6-digits.
      * Acreage information is published in the US Department of Agriculture (USDA) Census of Agriculture (CoA) and water application rates are published in the USDA Irrigation and Water Management Survey (IWMS).

# Output Files
1. Flow-By-Activity parquets
1. Flow-By-Sector parquets
1. Metadata JSON
1. General Log
1. Validation Log 

# Projects Using FLOWSA Output
1. FlowBySector datasets are used in the [USEEIO](https://github.com/USEPA/useeior) modeling efforts, where the NAICS are mapped to BEA sector codes and transformed into satellite tables for the purposes of environmentally-extended input-output modeling. 
