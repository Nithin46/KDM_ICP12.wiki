### A. Description About the ICP:
This ICP is all about the implementation of the basic LSTM (Long Short-Term Memory network) model for time series data.

### B. Objective:
The main objective of this assignment is to implement an LSTM model with a time series dataset and find the accuracy of it & predict the future information based on the present data.

### C. Design Implementation:
First, I'm importing all the required libraries to build the model.

![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/1.png)

For this task, I have considered the Airline passengers series data.
**Prediction:** using the number of passengers (in units of thousands) this month, what is the number of passengers next month?

![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/2.png)

The below plot shows the data of the number of passengers w.r.to the time.
  
![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/3.png)

LSTMs are sensitive to the scale of the input data, specifically when the sigmoid (default) or tanh activation functions are used. It can be a good practice to rescale the data to the range of 0-to-1, also called normalizing. We can easily normalize the dataset using the MinMaxScaler preprocessing class from the scikit-learn library.

![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/4.png)

In the next step, I am dividing the whole data into 2 parts i.e Training and Testing data.

![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/5.png)

We can write a simple function to convert our single column of data into a two-column dataset: the first column containing this month’s (t) passenger count and the second column containing next month’s (t+1) passenger count, to be predicted.

![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/6.png)
![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/7.png)

Now, Build a simple LSTM model on training data. The LSTM architecture here consists of:

* One input layer.
* Two LSTM layer of 4 blocks.
* Dropout values
* One Dense layer to produce a single output.
* Use MSE as loss function

![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/8.png)

Summary() function will give the information about the model.

![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/9.png)

![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/10.png)
----

![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/11.png)

![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/12.png)
![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/13.png)
![](https://github.com/Nithin46/KDM_ICP12/blob/main/Documents/14.png)

### D. Video Link: https://youtu.be/CnP9Dlqgykc

### E. Conclusion:
**i. What you have learned from the ICP** - In this ICP, I have learned how to build a basic LMTS model and finding the Accuracy of the model & predicting the future data.

**ii. What challenges you have faced** - I have not faced any major challenges while doing the assignment.