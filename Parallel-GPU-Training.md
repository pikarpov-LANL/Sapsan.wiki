Sapsan relies on Catalyst to implement [Distributed Data Parallel (DDP)](https://pytorch.org/docs/stable/generated/torch.nn.parallel.DistributedDataParallel.html). You can specify `ddp=True` in `ModelConfig`.

**DDP is not supported on Jupyter Notebooks! You will have to prepare a script!**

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