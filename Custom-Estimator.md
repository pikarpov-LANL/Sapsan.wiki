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

## Estimator Template

Every estimator consists of 3 classes:
1. AlgorithmNameModel
   * define your ML layers
   * forward function (layer order)
2. AlgorithmNameConfig
   * set parameters (e.g. number of epochs) - usually set through a high-level interface (e.g. a [jupyter notebook](https://github.com/pikarpov-LANL/Sapsan/blob/master/sapsan/examples/cnn_example.ipynb))
   * add custom parameters to be tracked by MLflow
3. AlgorithmName
   * Set the [Optimizer](https://pytorch.org/docs/stable/optim.html)
   * Set the [Loss Functions](https://pytorch.org/docs/stable/nn.html#loss-functions)
   * Set the [Scheduler](https://pytorch.org/docs/stable/optim.html#how-to-adjust-learning-rate)
   * Set the Model (based on AlgorithmNameModel & AlgorithmNameConfig)

```python
"""
Estimator Template
Please replace everything between triple quotes to create your custom estimator.
"""
import json
import numpy as np
import torch
from sapsan.core.models import EstimatorConfig
from sapsan.lib.estimator.cnn.pytorch_estimator import TorchEstimator
from sapsan.utils.naming_conventions import get_original_param_names

class """AlgorithmNameModel"""(torch.nn.Module):
    # input channels, output channels
    def __init__(self):
        super("""AlgorithmNameModel""", self).__init__()
        
        # define your layers
        """
        self.layer_1 = torch.nn.Linear(4, 8)
        self.layer_2 = torch.nn.Linear(8, 16)
        """
    def forward(self, x): 
        # set the layer order here
        
        """
        l1 = self.layer_1(x)
        output = self.layer_2(l1)
        """
        return output
    
    
class """AlgorithmNameConfig"""(EstimatorConfig):
    
    # set defaults per your liking, add more parameters
    def __init__(self,
                 n_epochs: int = 1,
                 batch_dim: int = 64,
                 patience: int = 10,
                 min_delta: float = 1e-5, 
                 logdir: str = "./logs/",
                 *args, **kwargs):
        self.n_epochs = n_epochs
        self.batch_dim = batch_dim
        self.logdir = logdir
        self.patience = patience
        self.min_delta = min_delta
        
        #a few custom names for parameters to record in mlflow
        self.parameters = {{
                        "model - n_epochs": self.n_epochs,
                        "model - min_delta": self.min_delta,
                        "model - patience": self.patience,
                    }}
    @classmethod
    def load(cls, path: str):
        with open(path, 'r') as f:
            cfg = json.load(f)
            cfg = get_original_param_names(cfg)
            return cls(**cfg)
    def to_dict(self):
        return self.parameters    
    
    
class """AlgorithmName"""(TorchEstimator):
    def __init__(self, config = """AlgorithmNameConfig"""(), 
                       model = """AlgorithmNameModel"""()):
        super().__init__(config, model)
        self.config = config
        
    def train(self, loaders):
        #uncomment if you need dataloader shapes for model input
        #x_shape, y_shape = get_shape(loaders)
        
        model = """AlgorithmNameModel"""()
        optimizer = """ optimizer """
        loss_func = """ loss finctions """
        scheduler = """ scheduler """
        
        model = self.torch_train(loaders, model, 
                                 optimizer, loss_func, scheduler, self.config)
                
        return model

```