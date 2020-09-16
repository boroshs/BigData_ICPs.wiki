Video Link - https://youtu.be/

***

# PART1: THE INPUT DATA

#
In the Colab notebook, I read the csv file, which has tweets and a positive/0 or negative/1 label, into a dataframe, _Data_.
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/1.png)

***

# PART2: DATA CLEANING & PREPROCESSING

#
In the Colab notebook, I first extracted the tweets column from Data as _text_ and made its data type string.
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/2.png)

<br/><br/>

#
I then used lambda functions and loops to 1) remove the punctuation in each tweet using regex to produce _no_punc_ list and 2) tokenized each tweet and removed the stop words to produce _clean_words_ list. I had difficulty figuring out input for _word_tokenize_ function due to syntax errors that I made because I was unfamiliar with it. I thought it was great that _word_tokenize_ removed the whitespace/double-spacing that remained after I removed punctuation with regex. In the future, I will look into using a function from nltk to do data cleaning instead of regex.
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/2.2.png)

***

# PART3: FEATURE ENGINEERING

#
In
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/3.png)

<br/><br/>

#
In
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/3.1.png)

<br/><br/>

#
In
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/3.2.png)

<br/><br/>

#
In
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/3.3.png)

<br/><br/>

#
In
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/3.4.png)

***

# PART4: TRAINING AND EVALUATION OF CLASSIFIER

#
In
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/4.png)

<br/><br/>

#
In
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/4.2.png)

<br/><br/>

#
In
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/5.png)

***

# SUBMISSION

#
In
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/directory.png)