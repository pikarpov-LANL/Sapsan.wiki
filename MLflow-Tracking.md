* [Default MLflow Tracking in Sapsan](#default-mlflow-tracking-in-sapsan)
   * [Structure](#structure)
   * [Tracked Parameters](#tracked-parameters)
* [Adding extra parameters](#adding-extra-parameters)
   * [Before Training](#before-training)
   * [After Training or Evaluation](#after-training-or-evaluation)

## Default MLflow Tracking in Sapsan

### Structure
By default, Sapsan will keep the following structure in MLflow:

- Train 1
   - Evaluate 1
   - Evaluate 2
- Train 2
   - Evaluate 1
   - Evaluate 2

where all evaluation runs are _nested_ under the trained run entry. This way all evaluations are grouped together under the model that was just trained.

Every _Train_ checks for other active runs, terminates them, and starts a new run. At the end of the _Train_ method, the run does not terminate, awaiting _Evaluate_ runs to be nested under it. Thus, _Evaluate_ runs start and end at the end of the method. However, one can still add extra metrics, artifacts and etc by resuming the previously closed run and writing to it, as discussed in the [later section](#after-training-or-evaluation).

### Tracked Parameters

- Everything passed to `ModelConfig()`
   - including new parameters passed to `kwargs`
- All model metrics provided by Catalyst and PyTorch `model.metrics()`
- Model layer initialization
- Model Optimizer settings
- `Model.forward()` function
- Plots
   - Probability Density Function (PDF) plot
   - Cummulative Distribution Function (CDF) plot with Kolmogorov-Smirnov Statistic
   - 2D Spatial Distribution, i.e., slice snapshot
- MSE Error if the target is provided
- Runtime for Training or Evaluation

|Parameter|Train|Evaluate|
|-----|-----|-----|
|Everything passed to `ModelConfig()`| * | * |
|including new parameters passed to `kwargs`|
|All model metrics provided by Catalyst and PyTorch `model.metrics()`|
|Model layer initialization|
|Model Optimizer settings|
|`Model.forward()` function|
|Probability Density Function (PDF) plot|
|Cummulative Distribution Function (CDF) plot with Kolmogorov-Smirnov Statistic|
|2D Spatial Distribution, i.e., slice snapshot|
|MSE Error if the target is provided|
|Runtime for Training or Evaluation|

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

If you want to perform some extra analysis on your predictions and record additional metrics after you have called `Evaluation()`, Sapsan has an interface to do so. To add extra parameters to the most recent _Train_ entry, simply use either the `backend()` interface or standard MLflow interface. However, for _Evaluation_ you will need to resume the appropriate run first, record to it, and later end it.

```python
backend.resume(run_id=evaluation.run_id)
backend.log_metric('run #', 1)
backend.end()
```