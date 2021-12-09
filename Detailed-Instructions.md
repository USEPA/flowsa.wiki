# Step-By-Step Guide to Generating a Flow-By-Activity Dataset

Flow-By-Activity (FBA) datasets are environmental and other data formatted 
into a standardized table. The data are standardized to enable use for 
Flow-By-Sector (FBS) table generation. These instructions are written using 
PyCharm.

This example demonstrates creating the 2017 US Department of Agriculture 
(USDA) Census of Agriculture (CoA) Cropland FBA. The name for the FBA is 
“USDA_CoA_Cropland_2017.”

1. The first step is to write instructions for where the data can be found 
   in a YAML file. These data are written in a human-readable form is read 
   in as a pandas dictionary in python. The yaml for USGS_NWIS_WU can be found
   [here](https://github.com/USEPA/flowsa/blob/master/flowsa/data/flowbyactivitymethods/USGS_NWIS_WU.yaml).
   [[images/usda_coa_cropland_method.png]]

2. The first lines of the YAML are used to generate bibliography information.
   [[images/bibliography.png]]

3. The next lines indicate if an API key is required and if so, the name of 
   the API key.
   [[images/api_key.png]]

4. If an API key is required, a user must generate their own API key 
   ([instructions in the wiki](https://github.com/USEPA/flowsa/wiki/Using-FLOWSA#api-keys)) 
   and store the key in a .env file in a user’s
   [MODULEPATH](https://github.com/USEPA/flowsa/blob/master/flowsa/settings.py#L10).
   An example .env file is found in FLOWSA’s example folder,
   [here](https://github.com/USEPA/flowsa/blob/master/examples/API_Keys.env.example).

5. Most of the information in the YAML is used to build the URLs called to 
   import data.  


