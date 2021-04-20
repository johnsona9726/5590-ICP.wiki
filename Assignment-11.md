# ICP 11

## 1. Follow the instruction below and then report how the performance changed

• Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

• Dropout layer at 20%.•Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

• Max Pool layer with size 2×2.

• Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

• Dropout layer at 20%.

• Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

• Max Pool layer with size 2×2.

• Convolutional layer, 128feature maps with a size of 3×3 and a rectifier activation function.

• Dropout layer at 20%.

• Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.

• Max Pool layer with size 2×2.

• Flatten layer.

• Dropout layer at 20%.

• Fully connected layer with 1024 units and a rectifier activation function.

• Dropout layer at 20%.

• Fully connected layer with 512units and a rectifier activation function.

• Dropout layer at 20%.

• Fully connected output layer with 10 units and a Softmax activation function


I first ran the original source code, which had the following layers:

![image](https://user-images.githubusercontent.com/54555320/115330390-8c1ffd00-a159-11eb-8a73-88ff567ac4bb.png)

This CNN had 15 epochs, and was trained on the cifar-10 dataset, which I modified by converting the categorical data to numerical data and normalizing, so the dataset would work with our model.

After the 15 epochs completed, it had an accuracy of 66.79%. This accuracy could've been improved with more epochs, but I kept it at 15 due to the extensive time the program was taking to run through each of the epochs. 

![image](https://user-images.githubusercontent.com/54555320/115330484-bffb2280-a159-11eb-9c94-e78d8e4f6882.png)

Next, I modified the code by adding further convolutional layers, pool layers, and dropout layers as specified in the instructions above. The CNN source code now looked like:

![image](https://user-images.githubusercontent.com/54555320/115330607-0c466280-a15a-11eb-9c3a-71037c7730b0.png)

I again trained the network on the modified cifar-10 dataset, and used 15 epochs. The accuracy changed to 73.36%, which was a pretty significant improvement from the original model's accuracy. The output is shown below:

![image](https://user-images.githubusercontent.com/54555320/115330873-7f4fd900-a15a-11eb-850a-4fb6c08779db.png)

Adding the additional layers improved performance and made for a more accurate model, when tested on the same dataset with the same number of epochs. 

## 2. Predict the first 4 images of the test data using the above model. Then, compare with the actual label for those 4 images to check whether or not the model has predicted correctly.

I used the second model to apply predictions to, since it performed better in regards to accuracy. I first created a predications variable using the .predictions method on our CNN model to pull the model's guess for each image after running through the 15 epochs. Then I got a list of the labels from the cifar-10 website, since the labels were transformed to numerical data. The cifar-10 website provided the following list of labels which corresponded to the dataset used in this program:

`labels = ["airplane", "automobile", "bird", "cat", "deer", "dog", "frog", "horse", "ship", "truck"]`

Then I used a for-loop to print out both the prediction, and the corresponding label, for each of the first 4 test images in the dataset. The source code is shown below:

![image](https://user-images.githubusercontent.com/54555320/115331320-55e37d00-a15b-11eb-9971-26ad3e2c4523.png)

The model was able to correctly predict three out of the four images that were checked, only mistaking the last image of an automobile for an image of an airplane.

Output:

![image](https://user-images.githubusercontent.com/54555320/115331457-8aefcf80-a15b-11eb-84ec-4c35ffa631a7.png)

3.Visualize Loss and Accuracy using the history object

I again used the second, more accurate model for this question. I plotted the accuracy and loss in two separate graphs, using the matplotlib.pyplot library and the history object. I set the history object to be:

![image](https://user-images.githubusercontent.com/54555320/115331683-f5a10b00-a15b-11eb-929b-8b549ca65661.png)

I used this to plot the accuracy and validation accuracy, as well as the loss and validation loss. The source code for this is shown below: 

![image](https://user-images.githubusercontent.com/54555320/115331765-27b26d00-a15c-11eb-883d-968c5eb6b446.png)

The accuracy graph:

![image](https://user-images.githubusercontent.com/54555320/115331796-3a2ca680-a15c-11eb-94b8-dc4ffee6bf1f.png)

And the loss graph:

![image](https://user-images.githubusercontent.com/54555320/115331844-4c0e4980-a15c-11eb-8c69-4732d745c4a6.png)

