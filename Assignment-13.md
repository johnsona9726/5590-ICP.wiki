# ICP 13

Video Link: https://www.youtube.com/watch?v=yUn3Kr2LSZg

## 1. Add one more hidden layer to autoencoder

The added hidden layer:

![image](https://user-images.githubusercontent.com/54555320/116773056-b9ea2900-aa18-11eb-8ba4-9037f64210b4.png)

I created another Dense layer with the same options as the first hidden layer. Instead of feeding it the input image, I fed it the first hidden layer "encoded"

## 2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

The code for the prediction on the test data:

![image](https://user-images.githubusercontent.com/54555320/116773138-3977f800-aa19-11eb-8372-d2390dd66c11.png)

The prediction was done using the autoencoder model. Then I used matplotlib to visualize one of the images from the train data, the test data, and the prediction.

Output for the train data:

![image](https://user-images.githubusercontent.com/54555320/116773174-7e9c2a00-aa19-11eb-9360-8f33de7de688.png)

Output for the test data:

![image](https://user-images.githubusercontent.com/54555320/116773211-bf943e80-aa19-11eb-8bb9-cd78781f825e.png)

Output for the prediction data:

![image](https://user-images.githubusercontent.com/54555320/116773221-d044b480-aa19-11eb-8de1-e000eb5860d0.png)

## 3. Repeat the question 2 on the denoisening autoencoder

For the denoisening autoencoder source code, noise was added to the train and test data before fitting the autoencoder model.

Source code:

![image](https://user-images.githubusercontent.com/54555320/116773254-0aae5180-aa1a-11eb-80e8-5371130699b1.png)

Then, the prediction and visualization was done the same way as question 2, however it was run on the train and test data with the noise added. The model also used 10 epochs instead of 5, since the data it was being trained on had noise added.

Code:

![image](https://user-images.githubusercontent.com/54555320/116773310-5cef7280-aa1a-11eb-9fde-96016c56e055.png)

Output for the train data visualization:

![image](https://user-images.githubusercontent.com/54555320/116773335-7d1f3180-aa1a-11eb-8b7c-204ef8f0c347.png)

Output for the test data visualization:

![image](https://user-images.githubusercontent.com/54555320/116773351-96c07900-aa1a-11eb-87fd-2988ae2bff2c.png)

Output for the prediction visualization:

![image](https://user-images.githubusercontent.com/54555320/116773382-b22b8400-aa1a-11eb-8140-164c824b9325.png)

## 4. plot loss and accuracy using the history object

To plot the loss and accuracy, I created the history variable, and set the metric to be accuracy:

![image](https://user-images.githubusercontent.com/54555320/116773452-0a628600-aa1b-11eb-955a-c1f7aa1ea587.png)

![image](https://user-images.githubusercontent.com/54555320/116773486-164e4800-aa1b-11eb-9cf8-39428a57b5c4.png)

I used matplotlib to plot using the history object:

![image](https://user-images.githubusercontent.com/54555320/116773505-31b95300-aa1b-11eb-90ed-ae9206ae3812.png)

The graphs for the denoising autoencoder model are shown below:

![image](https://user-images.githubusercontent.com/54555320/116773525-4c8bc780-aa1b-11eb-8575-88347fda5f79.png)

![image](https://user-images.githubusercontent.com/54555320/116773539-60cfc480-aa1b-11eb-8214-cc861ed7b2e6.png)

I also plotted the loss and accuracy for the original autoencoder model:

![image](https://user-images.githubusercontent.com/54555320/116773559-85c43780-aa1b-11eb-9e87-911d7c754d37.png)

![image](https://user-images.githubusercontent.com/54555320/116773566-9379bd00-aa1b-11eb-8e4b-a0e325e8066d.png)


