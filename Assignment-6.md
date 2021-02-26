###ICP 6

##1.	Apply K means clustering in the 'CC.csv' data set:

I started by reading the csv file into the 'dataset' variable, identifying the null values, and filling those values with the mean values.

![image](https://user-images.githubusercontent.com/54555320/109354102-e3cd7680-7842-11eb-8591-8882db45888e.png)

Then I used the "elbow method" to determine what the number of clusters should be:

![image](https://user-images.githubusercontent.com/54555320/109354262-28591200-7843-11eb-8699-0f7270070682.png)

This produced the following graph:

![image](https://user-images.githubusercontent.com/54555320/109354324-40309600-7843-11eb-9227-40730d603fa0.png)

From this, I determined that the number of clusters used should be n=3. The next step was to build the model using the KMeans algorithm:

![image](https://user-images.githubusercontent.com/54555320/109354474-7c63f680-7843-11eb-9de2-45346c19ecc1.png)

The silhouette score was found by "score = metrics.silhouette_score(x, y_cluster_kmeans)"


##2.	Try feature scaling and then apply KMeans on the scaled features. Did that improve the Silhouette score?

Next, I performed feature scaling on the CC data with the following code:

![image](https://user-images.githubusercontent.com/54555320/109354986-322f4500-7844-11eb-9030-232596abdbb2.png)

Then I applied the KMeans algorithm to the scaled features and determined the silhouette score for the scaled data:

![image](https://user-images.githubusercontent.com/54555320/109355130-6276e380-7844-11eb-8a71-438d32171686.png)


##3.	Apply PCA on the same data set. Apply kMeans algorithm on the PCA result and report your observation if the silhouette score improved or not?

The last step was to apply PCA to the scaled data set,

![image](https://user-images.githubusercontent.com/54555320/109355612-15dfd800-7845-11eb-83da-5539b18ec707.png)

and apply the KMeans algorithm to those features:

![image](https://user-images.githubusercontent.com/54555320/109355953-a1f1ff80-7845-11eb-8e71-7d64e4dd571e.png)

The silhouette score was again found using "score3 = metrics.silhouette_score(x_pca, y_cluster_kmeans_pca)"

##Bonus Question

I visualized the distribution of silhouette scores for each of the questions.

Question 1, CC data, silhouette score distribution:

![image](https://user-images.githubusercontent.com/54555320/109356305-23499200-7846-11eb-96ac-f57868e16918.png)

Output:

![image](https://user-images.githubusercontent.com/54555320/109356657-a2d76100-7846-11eb-948e-b6b3d656d4e9.png)

Question 2, CC data with features scaling, silhouette score distribution:

![image](https://user-images.githubusercontent.com/54555320/109356432-4ffda980-7846-11eb-826a-6a8696a1c8bb.png)

Output:

![image](https://user-images.githubusercontent.com/54555320/109356750-c26e8980-7846-11eb-8d36-f9e94382c625.png)

Question 3, CC data with features scaling and PCA application, silhouette score distribution:

![image](https://user-images.githubusercontent.com/54555320/109356519-74f21c80-7846-11eb-8687-465d4ec8e690.png)

Output:

![image](https://user-images.githubusercontent.com/54555320/109356882-f34ebe80-7846-11eb-9445-713afc4f610f.png)


The output for the calculated silhouette scores was:

![image](https://user-images.githubusercontent.com/54555320/109356980-137e7d80-7847-11eb-8daa-47d31ba5e117.png)

The silhouette score got worse from question 1 to question 2 after feature scaling. One possible reason for this could be because some columns may have a categorical nature despite being represented numerically. Applying PCA to the scaled data did improve the silhouette score, as expected.


Video link: https://www.youtube.com/watch?v=vhsy10wFjVQ




