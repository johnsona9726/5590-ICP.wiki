# ICP 8
## For the use case in class, add more Dense layers to the existing code and check how the accuracy changes.
The accuracy for 1 hidden layer and one output layer was:

![image](https://user-images.githubusercontent.com/54555320/111020086-f68a9400-8388-11eb-9231-f452fcab8310.png)

I added more Dense layers:

![image](https://user-images.githubusercontent.com/54555320/111020114-14f08f80-8389-11eb-855a-56352fb2dc1a.png)

This resulted in the following accuracy:

![image](https://user-images.githubusercontent.com/54555320/111020128-2afe5000-8389-11eb-8ea4-653c823f0baf.png)

## 2.	Change the data source to Breast Cancer dataset * available in the source code folder and make required changes. Report accuracy of the model.
In the Breast Cancer dataset, the diagnosis attribute has categorical data, so first, I used LabelEncoder to transform this data to numerical, and then I did test_train_split:

![image](https://user-images.githubusercontent.com/54555320/111020745-b11c9580-838d-11eb-8775-a1cfa910aaa2.png)

I also needed to change the input_dim variable to be 30 when creating the model, since this dataset has more columns than the diabetes dataset from question 1:

![image](https://user-images.githubusercontent.com/54555320/111020772-db6e5300-838d-11eb-9081-cb200d657ccf.png)

For this dataset, I got the accuracy:

![image](https://user-images.githubusercontent.com/54555320/111020796-0062c600-838e-11eb-8964-8dd19a7a56eb.png)

## 3.	Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below).
`` from sklearn.preprocessing import StandardScaler

`` sc = StandardScaler()

I achieved this by adding the following code before creating the model:

![image](https://user-images.githubusercontent.com/54555320/111020949-ec6b9400-838e-11eb-98a0-07ef2d7bb5cc.png)

And the accuracy changed to:

![image](https://user-images.githubusercontent.com/54555320/111020968-01e0be00-838f-11eb-9e3b-401fe6d10054.png)

Video link: https://www.youtube.com/watch?v=YknskvzlFH0