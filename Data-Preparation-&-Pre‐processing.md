To this architecture, following Inputs are provided:

Entire data matrix of unique RWR score for each patient and for each gene. This matrix is used to create following matrices that also add up for Input:

1. Training Data matrix.
1. Test Data Matrix.
1. Validation Data Matrix
1. Clinical Information from the Data-set like Age, MSI, TMB.

**RWR matrix example:**

**1. Initialization of Matrix:** With the help of RWR code, Data-Matrix is created where:
Number of rows corresponds to numbers of patients in data-set.
Number of columns refers to the number of unique genes present in the cosmic data-base gene list.
![image](https://github.com/sakshig26/Survival-Analysis/assets/104989737/56059761-fcb1-41d7-a2be-ccd43f880119)

**2. Intermediate RWR O/P**
Once matrix is created, Random walk code is run to find out the unique score of each gene and the intermediate matrix is populated. This score tells about the relevance of the gene in the protein network given.
![image](https://github.com/sakshig26/Survival-Analysis/assets/104989737/5eaf0a05-5cc6-49b5-b291-bf5c9080b021)

**3. Final RWR matrix**
The matrix initialized at step 1 is now populated for each patient and each gene that is mutated as well as contained in the cosmic gene list and the final output looks like below where :
![image](https://github.com/sakshig26/Survival-Analysis/assets/104989737/797f4504-323b-475e-b092-04e06735e407)







