# Example 1: running the RE4AFAGRI platform for Zambia
### Step 1: cloning the Github repository

### Step 2: downloading the RE4AFAGRI databases

### Step 3: configuring and running WaterCROP

### Step 4: configuring and running M-LED

### Step 5: configuring and running OnSSET

### Step 6: configuring and running NEST

### Step 7: merging and analysing the results


***

# Example 2: defining a new scenario

## WaterCROP

## M-LED 

To define a new scenario in M-LED, the user can take two main type of actions:

- Edit the [`lines 55-75`](https://github.com/iiasa/RE4AFAGRI_platform/blob/8f8ee4a12caa1895375f52fa0e09d588bd874f46/mled/MLED_hourly.r#LL55C1-L75C102) of the `MLED_hourly.r` file, to specify:
    - SSP and RCP scenarios
    - Policy targets
    - Scenario names

- Edit the [scenario_<countryname>.R](https://github.com/iiasa/RE4AFAGRI_platform/tree/main/mled/country_scenarios) files, editing parameters and assumption throughout the script, and in particular between `lines 10-1725`.

## OnSSET

## NEST

***

# Example 3: running a new country analysis

## WaterCROP

WaterCROP already runs natively at a continental scale for sub-Saharan Africa, and thus this section is not relevant as outputs are already available for any SSA country.

## M-LED 

To prepare a new country model in M-LED, the user is required to take a number of steps:

* Start by duplicating one of the `scenario_<countryname>.R ` files in the `country_studies` folder of M-LED. Which of the existing countries is used as a template is indifferent. Rename the file to `scenario_<NEWcountryname>.R `, e.g. to `scenario_ethiopia>.R`.

* Adjust all the parameter values of the newly created `scenario_ethiopia>.R` to match the values for the country by ensuring to use the correct units (hint: look at the comments in the existing country scenarios files and compare the orders of magnitude of the numerical parameters).

* Collect country-specific data for the following:
    - Geocoordinates of healthcare facilities
    - Geocoordinates of schools
    - XXX

## OnSSET

## NEST
