# Querying

There are two main ways to query dbGaP using our tool: by GDC project/case/file ID or by GDC disease and/or experimental strategy.

## Query by ID

The dbGaP database can be searched using GDC project, case or file ID. The disease and experimental strategies used in the queried ID will then be converted to dbGaP search terms.

For example, if the you are interested in finding all dbGaP results similar to the Project TARGET-NBL, you can enter

`python fetch_dbGaP_with_TCGA.py id -i TARGET-NBL -s project`

This fetches the GDC TARGET-NBL metadata and queries dbGaP for datasets of next generation sequencing of neuroblastoma. Project level information from TCGA is returned. The dbGaP output returns 5 studies. To query by case:

`python fetch_dbGaP_with_TCGA.py id -i 001c294c-5ae8-55cd-bf07-88112e9b117b -s case`

The same dbGaP studies will be returned, though the case level TCGA will be returned. To query by file:

`python fetch_dbGaP_with_TCGA.py id -i 857c3ffb-ce8d-4873-8200-ea36ffd30976 -s file`

Since this file only contains RNA-Seq data, only three dbGaP cases are returned. 

## Query by Term

You can search both TCGA and dbGaP at the same time using query by term. To search for TCGA and dbGaP studies of breast cancer, you can use:

`python fetch_dbGaP_with_TCGA.py term -d "Breast Invasive Carcinoma"`