## Default MLflow Structure in Sapsan


## Adding extra parameters
### Before Training

In order to add a `new_parameter` to be tracked with [MLflow](https://www.mlflow.org/docs/latest/index.html) per your run, simply pass it to config as such: `ModelConfig(new_parameter=value)`. 

Since it will be initialized under `ModelConfig().kwargs['new_parameter']`, the parameter name can be anything. You will see it in MLflow recorded as `model - new_parameter`.

Internally, everything in `ModelConfig().parameters` gets recorded to MLflow. By default, all `ModelConfig()` variables, including `kwargs` are passed to it. Here is the implementation from the [CNN3d estimator](https://github.com/pikarpov-LANL/Sapsan/blob/master/sapsan/lib/estimator/cnn/spacial_3d_encoder.py).

```python
class CNN3dConfig(EstimatorConfig):
    def __init__(self,
                 n_epochs: int = 1,
                 patience: int = 10,
                 min_delta: float = 1e-5,
                 logdir: str = "./logs/",
                 lr: float = 1e-3,
                 min_lr = None,
                 *args, **kwargs):
        self.n_epochs = n_epochs
        self.logdir = logdir
        self.patience = patience
        self.min_delta = min_delta
        self.lr = lr
        if min_lr==None: self.min_lr = lr*1e-2
        else: self.min_lr = min_lr
        self.kwargs = kwargs
        
        #everything in self.parameters will get recorded by MLflow
        #by default, all 'self' variables will get recorded
        self.parameters = {f'model - {k}': v for k, v in self.__dict__.items() if k != 'kwargs'}
        if bool(self.kwargs): self.parameters.update({f'model - {k}': v for k, v in self.kwargs.items()})
```

Note: MLflow doesn't like labels that contain `/` symbol. Please avoid or you might encounter an error.

### After Training or Evaluation

If you want to perform some extra analysis on your predictions and record additional metrics after you have called `Evaluation()`, Sapsan has an interface to do so. By default