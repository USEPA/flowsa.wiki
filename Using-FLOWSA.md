# Description of FLOWSA Outputs
Datasets from flowsa are saved as parquets in one of two formats, either as a [Flow-By-Activity](https://github.com/USEPA/flowsa/wiki/Available-Data#flow-by-activity-datasets) or a [Flow-By-Sector](https://github.com/USEPA/flowsa/wiki/Available-Data#flow-by-sector-datasets). Follow the respective links for a list of available datasets.

# Terms

_flows_: represent the physical movement of material, energy, entities or money as input or output to or between activities.
The terms __flows__ comes from life cycle assessment (ISO 14044).

_sectors_: generally these are economic sectors generating economic activity, but are extended
here to include households and institutional end users. Using the BEA definitions in input-output
tables, these can be either _industries_ or _commodities_.

_attribution_: The sectors through which activity uses, produces or receives the flows (input or output).

# Loading external Flow-By-Sector method YAMLs
Flow-By-Sector method YAMLs and activity sets can be stored and run outside the FLOWSA repository. The files require a specific directory structure, where method YAMLs are stored in a "flowbysectormethods" folder and activity sets are stored in "flowbysectoractivitysets" folder within the same parent folder. See the [HIO](https://github.com/USEPA/HIO/tree/main/flowsa) GitHub repository for an example of how to structure externally saved FBS methods.

# API Keys
To create some Flow-By-Activity datasets, a user must register and create a personalized API key. The API key must be saved within a manually created '.env' file labeled 'API_Keys.env' and stored in FLOWSA'S modulepath(`flowsa.settings.MODULEPATH`). See the [examples](https://github.com/USEPA/flowsa/tree/master/examples) folder for the setup of the ".env" file. All ".env" files are added to ["gitignore"](https://github.com/USEPA/flowsa/blob/master/.gitignore) and should never be uploaded to GitHub.

Flow-By-Activity datasets that require an API key (non-exhaustive list):
1. [BLS_QCEW](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbyactivitymethods/BLS_QCEW.yaml)
1. [Census_CBP](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbyactivitymethods/Census_CBP.yaml)
1. [Census_PEP_Population](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbyactivitymethods/Census_PEP_Population.yaml)
1. [EIA_MECS_Energy](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbyactivitymethods/EIA_MECS_Energy.yaml)
1. [USDA_ACUP_Fertilizer](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbyactivitymethods/USDA_ACUP_Fertilizer.yaml)
1. [USDA_ACUP_Pesticide](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbyactivitymethods/USDA_ACUP_Pesticide.yaml)
1. [USDA_CoA_Cropland](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbyactivitymethods/USDA_CoA_Cropland.yaml)
1. [USDA_CoA_Cropland_NAICS](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbyactivitymethods/USDA_CoA_Cropland_NAICS.yaml)
1. [USDA_CoA_Livestock](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbyactivitymethods/USDA_CoA_Livestock.yaml)
1. [USDA_IWMS](https://github.com/USEPA/flowsa/blob/master/flowsa/methods/flowbyactivitymethods/USDA_IWMS.yaml)

To create an API key for:
1. BLS is found [here](https://data.bls.gov/registrationEngine/)
1. Census is found [here](https://api.census.gov/data/key_signup.html)
1. EIA is found [here](https://www.eia.gov/opendata/register.php)
1. USDA_Quickstats is found [here](https://quickstats.nass.usda.gov/api)

# Output Files
1. Flow-By-Activity parquets
1. Flow-By-Sector parquets
1. Metadata JSON
1. General Log
1. Validation Log 

# Troubleshooting
If you encounter the error "pkgresoures.DistributionNotFound: The 'flowsa' distribution was not found and is required by the application":
1. In the command line, change directory to parent directory for github projects
1. Run: pip install -e flowsa

If you are coding as a developer and get errors importing functions from fedelemflowlist, esupy, or StEWI, install editable packages
1. In the command line, change directory to parent directory for github projects
1. Run: pip install -e Federal-LCA-Commons-Elementary-Flow-List
1. Run: pip install -e esupy
1. Run: pip install -e standardizedinventories

