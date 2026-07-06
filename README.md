# CCN-from-scrtach-using-Numpy
A Convolutional Neural Netowork built from scratch created using only Numpy. Tested on the Digits and MNIST(partally) datasets. Although is not optimized for high performance, as it lacks im2col,  it exemplifies the basis of CNNs.

This project was built to learn the basis of CNN without using frameworks such as PyTorch or TensorFlow.

## Features
The implentation features:

- Convolutional layer (Conv2D)
- ReLU activation
- Max Pooling
- Flatten layer
- Dense layer
- Softmax activation
- Cross Entropy Loss
- Forward propagation
- Backpropagation
- Mini-batch Gradient Descent

## Training and test

There are two datasets, Digits and MNIST. MNIST is a much larger dataset and because of the lack of optimization techniques, such as im2col, the network is only trained with 100 images. As Digits is smaller, it is train and tested using the entire dataset.



