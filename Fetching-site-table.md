This page describes the process that occurs during the fetching site table step of the NZGMDB Pipeline.

# Prerequisites
Does not require any

# Process
We utilize the FDSN Clients from obspy to fetch simple station information such as the network code, station code, lat, lon and elevation values. The "GEONET" client is used to obtain all of the stations in NZ and the "IRIS" client is used to fetch the single station SNZO.

This information is then paired with a file "Geonet  Metadata  Summary_v1.4.csv" found in the data folder of the NZGMDB github. This file contains site information such as whats shown below in the screenshot.

![image](https://github.com/ucgmsim/nzgmdb/assets/33056240/d07e5891-4dd7-45e9-9208-866deaaf5df1)

These are merged and if the station is not in the Geonet Summary file then it will not appear in the site table.

The domain of each site is also added by utilizing the "TectonicDomains_Feb2021_8_NZTM.shp" file in the data directory which gets added as a field called "site_domain_no" which is the associated domain number if the site is located in the region.

# Output
"site_table_basin.csv" which contains the following columns in the screen shot shown

![image](https://github.com/ucgmsim/nzgmdb/assets/33056240/8076fb82-eadf-4c63-aa88-38dcefebfe4d)
