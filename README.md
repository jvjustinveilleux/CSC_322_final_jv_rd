Welcome to our project README for the Million Song Dataset. We will go over each cell, the components within them, and what they were used for. This is in reference to 'final-3-2.ipynb' as the original file (final.ipynb) got corrupted or something like that and can no longer be opened. Thank goodness for backups.

Please open final-3-2.ipynb

The first and second cells (the second one is one line long) are the sections in order to convert the downloaded data into a csv file for easier access on our end. I’m sure we could have learned how to navigate the stash of folders, but we thought this was way easier. Running this cell does the following:

- Establishes the directory where the original dataset sits
- Takes that and recursively searches through it for H5 files, which are associated with    the song metadata
- Then, a for loop is used in order to group the data into metadata and analysis
- These are then used in order to create the csv columns, by locating the associated data in the subset and assign it to a column.
    - For instance: "time_signature": analysis["time_signature"] grabs each and every time signature of a song and adds it to that column
- Once the above is complete, it is added to a dataframe variable called df.
- Lastly, a csv file is created with that one line in the second cell

You should not have to run this more than once, as we only needed to initially in order to get everything working

The third cell reestablishes df as the csv itself, calling this process complete.


------Experiment 1------

This cell, along with the next one for plotting, are associated with the knn major/minor song key predictor. The first cell contains/does the following:

- establishes the feature columns for the inputs. These 5 columns are used in X
- The mode (major and minor) are used in Y
- From here they are split in the standard 80/20 train/test split, and straified on Y.
- the next chunk is an sklearn dummy classifier, which is used in order to establish a baseline accuracy, which turned out to be 0.500
- The netx large chunk is the actual testing. We test with euclidean and manhattan distance just like in class, and we use multiple values of k to see what happens as it grows.
    - we use k = [1, 3, 5, 11, 21, 35, 51, 75, 101]
- The loop does a standard knn model test, where the output is our accuracy score as well as our ROC-AUC score
- The output of the cell itself is the baseline accuracy, as well as the results in a 4 column printing scheme
    - k
    - distance metric
    - accuracy
    - ROC-AUC

The next cell is purely for plotting. 

- Plot 1 is really two plots, one of which is the relationship between balanced accuracy and the number of neighbors. The other is the Area under curve vs the number of neighbors. You can see that there is a slight overfitting issue where k is a really low number, and that there is dipping/smoothing respectively when k gets to a higher number. The sweet spot is right in the middle, when k is ~50 - ~70. Euclidean distance is represented in blue, while manhattan is represnted in orange.

- Plot 2 represents the distribution between major and minor tracks, specifically among keys such as A,B,C,etc. Major keys are represented in the orange bars, while minor keys are represented in the blue bars. You can see spikes from both modes on specific keys, such as C and G spiking majorly, and E and B spiking minorly. 


------Experiment 2------

The cells under this tab are meant for the kmeans clustering experiment.
The first cell does the following:

-Selects the feature columns
-Scales the features using a standard scaler
-Selects the number of clusters
-Fits the data to the model
-Clusters the data
-returns the means of each feature in the cluster, as well as how many songs are in each cluster
-The output of the cell should be a table of each cluster, the amount of songs in the cluster, and the means for tempo, duration, and loudness. The clusters are represented by numbers 0 through 4. 


The next cell consists of two plots

Plot 1: The plot for the means described in the table. Each cluster should have three bars each, describing the average tempo, loudness, and duration. Tempo is blue, loudness is orange, and duration is green. the closer the bars are to zero, the closer they are to the average. Bars that appear below the 0 line are below average, and above the 0 line are above average. 

Plot 2: The clustering graph for the k-means. There should be 5 clusters. This is the graph after being compressed by PCA. You can see each cluster and its centroid with its corresponding colors. The clusters are represented by numbers 0 through 4. 

------Extra Experiment------

The extra experiment is a random forest to see how it would predict the mode (major/minor) based off of other features. This experiment went unused in the presentation. The cell does the following:

-Selects the features columns
-Performs a standard 80/20 train test split on the data
-Uses a dummy to create a baseline accuracy for comparison
-Fits the data to a random forest classifier and makes a prediction
-prints the accuracy and a small confusion matrix

due to the experiment going unused, there isn't an extensive graph or confusion matrix created for it. 


