Sapsan makes it easy to get started on designing your own ML model layer-by-layer.

## Command-line Interface (CLI)
The easiest would be to start by:

```shell script
sapsan create my_custom
```

This will create the full structure for your project, including everything contained in Sapsan, but in a template form. You don't have to edit everything, but instead only focus on the new modules (models) that you would like to use for your custom project. Thus, let's focus on the model (estimator) design itself. You will find the template for it in

```shell script
my_custom/my_custom/estimator/estimator.py
```

The template is structured to utilize a custom backend `sapsan.lib.estimator.cnn.pytorch_estimator`, hence it revolves around using PyTorch. In the template, you will define the layers your want to use, the order in which they should be executed, and a few custom model parameters (Optimizer, Loss Function, Scheduler). Since we are talking about PyTorch, refer to its [API to define your layers](https://pytorch.org/docs/stable/nn.html).