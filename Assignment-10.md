# In class programming 
## 1. In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be ## corrected to be able to get the code run
The three mistakes were the ones that were highlighted in the slides from class. First, the input dimension needed to be defined; Here, the input dimension is equal to 2000. Next, the number of neurons for the last layer should be equal to the number of columns. It should be changed from five to three. Lastly, the activation function for the last layer should be changed from 'sigmoid' to 'softmax', because that is the correct function to use with 'sparse_categorical_crossentropy'. This is the code after all of these corrections have been made:

![image](https://user-images.githubusercontent.com/54555320/114486917-49e44200-9bd4-11eb-82ce-7f3af0df742f.png)

Output:

![image](https://user-images.githubusercontent.com/54555320/114487051-89129300-9bd4-11eb-88d4-0f60858d376d.png)

## 2. Add embedding layer to the model, did you experience any improvement?
I followed the instructions we learned in class to add the embedding layer. First I prepared the data for embedding by finding input_dim, output_dim, and input_length. Then I added the embedding layer after the Sequential model was created, and did model.add(Flatten()) after the embedding layer. 

Code:

![image](https://user-images.githubusercontent.com/54555320/114487298-f9b9af80-9bd4-11eb-97b3-874407ca1c43.png)

Output: 

![image](https://user-images.githubusercontent.com/54555320/114488009-2f12cd00-9bd6-11eb-9df6-d280ed046582.png)

The loss and accuracy for the model with the embedding layer was: loss: 0.5225 - acc: 0.7964 - val_loss: 1.0215 - val_acc: 0.4922
The loss and accuracy for the model without the embedding layer was: loss: 0.2963 - acc: 0.9295 - val_loss: 1.0540 - val_acc: 0.5094

The accuracy was better before the embedding layer was added.

## 3.Apply the code on 20_newsgroup data set we worked in the previous classes
To apply the source code to the 20_newsgroup dataset, I first imported the dataset

`from sklearn.datasets import fetch_20newsgroups`
`newsgroups_train = fetch_20newsgroups(subset='train', shuffle=True,)`

Some of the source code had to be modified to work with this dataset. I changed the number of neurons in the last layer to be 20 to match the columns for this data, and the max_review_len was updated.

Code:

![image](https://user-images.githubusercontent.com/54555320/114490359-52d81200-9bda-11eb-969c-b84087e02691.png)

![image](https://user-images.githubusercontent.com/54555320/114491128-a8f98500-9bdb-11eb-99a9-86225dd3d082.png)

Output:

![image](https://user-images.githubusercontent.com/54555320/114491191-cd556180-9bdb-11eb-976c-3317094343bb.png)

## **Bonus question 1. Plot the loss and accuracy using history object 2. Predict over one sample of data and check what will be the prediction for that

I plotted the loss and accuracy in separate graphs, and then I predicted the X_test sample. I did this for each of the 3 questions above.

Code:

![image](https://user-images.githubusercontent.com/54555320/114491695-a21f4200-9bdc-11eb-8588-af494a18f0ef.png)

Prediction output: 

![image](https://user-images.githubusercontent.com/54555320/114491580-7439fd80-9bdc-11eb-993e-551d7a6fcb34.png)

Graphs:

![image](https://user-images.githubusercontent.com/54555320/114491768-ca0ea580-9bdc-11eb-8414-89a2171b83cf.png)

![image](https://user-images.githubusercontent.com/54555320/114491786-d7c42b00-9bdc-11eb-8c90-2a24ff380d81.png)
