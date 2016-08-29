Welcome to the TCGA_dbGaP wiki!

The goal extending TCGA queries to automatically find additional genomic data from dbGaP.

To query by a TCGA project, case or file ID:

`python fetch_dbGaP_and_TCGA.py -i <search id> -s <search type>`

To query by a TCGA disease name and/or study type:

`python fetch_dbGaP_and_TCGA.py -d <disease(s)> -n <study type(s)>`

When converting a TCGA search to dbGaP, three stringency levels are available: high, medium and low. High stringency only looks for exact matches, while medium stringency searches similar matches.
