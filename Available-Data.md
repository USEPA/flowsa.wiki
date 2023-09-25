Flow-By-Activity and Flow-By-Sector datasets can be accessed without running any FLOWSA methods in Python, but instead accessing EPA's [Data Common server](https://dmap-data-commons-ord.s3.amazonaws.com/index.html?prefix=flowsa/). It is recommended to download data with the most recent "Last Modified" date and newest version number. An explanation of the file naming schema can be found in the [esupy wiki](https://github.com/USEPA/esupy/wiki/File-Naming-Structure).

Data are stored as parquet files. Instructions for reading a parquet file in Python are found [here](https://github.com/USEPA/flowsa/wiki/Install-&-Run#reading-parquet-files) and an explanation of why we save the data as parquet files is found [here](https://github.com/USEPA/flowsa/wiki/Data-Storage#remote-storage).

# Flow Classes
Class | Description | FlowBySector Reference Unit | Flow Types |
--- | --- | --- | --- |
Chemicals | Chemicals and groups of chemicals as defined in the [Federal Elementary Flow List](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List) | kg | Modeled as ELEMENTARY_FLOWS produced by sectors |
Employment | Jobs | p | Modeled as ELEMENTARY_FLOWS produced by sectors |
Energy | Energy consumption, transfer as electricity or waste heat  | MJ | All types |
Geological | Mineral and metal use | kg | All types |
Land | Land area occupied | m2 | Modeled as ELEMENTARY_FLOWS consumed by sectors |
Money | Purchases | USDyear* | Modeled as TECHNOSPHERE_FLOWS with producing and consuming sectors | 
Water | Water use and release data, including wastewater | kg | All types |
Other | Misc flows used for supporting data | _varies_ | All types |

*USD unit value varies by year and is reported like 'USD2012'

# Flow-By-Activity Datasets
Source data are imported and formatted into [FlowByActivity](https://github.com/USEPA/flowsa/blob/master/format%20specs/FlowByActivity.md) datasets. The source data are only modified to meet column formatting criteria, meaning units are not standardized across "Class" types.
 
Code | Dataset | Class | Geographic Scale | Description | Years | Last Version Supporting Method |
---  | ---     | ---   | ---              | ---         | ---   | ---                            |
BEA_Detail_GrossOutput_IO | [Bureau of Economic Analysis Gross Output by Industry](https://www.bea.gov/data/industries/gross-output-by-industry) | Money | National | Gross output | 2002-2020 |   |
BEA_Detail_Make_AfterRedef | [Bureau of Economic Analysis Make Table After Redefinition](https://www.bea.gov/industry/input-output-accounts-data) | Money | National | Gross output,  producer value, after redefinition| 2002 |   |
BEA_Detail_Make_BeforeRedef |[Bureau of Economic Analysis Make Before Redefinitions](https://www.bea.gov/industry/input-output-accounts-data) | Money | National |Gross output before redefinition, detail level | 2012 |   |
BEA_Detail_Use_PRO_BeforeRedef |[Bureau of Economic Analysis Use Before Redefinitions](https://www.bea.gov/industry/input-output-accounts-data) | Money | National | Gross output before redefinition, detail level, producer value| 2012 |   |
BEA_Summary_Make_BeforeRedef |[Bureau of Economic Analysis Make Before Redefinitions](https://www.bea.gov/industry/input-output-accounts-data) | Money | National |Gross output before redefinition, summary level | 2012-2021 |   |
BEA_Summary_Use_PRO_BeforeRedef |[Bureau of Economic Analysis Use Before Redefinitions](https://www.bea.gov/industry/input-output-accounts-data) | Money | National | Gross output before redefinition, summary level, producer value| 2012-2021 |   |
BLM_PLS | [Bureau of Land Management Public Land Statistics](https://www.blm.gov/about/data/public-land-statistics) | Land | National | Land resources and information | 2007, 2011, 2012|   |
BLS_QCEW | [Bureau of Labor Statistics Quarterly Census of Employment and Wages](https://www.bls.gov/cew/) | Employment, Money, Other | National, State, County | Number of employees per industry, Annual payroll per industry, Number of establishments per industry |  2002, 2010-2021 |   |
Blackhurst_IO | [Input-Output Vector of 2002 Water Withdrawals for the United States](https://pubs.acs.org/doi/abs/10.1021/es903147k?journalCode=esthag) | Water| National | Input-Output vectors of US water withdrawals | 2002 |   |
CalRecycle_WasteCharacterization | [CalRecycle](https://www2.calrecycle.ca.gov/wastecharacterization/study) | Other | California | Disposal-Facility-Based Characterization of Solid Waste in California | 2014 |   |
Census_CBP | [Census Bureau County Business Patterns](https://www.census.gov/programs-surveys/cbp.html) | Employment, Money, Other | National, State, County | Number of employees per industry, Annual payroll per industry, Number of establishments per industry | 2010-2017 |   |
Census_PEP_Population | [Census Bureau Population Estimates](https://www.census.gov/programs-surveys/popest.html) | Other | National, State, County | Population | 2010, 2013-2017|   |
Census_VIP | [Value of Construction Put in Place](https://www.census.gov/construction/c30/c30index.html) | Money | National | Construction Spending | 2009-2020 |   |
EIA_CBECS_Land | [Energy Information Administration Commercial Buildings Energy Consumption Survey](https://www.eia.gov/consumption/commercial/) | Land | National | Floorspace by building type | 2012 |   |
EIA_CBECS_Water| [Energy Information Administration Commercial Buildings Energy Consumption Survey](https://www.eia.gov/consumption/commercial/) | Water | Country | Water consumption in large buildings | 2012 |   |
EIA_MECS_Energy| [Energy Information Administration Manufacturing Energy Consumption Survey](https://www.eia.gov/consumption/manufacturing/) | Energy, Other | Region | Fuel and nonfuel consumption of energy flows by manufacturing industries | 2010, 2014, 2018 |   |
EIA_MECS_Land | [Energy Information Administration Manufacturing Energy Consumption Survey](https://www.eia.gov/consumption/manufacturing/) | Land | National, Regional | Floorspace by building type | 2010, 2014, 2018 |   |
EIA_MER | [Energy Information Administration Monthly Energy Review](https://www.eia.gov/totalenergy/data/monthly/)  | Energy | National | Energy consumption and production | 2010-2020 |   |
EIA_SEDS | [EIA State Energy Data System](https://www.eia.gov/state/seds/) | Energy, Money | State | State energy production, consumption, prices, and expenditures | 2010-2020 |   |
EPA_CDDPath | [Construction and Demolition Debris](https://doi.org/10.23719/1503167) | Other | National |Estimates of amount and disposition of Construction and Demolition materials | 2014, 2018 |   |
EPA_EQUATES | [Air QUAlity TimE Series Project](https://cfpub.epa.gov/si/si_public_record_report.cfm?dirEntryId=350038&Lab=NERL)| Chemicals | | Chemical atmospheric concentrations and deposition | 2002-2017 |   |
EPA_FactsAndFigures | [EPA Facts and Figures](https://www.epa.gov/facts-and-figures-about-materials-waste-and-recycling/advancing-sustainable-materials-management) | Other | National | MSW  generation, recycling, composting, other food management, combustion with energy recovery and landfilling | 2018 |   |
EPA_GHGI | [Inventory of U.S. Greenhouse Gas Emissions and Sinks](https://www.epa.gov/ghgemissions/inventory-us-greenhouse-gas-emissions-and-sinks) | Chemicals, Energy, Other| National |  US GHG emissions and sinks by source, economic sector, and greenhouse gas | 2010-2020 |   |
EPA_NEI_Nonpoint |[Environmental Protection Agency National Emissions Inventory Nonpoint sources](https://www.epa.gov/air-emissions-inventories/national-emissions-inventory-nei) | Chemicals | County | Air emissions of criteria pollutants, criteria precursors, and hazardous air pollutants | 2008, 2011, 2014, 2017 |   |
EPA_NEI_Nonroad |[Environmental Protection Agency National Emissions Inventory Nonroad sources](https://www.epa.gov/air-emissions-inventories/national-emissions-inventory-nei) | Chemicals | County | Air emissions of criteria pollutants, criteria precursors, and hazardous air pollutants | 2008, 2011, 2014, 2017 |   |
EPA_NEI_Onroad |[Environmental Protection Agency National Emissions Inventory Onroad sources](https://www.epa.gov/air-emissions-inventories/national-emissions-inventory-nei) | Chemicals | County |  Air emissions of criteria pollutants, criteria precursors, and hazardous air pollutants | 2008, 2011, 2014, 2017 |   |
EPA_NI | [Nitrogen Inventories](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2019JG005110) | Chemicals | HUC8 | Nitrogen inputs and fluxes | 2002, 2007, 2012 |   |
EPA_PI | [Phosphorus Inventories](https://agupubs.onlinelibrary.wiley.com/action/downloadSupplement?doi=10.1029%2F2020JG005684&file=2020JG005684-sup-0002-Data+Set+SI-S01.xlsx)| Chemicals | HUC8 | Phosphorus inputs and fluxes | 2002, 2007, 2012 |   |
EPA_REI | [Recycling Economic Information](https://www.epa.gov/smm/recycling-economic-information-rei-report) | Employment, Money, Other | National | Environmental and economic impacts of recycling | 2012 |   | 
EPA_SIT | [State Inventory and Projection Tool](https://www.epa.gov/statelocalenergy/state-inventory-and-projection-tool)| Chemicals | State | GHG | 1990 - 2019 |   |
EPA_StateGHGI | [State GHG Emissions and Removals](https://www.epa.gov/ghgemissions/state-ghg-emissions-and-removals)| Chemicals | State | GHG | 1990 - 2020 |   |
EPA_WARMer | [Waste Reduction Model](https://raw.githubusercontent.com/USEPA/HIO/main/flowsa/WARMv15_env.csv)| Other | National | Waste generation and disposition | 2018 |   |
EPA_WFR | [Wasted Food Report](https://www.epa.gov/sites/default/files/2020-11/documents/2018_wasted_food_report-11-9-20_final_.pdf)| Chemicals, Energy, Money, Employment | National | Process LCA model data extracted from EPA WARM tool | 2018 |   |
NETL_EIA_PlantWater | [Modified EIA Thermoelectric Plant Water Withdrawals](https://github.com/USEPA/ElectricityLCI)| Water | National | Water discharge, consumption, withdrawal| 2015 | v1.3.2 |
NOAA_FisheryLandings | [National Oceanic and Atmospheric Administration Fisheries](https://foss.nmfs.noaa.gov/apexfoss/f?p=215:200) | Money | State | Fishery landings | 2012-2018 |   |
StatCan_GDP | [Statistics Canada Gross Domestic Product](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=3610043402) | Money | Canada | GDP for Canada| 2010-2015 |   |
StatCan_IWS_MI | [Statistics Canada Industrial Water Survey](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=3810003701) | Water | Country | Water use by NAICS | 2005, 2007, 2009, 2011, 2013, 2015 |   |
StatCan_LFS | [Statistics Canada Labour Force Study](https://www.statcan.gc.ca/eng/survey/household/3701) | Employment | Canada  | Employment by industry| 2010-2019 |   |
USDA_ACUP_Fertilizer | [Chemical Use Survey](https://www.nass.usda.gov/Surveys/Guide_to_NASS_Surveys/Chemical_Use/) | Chemicals | State | Fertilizer use by crop| 2012, 2015, 2017, 2018, 2020 |   |
USDA_ACUP_Pesticide | [Chemical Use Survey](https://www.nass.usda.gov/Surveys/Guide_to_NASS_Surveys/Chemical_Use/) | Chemicals | State | Pesticide use by crop| 2012, 2015, 2017, 2018, 2020|   |
USDA_CoA_Cropland | [USDA Census of Agriculture](https://www.nass.usda.gov/Publications/AgCensus/2017/index.php#full_report) | Land, Other | County | Crop area by farm size and irrigation status by crop | 2012, 2017 |   |
USDA_CoA_Cropland_NAICS | [USDA Census of Agriculture](https://www.nass.usda.gov/Publications/AgCensus/2017/index.php#full_report)  | Land | State | Crop area by farm size and irrigation status by NAICS| 2012, 2017 |   |
USDA_CoA_Livestock | [USDA Census of Agriculture](https://www.nass.usda.gov/Publications/AgCensus/2017/index.php#full_report) | Other | County | Livestock count by farm size |2012, 2017 |   |
USDA_ERS_FIWS | [USDA Farm Income and Wealth Statistics](https://www.ers.usda.gov/data-products/farm-income-and-wealth-statistics/) | Money | National, State | Cash receipts value | 2010-2019 |   |
USDA_ERS_MLU | [USDA Major Land Uses](https://www.ers.usda.gov/data-products/major-land-uses/) | Land | National | Land use by category | 2007, 2012 |   |
USDA_IWMS | [USDA Irrigation and Water Management Survey](https://www.nass.usda.gov/Surveys/Guide_to_NASS_Surveys/Farm_and_Ranch_Irrigation/) | Water | State | Water application rate by state and crop | 2013, 2018 |   |
USGS_MYB | [USGS Mineral Yearbook](https://www.usgs.gov/centers/national-minerals-information-center/minerals-yearbook-metals-and-minerals)| Geological| National | Imports, Exports, Production, Consumption | 2012-2018 |   |
USGS_NWIS_WU | [US Geological Survey Water Use in the US](https://www.usgs.gov/mission-areas/water-resources/science/water-use-united-states?qt-science_center_objects=0#qt-science_center_objects) | Water | County | Annual national level water use by various activities | 2010, 2015 |   |
USGS_SPARROW | [USGS SPARROW MAPPERS](https://www.usgs.gov/mission-areas/water-resources/science/sparrow-mappers) | Chemicals| HUC | Phosphorus and Nitrogen in streams and coastal waters | 2012 |   |
USGS_WU_Coef | [USDA Water Use Coefficients](https://pubs.er.usgs.gov/publication/sir20095041) | Water | National | Method for estimating water withdrawals for livestock | 2005 |   |

# Flow-By-Sector Datasets
Environmental, economic, waste and other resource data attributed to economic sectors, generally [NAICS](https://www.census.gov/naics/) codes, formatted into standard [FlowBySector](https://github.com/USEPA/flowsa/blob/master/format%20specs/FlowBySector.md) datasets. 
 
| Description | Code | Years | Geography | Number of methods of sector attribution | Comments | Last version that supports method |
| --- | --- | --- | --- | --- | --- | --- |
| Commercial RCRA-defined hazardous waste    | CRHW                      | national, state | 2013, 2015, 2017, 2019 | 1 | only have national version of 2017 |  |
| Commercial Non-hazardous waste             | CNHW                      | national, state, CA | 2013, 2015, 2017, 2019 | 1 | only have national version of 2017 |  |
| Criteria and hazardous air emissions       | CAP_HAP                   | national, state | 2014, 2018| 1 | only have state version of 2014, have 2014 version of only California (CA)  |  |
| Electricity generation                     | Electricity_gen_emissions | national        | 2016 | 1 |  | drop support in FLOWSAv2.0 |
| Employment                                 | Employment                | national, state | 2002, 2010, 2012-2020 | 1 | Not all years have both state and national |  |
| Greenhouse gas emissions                   | GHG                       | national, state | 2012-2020 | 1 | | |
| Land use                                   | Land                      | national, state | 2012 | 1 |  |  |
| Point source industrial releases to ground | GRDREL                    | national, state | 2012-2020 | 1 | only have national versions of 2017, 2020 |  |
| Point source releases to water             | TRI_DMR                   | national, state | 2012-2020 | 1 | only have national versions of 2017, 2020 |  |
| Waste                                      | REI_waste                 | national        | 2012 | 1 |  |  |
| Water withdrawal                           | Water                     | national, state        | 2010, 2015 | 3 | only have a state version for 2015 m1 | drop support of m2, m3 in FLOWSAv2.0 |
