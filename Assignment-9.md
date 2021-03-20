# 1. Plot the loss and accuracy for the data using the history object

I plotted the loss and accuracy along the y-axis, with the number of epochs - in this case, 10 - along the x-axis

![image](https://user-images.githubusercontent.com/54555320/111857837-4a095e80-8902-11eb-806a-6e7ce90fe014.png)

The resulting graph was:

![image](https://user-images.githubusercontent.com/54555320/111857869-80df7480-8902-11eb-94d7-e3ad1b59fb0b.png)

# 2. Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image.

I plotted the first image in the test data, at index 0:

![image](https://user-images.githubusercontent.com/54555320/111857891-ae2c2280-8902-11eb-8521-397cef7d4663.png)

![image](https://user-images.githubusercontent.com/54555320/111857903-bf752f00-8902-11eb-9dec-11cf80a54c55.png)

Then I did inferencing on the model, and printed the prediction:

![image](https://user-images.githubusercontent.com/54555320/111857920-e2074800-8902-11eb-8a01-cd4db143a60d.png)

![image](https://user-images.githubusercontent.com/54555320/111857928-efbccd80-8902-11eb-992c-19d2968dbf11.png)

# 3. We had used 2 hidden layers and Relu activation. Try to change the number of hidden layers and the activation to tanh or sigmoid and see what
# happens

The initial network was:

![image](https://user-images.githubusercontent.com/54555320/111857959-2e528800-8903-11eb-9edd-d2184a8e86cd.png)

`Epoch 1/10`
`235/235 [==============================] - 5s 22ms/step - loss: 0.2715 - accuracy: 0.9157 - val_loss: 0.1125 - val_accuracy: 0.9656`
`Epoch 2/10`
`235/235 [==============================] - 5s 21ms/step - loss: 0.0923 - accuracy: 0.9712 - val_loss: 0.0806 - val_accuracy: 0.9737`
`Epoch 3/10`
`235/235 [==============================] - 5s 20ms/step - loss: 0.0581 - accuracy: 0.9822 - val_loss: 0.0790 - val_accuracy: 0.9771`
`Epoch 4/10`
`235/235 [==============================] - 4s 19ms/step - loss: 0.0401 - accuracy: 0.9869 - val_loss: 0.0610 - val_accuracy: 0.9834`
`Epoch 5/10`
`235/235 [==============================] - 5s 20ms/step - loss: 0.0287 - accuracy: 0.9910 - val_loss: 0.0815 - val_accuracy: 0.9790`
`Epoch 6/10`
`235/235 [==============================] - 5s 21ms/step - loss: 0.0222 - accuracy: 0.9933 - val_loss: 0.0785 - val_accuracy: 0.9809`
`Epoch 7/10`
`235/235 [==============================] - 5s 20ms/step - loss: 0.0163 - accuracy: 0.9948 - val_loss: 0.1630 - val_accuracy: 0.9658`
`Epoch 8/10`
`235/235 [==============================] - 5s 20ms/step - loss: 0.0149 - accuracy: 0.9950 - val_loss: 0.0826 - val_accuracy: 0.9821`
`Epoch 9/10`
`235/235 [==============================] - 5s 21ms/step - loss: 0.0113 - accuracy: 0.9967 - val_loss: 0.0923 - val_accuracy: 0.9806`
`Epoch 10/10`
`235/235 [==============================] - 5s 21ms/step - loss: 0.0093 - accuracy: 0.9968 - val_loss: 0.0938 - val_accuracy: 0.9823`
`313/313 [==============================] - 1s 4ms/step - loss: 0.0938 - accuracy: 0.9823`
`Evaluation result on Test Data : Loss = 0.09376554936170578, accuracy = 0.9822999835014343`

I used model.summary() to print a summary to compare to the new network:

![image](https://user-images.githubusercontent.com/54555320/111857996-678af800-8903-11eb-940a-8181484a9de2.png)

Then for the new network, I added another Dense layer and changed the activation to 'sigmoid' 

![image](https://user-images.githubusercontent.com/54555320/111858016-8e492e80-8903-11eb-9124-9550d2a523e9.png)

`Epoch 1/10`
`235/235 [==============================] - 9s 37ms/step - loss: 1.0412 - accuracy: 0.6279 - val_loss: 0.5284 - val_accuracy: 0.8321`
`Epoch 2/10`
`235/235 [==============================] - 8s 36ms/step - loss: 0.4054 - accuracy: 0.8720 - val_loss: 0.3874 - val_accuracy: 0.8791`
`Epoch 3/10`
`235/235 [==============================] - 9s 37ms/step - loss: 0.2748 - accuracy: 0.9152 - val_loss: 0.5150 - val_accuracy: 0.8314`
`Epoch 4/10`
`235/235 [==============================] - 8s 36ms/step - loss: 0.2093 - accuracy: 0.9357 - val_loss: 0.1912 - val_accuracy: 0.9428`
`Epoch 5/10`
`235/235 [==============================] - 9s 36ms/step - loss: 0.1644 - accuracy: 0.9494 - val_loss: 0.1790 - val_accuracy: 0.9444`
`Epoch 6/10`
`235/235 [==============================] - 9s 37ms/step - loss: 0.1345 - accuracy: 0.9595 - val_loss: 0.1522 - val_accuracy: 0.9531`
`Epoch 7/10`
`235/235 [==============================] - 8s 36ms/step - loss: 0.1150 - accuracy: 0.9653 - val_loss: 0.1673 - val_accuracy: 0.9477`
`Epoch 8/10`
`235/235 [==============================] - 9s 36ms/step - loss: 0.0981 - accuracy: 0.9699 - val_loss: 0.1223 - val_accuracy: 0.9641`
`Epoch 9/10`
`235/235 [==============================] - 9s 38ms/step - loss: 0.0853 - accuracy: 0.9740 - val_loss: 0.1194 - val_accuracy: 0.9635`
`Epoch 10/10`
`235/235 [==============================] - 9s 36ms/step - loss: 0.0745 - accuracy: 0.9769 - val_loss: 0.1169 - val_accuracy: 0.9658`
`313/313 [==============================] - 1s 4ms/step - loss: 0.1169 - accuracy: 0.9658`
`Evaluation result on Test Data : Loss = 0.1169363260269165, accuracy = 0.9657999873161316`

This network had the following model summary:

![image](https://user-images.githubusercontent.com/54555320/111858030-bafd4600-8903-11eb-90ff-9da683b20753.png)

# 4. Run the same code without scaling the images and check the performance

I took out the portion of code that performed data scaling, and this resulted in a higher loss and lower accuracy, which is to be expected:

![image](https://user-images.githubusercontent.com/54555320/111858064-fdbf1e00-8903-11eb-8785-dd6b4457ec88.png)

Video Link: https://www.youtube.com/watch?v=PmRHIsOGc0M
