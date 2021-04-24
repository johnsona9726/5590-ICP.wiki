# ICP 12

Video link: https://www.youtube.com/watch?v=PjEUuvjxeIg

## 1. Save the model and use the saved model to predict on new text data 

I ran the source code given in class, and then followed the instructions to save the model and reload and run it on the new text data. 

Source code:

![image](https://user-images.githubusercontent.com/54555320/115969693-d3b0db00-a503-11eb-9fc0-6b663d55c9a3.png)

I used the example text given in the document:  “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”

The output for the new text sentiment analysis was:

![image](https://user-images.githubusercontent.com/54555320/115970111-0d82e100-a506-11eb-8ba8-ad634caafc37.png)

## 2. Apply GridSearchCV on the source code provided in the class

Next I applied the GridSearchCV on the same source code, to determine which combination of batch size and epochs worked best. I used the same 'Sentiment.csv' data set from the source code in class. The data set was prepared the same way, and then the model was created using the 'KerasClassifier' wrapper class. Batch sizes of 10, 20, and 40 were tested, along with epochs of 1, 2, and 3. Then GridSearchCV was applied to run through the different options, and finally the best score and parameters were printed out once the search was done.

Source code:

![image](https://user-images.githubusercontent.com/54555320/115969957-2e970200-a505-11eb-8832-730521a82ebf.png)

The GridSearchCV determined that the best score resulted from 2 epochs and a batch size of 40. 

Output:

![image](https://user-images.githubusercontent.com/54555320/115969967-440c2c00-a505-11eb-837c-b83675c95c43.png)

## 3. Apply the code on spam data set available in the source code (text classification on the spam.csv data set)

This problem used mostly the same source code as the first question, however it worked with the 'spam.csv' data set instead of the 'Sentiment.csv' data set. Therefore, some modifications had to be made to make sure the model would work with the new data. I had to change some of the code for the data preparation segment, for example using only the relevant 'v1' and 'v2' columns, and tokenizing the values in the 'v2' column. All of the changes made to the source code are shown below:

![image](https://user-images.githubusercontent.com/54555320/115970074-ca287280-a505-11eb-9c18-f7e08c25318a.png)

I also needed to change the dense layer to match the size of this data:

![image](https://user-images.githubusercontent.com/54555320/115970089-e7f5d780-a505-11eb-9369-4977cc0af432.png)

The output for this question was:

![image](https://user-images.githubusercontent.com/54555320/115970102-fe039800-a505-11eb-80ba-dc9059826d0b.png)

