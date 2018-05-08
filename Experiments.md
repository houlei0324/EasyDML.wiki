# Scalability
Until now, we run k-means as an example to show the scalability of EasyDML.    
## Datasets
Our experiments based on one dataset from [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/isolet). There are 7797 records in this dataset with 617 attributes, which has been classified into 150 classes.   
## Environment
On the cluster of BUAA-ACT, we test the performance of the distributed k-means using 4, 6, 8, 10, and 12 processors for comparing and proving the scalability of EasyDML. For each experiment, we use maximum iteration and the threshold as the termination condition, and run 5 times to get the average value of them.
## Results
<img src="https://github.com/houlei0324/EasyDML/blob/master/img/kmeans-linear.png" width="45%" height="45%">  
<img src="https://github.com/houlei0324/EasyDML/blob/master/img/kmeans-log.png" width="45%" height="45%">

The results of experiments has been listed in [Google Doc](https://docs.google.com/spreadsheets/d/1XWOnhXe3j-JBuA8eRT0CXVs5AjOxExcQOeO_mk3WPfo/edit#gid=0).  Those figures above give out the results of our experiments. According to the results,