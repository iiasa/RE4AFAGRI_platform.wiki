## Soft-linking the models

![RE4AFAGRI diagram](https://lh3.googleusercontent.com/ND7Ld9by5HOwWia1uvTGOSSmReCPBgf1iw_DRAmuF-SfSIzI1gVno6V68P4lbNYLpog=w2400)

### WaterCrop to M-LED:
  - WaterCrop produces .tif raster files of irrigation water requirements and yield growth potential for all African countries. These files are contained (and can be updated) in the `./MLED_database/input_folder/watercrop` folder and corresponding subfolders for each crop. 
WaterCrop output files are then read in the `scenario_countryname.R` file of M-LED. In particular, [`lines 55-75`](https://github.com/iiasa/RE4AFAGRI_platform/blob/e6b443acdc4322b2bcd52b46c49e1857671f3912/mled/country_scenarios/scenario_zambia.r#LL178C12-L186C11) of the `scenario_<countryname>.R` file read the WaterCrop output raster files of:
     - Rainfed cropland water requirements (in m3/month/year)
     - Irrigated cropland water requirements (in m3/month/year)
     - Current yield (in tons/ha/year)
     - Yield growth potential if the irrigation gap is closed (in tons/ha/year)

### WaterCROP to NEST:
  - NEST uses the same input as M-LED. These are specified...

### M-LED to OnSSET: 
  - The details of transferring the demand data from the MLED modelling into OnSSET compatible files are completed in the `MLED_extraction_to_OnSSET.ipynb` notebook in the onsset root folder

### OnSSET to NEST: 
  - Summary files of the OnSSET geospatial results are created when running the OnSSET scenarios in the `OnSSET_Scenario_Running.ipynb` inside the `onsset/onsset` Python code folder. These are used by NEST to split the demands appropriately for each region, rurality, year, technology type, and scenario
