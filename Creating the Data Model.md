# Data Collection & Integration
USDOT Federal Highway Administration and NCDOT both keep various information about each structure, but the two organizations utilize different information and coding practices. *Add more context here*

> [!NOTE]  
> URL links to the original sources of all data can be found in `100 Data/101 Sources`

## Isolating State County Codes
Because NCDOT only focuses on North Carolina, they use county codes within their structure numbers, while FHWA uses a combination of state and county codes to identify structures within the US. A `csv` document was created to connect the these codes used by FHWA and NCDOT. Since H&H Raleigh Office Bridge Inspection Team only works on structures in North Carolina, only the NC NBI was collected as a data source from FHWA.

Because each state DOT sends bridge data to FHWA it's assumed that there are some pieces of identifying data that are the same. The columns `FACILITY_CARRIED_007` (NBI) = `F_CARRIED` (DOT) and `FEATURES_DESC_006A` (NBI) = `FTR_INTRSC` (DOT). 

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-collection-01.png">

From this query a static lookup table consisting of `Federal County Code`, `State County Code` and `County` was made.

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-collection-02.png">

## Transforming Structure Numbers
NCDOT formats `BRDG_NBR` using a six digit code with leading zeros. Each structure number within the same counties uses the same first 3 digits, these are identified as state county codes. NBI formats `STRUCTURE_NUMBER_008` using an up to 15 digit code with leading zeros. When comparing both of these numbers, it's revealed that the last three digits are the same. Using this knowledge, any NBI structure numbers with letter were removed and the rest were rebuilt to mirror the DOT structure numbers since those are the numbers assigned to the team.

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-collection-03.png">

<br>

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-collection-04.png">



# Coding in VSCode
With Power Query having limited workspace real estate, VSCode is used to create `m` code. In PowerQuery, `(AbsolutePath) => Expression.Evaluate(Text.FromBinary(File.Contents(AbsolutePath)),#shared)` this function helps connect Power Query to the external coding files in the `200 Source` Folder. 

# Data Cleaning
Each table imported was taken through a general cleaning stage then specific tables were taken through a deep cleaning phase to handle the intricaces of the tables.

## General Cleaning
All the unnecessary columns were filtered out

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-cleaning-01.png">

All Blanks, "N", 0 and "NULL" values were replaced with `null` and return carriages were removed

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-cleaning-02bf.png">

<br>

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-cleaning-02af.png">

<br>

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-cleaning-03bf.png">

<br>

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-cleaning-03af.png">


## Deep Cleaning

`SUPERSTRUC` and `SUBSTRUC` data were switched in `DOT` Table

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-cleaning-04bf.png">

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-cleaning-04af.png">

Columns were renamed for analysis-ready use
<span>

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-cleaning-05bf.png">

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-cleaning-05af.png">

</span>

<br>

<span>

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-cleaning-06bf.png">

  <img src="https://github.com/pocamsenior/Bridge-Inspection-Team-Performance-Tracking/wiki/Data-Model/data-cleaning-06af.png">

</span>