Video Link - https://youtu.be/0wRmNU2mFek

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

![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/3.png)

<br/><br/>

#
I used a pretrained POS tagger that would identify which POS a token from _clean_words_ matched. I used a function _get_wordnet_pos_ to translate the pos from the tagger's form to the wordnet form used by the lemmatizer (which is from a resource linked in the code comments). Looping through _clean_words_ and using a lambda function, I lemmatized every word in each tweet to get the _lem_words_ array using the POS tag from _pos_tag_ function. In the example output shown, you can see that 'drags' has been changed to 'drag' and 'kids' to 'kid' from _clean_words_ to _lem_words_. I briefly struggled again with the input to the _pos_tag_ function because it was unfamiliar and how to handle the output in order to just get the POS value.
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/3.1.png)

<br/><br/>

#
I used the _TfidfVectorizer_ function to create a numerical, vector form that would be associated with the featurized text data using frequency/inverse-frequency info for each token. I ran into a problem again with how to input data into the unfamiliar function, but I found a resource online that showed me what adaptation I would have to make. When I used the _TfidfVectorizer_ function, I also added limitations such as: the features should be limited to the top 2750 most frequent tokens. These tokens/words should occur in at least 70% of the documents and in at least 5 documents in order to be considered a feature. The variable _features_nd_ is used in the modeling part below.
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/3.2.png)

<br/><br/>

#
I produced a word cloud with the list of tokens produced from the lemmatization step, _lem_words_. I joined the tokens for each tweet into one space-delimited string. Then I took each string for a tweet and joined then again to produce one string to use in the Word cloud function below.
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/3.3.png)

<br/><br/>

#
The code for the word cloud is taken almost entirely from the demo except for the text input. I thought this function was the most fun because the mask could be changed to another image to produce a different shape of cloud. Also, I noted that the presentation of words on the word cloud seemed to imply that most of the tweets were positive, which could be confirmed by doing an analysis and bar graph/pie chart visualization of the original input dataframe, _Data_.
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/3.4.png)

***

# PART4: TRAINING AND EVALUATION OF CLASSIFIER

#
I split the training and testing data randomly into a group that comprised 80% and 20% of the tweets from the csv respectively. There are 25569 tweets and their labels that the model is trained on. There are 6393 tweets and their labels that the model is tested against.
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/4.png)

<br/><br/>

#
I built a multinomial Naive Bayes classifier using my _features_nd_ numerical representation of processed text data. I trained the model on the 80% of tweets decided above. Various accuracy values of the model are listed, but, most importantly, the classifier labelled the tweets correctly ~96% of the time.
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/4.2.png)

<br/><br/>

#
I created a bar graph to represent the number that the classifier managed to label correctly vs incorrectly.
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/5.png)

***

# SUBMISSION

#
I added the screenshots to the Documentation folder of my remote clone of the github repo. I added my python notebook to the Submission_Folder. I added, committed, and pushed my changes. Here is an image of my remote repo's directory.
#
![](https://github.com/UMKC-APL-BigDataAnalytics/icp-3-boroshs/blob/master/Documentation/directory.png)