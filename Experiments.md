# Scalability
Until now, we run k-means as an example to show the scalability of EasyDML.    
## Datasets
Our experiments based on one dataset from [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/isolet). There are 7797 records in this dataset with 617 attributes, which has been classified into 150 classes.   
## Environment
On the cluster of BUAA-ACT, we test the performance of the distributed k-means using 4, 6, 8, 10, and 12 processors for comparing and proving the scalability of EasyDML. For each experiment, we use maximum iteration and the threshold as the termination condition, and run 5 times to get the average value of them.
## Results

Figure 1 and figure 2 gives out the results of our experiments. According to the results,