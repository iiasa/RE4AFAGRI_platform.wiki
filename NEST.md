## Introduction

The NExus Solutions Tool (NEST) is an open modelling platform that integrates multi-scale energy–water–land 
resource optimization with distributed hydrological modelling. The approach provides insights into the 
vulnerability of water, energy and land resources to future socioeconomic and climatic change and how 
multi-sectoral policies, technological solutions and investments can improve the resilience and sustainability 
of transformation pathways while avoiding counterproductive interactions among sectors. NEST can be applied 
at different spatial and temporal resolutions, and is designed specifically to tap into the growing body of 
open-access geospatial data available through national inventories and the Earth system modelling community. 

The documentation and code for the initial case studies is published by Vinca et al., 2020.
For this application, a newer version of NEST has been developed, which uses the MESSAGEix framework 
developed at IIASA and allows the generation of country models with representation of the Energy-water-land 
systems similar to the previously developed NEST model in Vinca et al., 2020. This new version has been published as the open-source module MESSAGEix-Nexus (links to [Code](https://github.com/iiasa/message-ix-models) and [Documentation](https://docs.messageix.org/projects/models/en/latest/water/index.html)), therefore the names NEST and MESSAGEix-Nexus might be used interchangeably in this documentation.

Temporal and spatial resolution
The time horizon and the temporal and spatial resolution of NEST can be defined by the user, assuming that data is available to populate the required parameters. For the LEAP-RE application on Zambia, the model has 10-year time steps starting from 2020 until 2060 and monthly sub-annual timesteps.
Spatially, some sector are defined at the country level and other at the Basin Country Units (BCU) wich are defined by crossing HYDROSHED basins (level 4) with Zambian administrative boundaries.

<img src="https://github.com/iiasa/RE4AFAGRI_platform/assets/22025365/df067fc0-d6c3-4eed-b1f5-11353e3eb69b" width="650" height="500">
Figure 1: Spatial resolution of NEST-Zambia

| Sector  |  Temporal resolution |  Spatial resolution |
|---|---|---|
|  Electricity supply connected to the grid |  yearly | country  |
| Primary energy resources  | yearly  | country  |
| non-electricity energy demands | yearly | country | 
| off-grid electricity demand and supply | monthly | BCU |
| Water balance and infrastructure | monthly | BCU |
| Irrigation requirements from crops | monthly | BCU | 

## Model structure

<img src="https://github.com/iiasa/RE4AFAGRI_platform/assets/22025365/561e7431-5342-44b0-bacc-54cb8f46cbaa" width="800" height="500">
Figure 2: NEST framework for LEAP-RE4AFRI

To understand the Energy system of a MESSAGEix model we recommend looking at the comprehensive documentation of [MESSAGEix-GLOBIOM](https://docs.messageix.org/projects/global/en/latest/water/index.html).

The detailed description of the updated MESSAGEix-Nexus module is currently under review and will be made available soon.

The land sector is in this country-model version simplified to only consider agriculture and irrigation. Crop land use, yield and water withdrawals are estimated from WaterCrop and used as input in NEST.

The documentation of the code needed to compile and run NEST is available and regularly updated at the [MESSAGEix documentation](https://docs.messageix.org/en/stable/)

### Building a MESSAGEix-Nexus country model

![nest1](https://github.com/iiasa/RE4AFAGRI_platform/assets/22025365/437de940-2cc5-4e12-8df2-bea66c906b5c)

Figure 3: process to build NEST-Zambia

The country model for Zambia used as a case study for this project has been built following the process depicted in Figure 3 and described below, which could be in principle replicated for other countries. The process is achieved by any user by running the script [build.py](https://github.com/iiasa/RE4AFAGRI_platform/blob/main/nest/message_ix_models/project/leap_re_nest/build.py)
1. Downscaling an energy system model from the Global to a country implementation. This step is the only part that unfortunately relies on non-open-source scripts and requires guidance from the developers. In this case, the resulting scenarios needed for the next steps is provided in `.csv` format and it will be automatically read from the `build.py` file

2. Adding sub-nodes and sub-annual timesteps as desired (**add link to shapefile)**

3. Adding electricity demand from M-LED and off-grid renewable parameters from OnSSET

4. Apply the Nexus module (in this case only water)

5. add irrigation demand from WaterCROP

## Input data and scenarios



## Running the model

## Analysing the outputs

## Runtime, frequent issues, and FAQs


***

## Preparing a new country analysis

## Designing a new scenario






