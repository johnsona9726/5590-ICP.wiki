# ICP 7
## 1. Change the classifier in the given source code to:
### a.  SVM and see how accuracy changes
### b. Set the tfidf vectorizer parameter to use bigram and see how the accuracy changes
### c. Set tfidf vectorizer argument to use stop_words='english'and see how accuracy changes

The original accuracy score is:

![image](https://user-images.githubusercontent.com/54555320/110417110-9333f580-805a-11eb-8b76-4c3f67a3b377.png)

for b) the accuracy score is:

![image](https://user-images.githubusercontent.com/54555320/110417234-cfffec80-805a-11eb-8acb-7a4d07e69f6e.png)

This was obtained by:

![image](https://user-images.githubusercontent.com/54555320/110423288-68e83500-8066-11eb-8499-5d1da0f4de28.png)

for c) the accuracy score is:

![image](https://user-images.githubusercontent.com/54555320/110417341-08072f80-805b-11eb-8e79-3d03abe82ccc.png)

This was obtained by:

![image](https://user-images.githubusercontent.com/54555320/110423199-40f8d180-8066-11eb-888b-3266a35436bb.png)

## 2. Extract the following web URL (https://en.wikipedia.org/wiki/Google) text using BeautifulSoup and save the result in a file “input.txt”. 
## Apply the following on the “input.txt” file 
### •Tokenization
### •POS
### •Stemming
### •Lemmatization 
### •Trigram
### •Named Entity Recognition

First, create the input file and use BeautifulSoupt to save the url text in the input file:

![image](https://user-images.githubusercontent.com/54555320/110419549-2bcc7480-805f-11eb-9d48-5d16cfe53404.png)

Next, I performed tokenization with the following code:

![image](https://user-images.githubusercontent.com/54555320/110420063-23286e00-8060-11eb-84cf-7c9d0425cba3.png)

Sentence tokenization output:

![image](https://user-images.githubusercontent.com/54555320/110420096-39362e80-8060-11eb-961c-1bdab09516c4.png)

Word tokenization output:

![image](https://user-images.githubusercontent.com/54555320/110420145-579c2a00-8060-11eb-81f6-57583ea1a406.png)

Next, I performed Part of Speech tagging:

![image](https://user-images.githubusercontent.com/54555320/110420439-dee99d80-8060-11eb-9bbe-cb5ae105e700.png)

Output:

![image](https://user-images.githubusercontent.com/54555320/110420494-f7f24e80-8060-11eb-97e4-006b6053c68a.png)

For stemming, I used Lancaster stemming for the example, however, PorterStemmer or Snowball Stemmer could've also been used.

![image](https://user-images.githubusercontent.com/54555320/110420882-eeb5b180-8061-11eb-98a1-1a24669c7f30.png)

To perform lemmatization:

![image](https://user-images.githubusercontent.com/54555320/110421422-18230d00-8063-11eb-873e-b6ef86f3217b.png)

For trigrams, I chose to work with tokenized sentences rather than the text file as a whole, to make the output less confusing. I accomplished this with:

![image](https://user-images.githubusercontent.com/54555320/110422193-7b616f00-8064-11eb-8f9b-ff43890fd318.png)

Lastly, we needed to apply Named Entry Recognition on the file. Again, I chose to work with tokenized sentences rather than the whole file.

![image](https://user-images.githubusercontent.com/54555320/110422546-3427ae00-8065-11eb-9382-8cc73f191f24.png)

Output:

![image](https://user-images.githubusercontent.com/54555320/110422686-72bd6880-8065-11eb-9a6d-9f0672fff083.png)
