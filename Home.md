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
The top level has 4 folders:
1. **flatfiles** (This contains all the csv data files for all records as well as skipped record information)
2. **IM** (Contains all the IM.csv files that are computed per record processed)
3. **snr_fas** (Contains all the snr_fas.csv files computed per record where there is a phase arrival)
4. **waveforms** (Holds all the mseed and text files for raw and processed records)

### Lower Levels
**IM**, **snr_fas** and **waveforms** have then a structure that is very similar underneath.
This is followed by a year folder such as "2022" and then an event folder which is the same as the evid such as "2022p002924".

After that it differs between as **IM** stores IM.csv files in the event folder per record with the naming convention evid_station_channel_location_IM.csv for example "2022p002924_DCZ_HN_20_IM.csv".

**snr_fas** is similar in which the same naming convention is used except with the suffix snr_fas.csv for example "2022p002924_DCZ_HN_20_snr_fas.csv" and are placed in the event directory too.

For **waveforms** under the event directory you then get 2 folders, **mseed** and **processed** where **mseed** contains the raw record data for all 3 components in a obspy Stream format. Filenames in the **mseed** directory are the same as IM and snr_fas except the changed suffix for just the record id and the file extension being .mseed for example "2022p002924_DCZ_HN_20.mseed". Under **processed** for each record that passes processing will get 3 files for each component 000 090 and ver. These are now a replacement of the files extensions for example "2022p002924_DCZ_HN_20.000" 2022p002924_DCZ_HN_20.090" "2022p002924_DCZ_HN_20.ver" and are all text files containing waveform data
