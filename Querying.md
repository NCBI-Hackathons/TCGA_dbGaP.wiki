# Querying

There are two main ways to query dbGaP using our tool: by GDC project/case/file ID or by GDC disease and/or experimental strategy.

## Query by ID

The dbGaP database can be searched using GDC project, case or file ID. The disease and experimental strategies used in the queried ID will then be converted to dbGaP search terms.

For example, if the you are interested in neuroblastoma, there is one project in GDC focused on neuroblastoma: TARGET-NBL. To find all dbGaP results similar to the project TARGET-NBL, you can enter:

`python fetch_dbGaP_with_TCGA.py id -i TARGET-NBL -s project`

This fetches the GDC TARGET-NBL metadata and queries dbGaP for datasets of next generation sequencing of neuroblastoma. Project level information from TCGA is also returned. The dbGaP output returns 5 studies. If you are interested in a specific case, you can search by case:

`python fetch_dbGaP_with_TCGA.py id -i 001c294c-5ae8-55cd-bf07-88112e9b117b -s case`

The same dbGaP studies will be returned, though the case level TCGA will be returned. To query by a specific file:

`python fetch_dbGaP_with_TCGA.py id -i 857c3ffb-ce8d-4873-8200-ea36ffd30976 -s file`

Since this file only contains RNA-Seq data, only three dbGaP cases which contain RNA-seq data are returned. 

## Query by Term

You can search both TCGA and dbGaP at the same time using query by term. To search for TCGA and dbGaP studies of breast cancer, you can use:

`python fetch_dbGaP_with_TCGA.py term -d "Breast Invasive Carcinoma"`

To search by the type of data such as miRNA-seq, you can use:

`python fetch_dbGaP_with_TCGA.py term -n miRNA-Seq`

Various combinations of disease and data type can be queried. If you are interested in breast and stomach cancer miRNA-seq studies, you can search:

`python fetch_dbGaP_with_TCGA.py term -d "Breast Invasive Carcinoma","Stomach Adenocarcinoma" -n WXS`

This will return one dbGaP study of breast cancer. If you are also interested in 