# Welcome to the NZGMDB WIKI

This wiki will explain all the processes and steps of the pipeline in details from start to finish.

# Overview
The pipeline is split into many small subtasks which are described briefly below
1. **Fetching site table** (Gets all the sites in the NZ network domain + SNZO and gathers data such as Vs30 and basin info)
2. **Parse Geonet** (Gets all mseed files from Geonet and starts the earthquake source table)
3. **Add Tectonic domain** (Adds the tectonic type to the earthquake source table)
4. **Phase Arrival** (Generates the P and S Wave arrival times for records using a custom P wave picker and the inclusion of Geonet pick data)
5. **Calculate SNR** (Computes SNR and FAS Intensity Measure files)
6. **Calculate Fmax** (Computes Fmax from SNR data)
7. **GMC** (Machine Learning Model to classify records and produce Fmin)
8. **Process records** (Filters records based on GMC results and performs wave processing to turn mseeds into text files)
9. **IM Calculation** (Performs Intensity Measure Calculations such as pSA etc.)
10. **Merge IM results** (Merges all IM result files together and applies a Ds595 filter)
11. **Calculate Distances** (Determines correct nodal plane, calculates rrup values for propagation table)
12. **Merge flatfiles** (Merges all flatfiles to ensure to remove filtered entries and split IM results per component into different flatfiles)

Currently GMC can't be run with the rest of the pipeline and requires a different environment to run.
Therefore the pipeline is split into 3 sections (Pre GMC, GMC, Post GMC) where Pre GMC automates 1 - 6 and Post GMC automates 8 - 12 as shown in the image below.

![NZGMDB v2](https://github.com/ucgmsim/nzgmdb/assets/33056240/30cd6174-a018-412f-8756-8d7a1e7ae262)

# File Structure
Below explain the file structure of the current NZGMDB after a successful run of the pipeline. This will also go over filename conventions.

## Top Level
The top level 
