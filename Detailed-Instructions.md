# Step-By-Step Guide to Generating a Flow-By-Activity Dataset

Flow-By-Activity (FBA) datasets are environmental and other data formatted
into a standardized table. The data are standardized to enable use for
Flow-By-Sector (FBS) table generation. These instructions are written using
PyCharm.

This example demonstrates creating the 2017 US Department of Agriculture (USDA)
Census of Agriculture (CoA) Cropland FBA. The name for the FBA is
“USDA_CoA_Cropland_2017.”

1. The first step is to write instructions for where the data can be found in 
a YAML file. These data are written in a human-readable form is read in as a
pandas dictionary in python. The yaml for USGS_NWIS_WU can be found [here]
   (https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbyactivitymethods/USGS_NWIS_WU.yaml).
[[images/usda_coa_cropland_method.png]]
2. The first lines of the YAML are used to generate bibliography information. 