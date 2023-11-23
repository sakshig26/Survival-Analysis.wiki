In the course of this project, multiple Data-Sources were referred and information was retrieved.

Proposed methodology is performed over various Cancers of TCGA-consortium and data has been downloaded from https://www.cbioportal.org/.
We tested our method on TCGA-Cancers like Breast, Lung, GBM and Ovarian, the files that were primarily used to form relevant data-set are:

**Clinical Patient Data**
This contains unique patient level clinical information like age, sex, overall survival status, overall survival months, cancer staging information and so that is required to do survival analysis of the patient. 

**Clinical Sample Data**
This file contains information for unique patients including TMB, MSI sensor score, detailed Cancer type, somatic status, tumor tissue site.

**Mutation Data**
This file contains generally bulk amount of data that corresponds to genes mutation information for patients like start and end position of chromosome, type pf mutation like SNP, DNP etc. This file contains multiple records for each patient corresponding to each mutation.

Above three files are merged with Patient ID as common key across them and relevant data-set is formed for analysis.

Links for the Data-download:

BREAST:https://www.cbioportal.org/study/summary?id=brca_tcga_pan_can_atlas_2018
LUNG:https://www.cbioportal.org/study/summary?id=luad_tcga_pan_can_atlas_2018
GBM:https://www.cbioportal.org/study/summary?id=gbm_tcga_pan_can_atlas_2018
OV:https://www.cbioportal.org/study/summary?id=ov_tcga_pan_can_atlas_2018

Apart from this,

Protein Network from String DB

Gene list: Cosmic Data-base

Gene interaction list



