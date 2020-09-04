Video Link - https://youtu.be/oEt2EQdvRpY

# SETUP

#
I downloaded the input file **icp2.txt**, uploaded the data to my google drive, and mounted my google drive so that I would have access to the txt file in my Colab Notebook **Code_ICP2.ipynb**. Here is the code for the Google Drive mounting:
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-2-boroshs/blob/master/Documentation/setup.png)

<br/><br/>

#
I installed and imported dependencies in order to be able to use Spark and initiated a SparkSession and SparkContext. Here is the code:
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-2-boroshs/blob/master/Documentation/setup2.png)

***

# FORMATTING

#
In the Colab notebook, I changed the input **icp2.txt** file so that doing the subsequent task would be easier, creating a new file **icp2_formatted.txt**. Here is the code:
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-2-boroshs/blob/master/Documentation/format.png)

<br/><br/>

#
Here is a snapshot of **icp2_formatted.txt**, the result of the code:
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-2-boroshs/blob/master/Documentation/format2.png)

***

# SPARK TASK

#
In the Colab notebook, I used **icp2_formatted.txt** as the input. Using textFile(), I created a RDD **txt** and did a groupBy() operation on it to group the words in **txt** by their first letter. I formatted and wrote this to the output file **output.txt**. Here is the code:
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-2-boroshs/blob/master/Documentation/task.png)

<br/><br/>

#
Here is part of resulting **output.txt**:
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-2-boroshs/blob/master/Documentation/task2.png)

***

# SUBMISSION

#
I cloned the repo https://github.com/UMKC-APL-BigDataAnalytics/icp-2-boroshs to my local computer. I added **Code_ICP2.ipynb**, **icp2_formatted.txt**, and **output.txt** to the **/Submission_Folder**. I added the **/Documentation** folder and put the screenshots into it. I added/committed/pushed the changes on my local computer to the remote repo. Here is the directory on my local machine, which matches the remote repo:
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-2-boroshs/blob/master/Documentation/directory.png)
