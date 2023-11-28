In this work, proposed methodology has lots of novelty in terms of type of data that is being dealt, random walk score data for each gene and for each unique patient that is fed into the deep neural network as well as inclusion of the clinical information like Age, Tumor mutation burden, MSI sensor score. The whole methodology is divided into two major modules:

1. Random walk module
1. Deep Neural Network module

![proposed](https://github.com/sakshig26/Survival-Analysis/assets/104989737/a72d0271-2520-4475-b95b-fe4fdad047e5)

Fig: Overview of proposed Methodology

**Step 1:** TCGA-cancer Data is downloaded and processed from the https://www.cbioportal.org/. Relevant files (sample, mutation and clinical) were merged and requirement specific data-set was being formed.

**Step 2:** Exploratory data-analysis is being done on the merged data and graphs are being drawn to study information like gender, smoking history, staging information, missing values, statistics of data etc.

**Step 3:** In this step, seed for Random walk module is being formed by finding out mutated genes for each unique patient. This list look below where P1,P2,P3 signifies patient id and other columns specifies genes mutated from TCGA-Data:

<img width="527" alt="image" src="https://github.com/sakshig26/Survival-Analysis/assets/104989737/572f68b1-f646-4cbe-b025-50d9a02e4bb4">

**Step 4: Random Walk Module**
This step is very important and novel part of the proposed methodology.






 