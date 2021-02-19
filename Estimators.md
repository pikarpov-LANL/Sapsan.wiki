## Convolution Neural Network

The network is based around [Conv3d](https://pytorch.org/docs/stable/generated/torch.nn.Conv3d.html) and [MaxPool3d](https://pytorch.org/docs/stable/generated/torch.nn.MaxPool3d.html#maxpool3d) layers, reducing the spatial dimensions down to 1 by increasing the number of _features_. In order to do that, the network iterates over the following NN block:

```[shell script]
def nn_block():
  torch.nn.Conv3d(D_in, D_in*2, kernel_size=2, stride=2, padding=1)
  torch.nn.MaxPool3d(kernel_size=2, padding=1)
```
where _D_in_ is the input dimension.

As final layers, [ReLU](https://pytorch.org/docs/stable/generated/torch.nn.ReLU.html) activation function is used and the data is [linearized](https://pytorch.org/docs/stable/generated/torch.nn.Linear.html). An example model graph for the input data with the spatial dimensions of [128, 128, 128] is provided below.

## Kernal Ridge Regression

We have included one of the classic regression-based methods used in machine learning - [Kernal Ridge Regression](https://scikit-learn.org/stable/modules/generated/sklearn.kernel_ridge.KernelRidge.html). The model has two hyperparameters to be tuned: &alpha; and &sigma;
