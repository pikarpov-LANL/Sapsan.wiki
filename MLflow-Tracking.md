In order to add a new variable to be tracked with [MLflow](https://www.mlflow.org/docs/latest/index.html) per your run, add said variable as a parameter in the ModelConfig. Let's take the example form the [CNN3d estimator](https://github.com/pikarpov-LANL/Sapsan/blob/master/sapsan/lib/estimator/cnn/spacial_3d_encoder.py). There, find the `class CNN3dConfig()`, and its `self.parameters` dictionary. Feel free to add anything you would like to be recorded by mlflow as a new entry in the dictionary.

```python
class CNN3dConfig(EstimatorConfig):
    def __init__(self,
                 n_epochs: int = 1,
                 patience: int = 10,
                 min_delta: float = 1e-5, 
                 logdir: str = "./logs/",
                 *args, **kwargs):
        self.n_epochs = n_epochs
        self.logdir = logdir
        self.patience = patience
        self.min_delta = min_delta
        self.kwargs = kwargs
        self.parameters = {
                        "model - n_epochs": self.n_epochs,
                        "model - min_delta": self.min_delta,
                        "model - patience": self.patience,
                    }
```

Note: MLflow doesn't like labels that contain `/` symbol. Please avoid or you will encounter an error.