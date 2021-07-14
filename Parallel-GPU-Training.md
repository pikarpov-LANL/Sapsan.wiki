Sapsan relies on Catalyst to implement [Distributed Data Parallel (DDP)](https://pytorch.org/docs/stable/generated/torch.nn.parallel.DistributedDataParallel.html). You can specify `ddp=True` in `ModelConfig`, which in turn will set `ddp=True` parameter for the Catalyst [runner.train()](https://github.com/pikarpov-LANL/Sapsan/blob/master/sapsan/examples/cnn_example.ipynb). Let's take a look at how it could be done by adjusting [cnn_example](https://github.com/pikarpov-LANL/Sapsan/blob/master/sapsan/examples/cnn_example.ipynb):

```python
estimator = CNN3dJHTDB(
    config=CNN3dJHTDBConfig(n_epochs=5, patience=10, min_delta=1e-5, ddp=True)
)
```

**DDP is not supported on Jupyter Notebooks! You will have to prepare a script.**

Thus, it is advised to start off developing and testing your model on a single CPU or GPU in a jupyter notebook, then downloading it as a python script to run on multiple GPUs locally or on HPC. In addition, you will have to add the following statement to the beginning of your script in order for torch.multiprocessing to work correctly:

```python
if __name__ == '__main__':
```

Even though Training will be performed on the GPUs, evaluation will be done on the CPU.

For more information and further customization of your parallel setup, see [DDP Tutorial from Catalyst](https://catalyst-team.github.io/catalyst/tutorials/ddp.html). The runner itself can be found in [pytorch_estimator.py](https://github.com/pikarpov-LANL/Sapsan/blob/master/sapsan/lib/estimator/pytorch_estimator.py).

```python
self.runner = SupervisedRunner()

self.runner.train(model=model,
                  criterion=self.loss_func,
                  optimizer=self.optimizer,
                  scheduler=self.scheduler,
                  loaders=loaders,
                  logdir=self.config.logdir,
                  num_epochs=self.config.n_epochs,
                  callbacks=[EarlyStoppingCallback(patience=self.config.patience,
                                                   min_delta=self.config.min_delta,
                                                   loader_key=self.loader_key,
                                                   metric_key=self.metric_key,
                                                   minimize=True),
                            SchedulerCallback(loader_key=self.loader_key,
                                              metric_key=self.metric_key,),
                            SkipCheckpointCallback(logdir=self.config.logdir)
                            ],
                  verbose=False,
                  check=False,
                  ddp=self.ddp
                  )
```