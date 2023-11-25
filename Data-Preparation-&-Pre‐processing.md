**Procedure**
1. First of all Protein-Gene mapping output file was being created with the help of script, protein network was obtained from string db that was pre-processed for invalid gene names and other messy information to create the final gene-gene interaction file with score.
1. Merge all three csv in each data-set to prepare final data-set.
1. Grouping all the genes that are mutated corresponding to unique patient ids to form seed for the random walk code. 
1. Calculate unique mutation score (Sg values) with the help of following algorithm.
**Pseudo Algorithm:**
1. For each x in gene list
start
 2. search x in mutated genes list[y], where y belongs list of unique patients

 3. if x is in mutated genes list[y]

 4. calculate length of mutated genes list[y]

 5. calculate sg score/length of mutated genes list[y]
 
 end
6. Reiterate for another gene in list


Step9: Switching To R Code-RWR

![image](https://user-images.githubusercontent.com/104989737/208085220-e7586cc1-cae4-4f53-9b25-d576a2cf224e.png)


•	I/P- Sg values of train data

•	Seed of test data: Gene list of patients of test data

•	With the help of code variable length seed was handled

•	Dataframe was being created to store Rwr Score, Node Name in ascending for Top k genes for train data. 

•	Then, check if  test data genes that are present as seed to RWR in merged data and calculate average of it. 
Biological Significance:This will give us a hint that if a gene is mutated then based on this action, other genes that will also be mutated.

Step10: Output obtained from RWR code that has records as same as that of the number of records in the seed of RWR.

Step11: Calculate median value and put for threshold.

Step12: Survival Analysis code
I/P- Threshold value from Python code
Kapler meyrs plots
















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







