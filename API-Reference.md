The following page is organized based on the method types. Feel free to jump through the navigation.

* [Core](#core)
* [Estimators](#estimators)
* [Data loaders](#data-loaders)
* [Backend (Tracking)](#backend-tracking)
* [Plotting](#plotting)

# Core

<pre>
<b>CLASS</b> sapsan.lib.experiments.train.Train(<i>backend: ExperimentBackend, model: Estimator, inputs: np.ndarray, targets: np.ndarray, data_parameters: dict, show_history = True</i>)
</pre>

&nbsp; call Train to set up your run

`Parameters`
* backend (object) - backend to track the experiment
* model (object) - model to use for training
* inputs (np.ndarray) - input data for trainig
* targets (np.ndarray) - the target data
* data_parameters (dict) - data parameters from the data loader, necessary for tracking
* show_history (bool) - show the loss vs. epoch progress plot (it will be save in mlflow in either case). Default *True*

---

<pre>
sapsan.lib.experiments.train.Train.run()
</pre>

&nbsp; run the model

`Return`

&nbsp; runtime 

`Return type`

&nbsp; dict

---

<pre>
<b>CLASS</b> sapsan.lib.experiments.evaluate.Evaluate(<i>backend: ExperimentBackend, model: Estimator, inputs: np.ndarray, targets: np.ndarray, data_parameters: dict, cmap: str = 'plasma', axis: int = 3, flat: bool = False</i>)
</pre>

&nbsp; call Evaluate to set up the testing of the trained model

`Parameters`
* backend (object) - backend to track the experiment
* model (object) - model to use for testing
* inputs (np.ndarray) - input data for testing
* targets (np.ndarray) - the target data
* data_parameters (dict) - data parameters from the data loader, necessary for tracking
* cmap (str) - matplotlib colormap to use for slice plots. Default *plasma*.
* axis (int) - dimensionality of the data (2D or 3D). Default *3*
* flat (bool) - dealing with the flattened data, [C<sub>in</sub>, DHW], required for sk-learn models: tells how to reassemble the data for plotting slice comparison. Default *False*

---

<pre>
sapsan.lib.experiments.evaluate.Evaluate.run()
</pre>

&nbsp; run the evaluation of the trained model

`Return`

&nbsp; target data cube, predicted data cube

`Return type`

&nbsp; np.ndarray, np.ndarray



# Estimators

<pre>
<b>CLASS</b> sapsan.lib.estimator.CNN3d(<i>config=CNN3dConfig</i>)
</pre>
&nbsp; a model based on Pytorch's [3D Convolutional Neural Network](https://github.com/pikarpov-LANL/Sapsan/wiki/Estimators#convolution-neural-network)

`Parameters`

* configure (class) - configuration to use for the model. Default *CNN3dConfig*

---

<pre>
sapsan.lib.estimator.CNN3d.train(<i>inputs, target</i>)
</pre>
&nbsp; setup the the model

`Parameters`

* inputs (np.ndarray) - input data for trainig
* target (np.ndarray) - the target data

`Return`

&nbsp; trained model

`Return type`

&nbsp; pytorch model


---

<pre>
<b>CLASS</b> sapsan.lib.estimator.CNN3dConfig(<i>n_epochs, batch_dim, patience, min_delta, logdir, *args, **kwargs</i>)
</pre>
&nbsp; configuration for the CNN3d - based on pytorch and catalyst libraries

`Parameters`

* n_epochs (int) - number of epochs. Default *1*
* batch_dim (int) - dimension of a batch in each axis. Default *64*
* patience (int) - number of epochs with no improvement after which training will be stopped. Default *10*
* min_delta (float) -  minimum change in the monitored metric to qualify as an improvement, i.e. an absolute change of less than min_delta, will count as no improvement. Default *1e-5*
* log_dir (int) - path to store the logs. Default *./logs/*


---

<pre>
<b>CLASS</b> sapsan.lib.estimator.KRR(<i>config=KRRConfig</i>)
</pre>
&nbsp; a model based on sk-learn [Kernel Ridge Regression](https://github.com/pikarpov-LANL/Sapsan/wiki/Estimators#kernel-ridge-regression)

`Parameters`

* configure (class) - configuration to use for the model. Default *KRRConfig*

---

<pre>
sapsan.lib.estimator.KRR.train(<i>inputs, target</i>)
</pre>
&nbsp; setup the the model

`Parameters`

* inputs (np.ndarray) - input data for trainig
* target (np.ndarray) - the target data

`Return`

&nbsp; trained model

`Return type`

&nbsp; sk-learn model

---

<pre>
<b>CLASS</b> sapsan.lib.estimator.KRRConfig(<i>alpha, gamma</i>)
</pre>
&nbsp; configuration for the KRR model

`Parameters`

* alpha (float) - regularization term, hyperparameter. Default *None*
* gamma (float) - full-width at half-max for the RBF kernel, hyperparameter. Default *None*

# Data Loaders
<pre>
<b>CLASS</b> sapsan.lib.data.hdf5_dataset.HDF5Dataset(<i> path: str, features: List[str], target: List[str], checkpoints: List[int], batch_size: int = None, checkpoint_data_size: int = None, sampler: Optional[Sampling] = None, time_granularity: float = 1, features_label: Optional[List[str]] = None, target_label: Optional[List[str]] = None, axis: int = 3, flat: bool = False</i>)
</pre>
&nbsp; hdf5 data loader class

`Parameters`

* path (str) - path to the data in the following format: `"data/t_{checkpoint:1.0f}/{feature}_data.h5"`
* features (List[str]) - list of train features to load
* target (List[str]) - list of target features to load
* checkpoints (List[int]) - list of checkpoints to load
* batch_size (int) - dimension of a batch in each axis
* checkpoint_data_size (int) - dimension of the loaded data in each axis
* sampler (object)- what sample to use (ex: EquidistanceSampling(...))
* time_granularity (float) - what is the time separation (dt) between checkpoints. Default *1*
* features_label ([List[str]) - hdf5 data label for the train features. Default *list(file.keys())[-1], i.e. last one in hdf5 file*
* target_label (List[str]) - hdf5 data label for the target features. Default *list(file.keys())[-1], i.e. last one in hdf5 file*
* axis (int) - dimensionality of the data (2D or 3D). Default *3*
* flat (bool) - flatten the data into [C<sub>in</sub>, D*H*W]. Required for sk-learn models. Default *False*

---

<pre>
sapsan.lib.data.hdf5_dataset.HDF5Dataset.load()
</pre>
&nbsp; hdf5 data loader method - call it to load the data

`Return`

&nbsp; loaded train and target features: x, y

`Return type`

&nbsp; np.ndarray, np.ndarray

# Backend (Tracking)

<pre>
<b>CLASS</b> sapsan.lib.backends.mlflow.MLflowBackend(<i>name, host, port</i>)
</pre> 

initilizes [mlflow](https://www.mlflow.org/) and starts up [mlflow ui](https://www.mlflow.org/docs/latest/tracking.html#tracking-ui) at a given host:port

`Parameters`

* name (str) - name under which to record the experiment. Default *"experiment"*
* host (str) - host of mlflow ui. Default *"localhost"*
* port (int) - port of mlflow ui. Default *9000*

---

<pre>
<b>CLASS</b> sapsan.lib.backends.fake.FakeBackend()
</pre> 

pass to `train` in order to disable backend (tracking)

# Plotting

<pre>
sapsan.utils.plot.pdf_plot(<i>series: List[np.ndarray], bins: int = 100, names: Optional[List[str]] = None</i>)
</pre>
&nbsp; plot a probability density function (pdf) of a single or multiple dataset

`Parameters`

* series (List[np.ndarray]) - input datasets
* bins (int) - number of bins to use for the dataset to generate the pdf. Default *100*.
* names (List[str]) - names to use as labels in the legend.  Default *None*.

`Return`

&nbsp; plot figure

`Return type`

&nbsp; matplotlib.pyplot.plot object

---

<pre>
sapsan.utils.plot.cdf_plot(<i>series: List[np.ndarray], names: Optional[List[str]] = None</i>)
</pre>
&nbsp; plot a cumulative distribution function (cdf) of a single or multiple dataset

`Parameters`

* series (List[np.ndarray]) - input datasets
* names (List[str]) - names to use as labels in the legend.  Default *None*.

`Return`

&nbsp; plot figure

`Return type`

&nbsp; matplotlib.pyplot.hist object


---

<pre>
sapsan.utils.plot.slice_plot(<i>series: List[np.ndarray], names: Optional[List[str]] = None, cmap = 'plasma'</i>)
</pre>
&nbsp; plot 2D spatial distributions (slices) of your target and prediction datasets

`Parameters`

* series (List[np.ndarray]) - input datasets
* names (List[str]) - names to use as labels in the legend.  Default *None*.
* cmap (str) - matplotlib colormap to use. Default *plasma*.

`Return`

&nbsp; plot figure

`Return type`

&nbsp; matplotlib.pyplot.imshow object

---

<pre>
sapsan.utils.plot.log_plot(<i>show_history = True, log_path = 'logs/log.txt'</i>)
</pre>
&nbsp; plots the training history of train_loss vs. epoch

`Parameters`

* show_history (bool) - show the loss vs. epoch progress plot (it will be save in mlflow in either case). Default *True*
* log_path (str) - path to training log produced by the catalyst wrapper.  Default *'logs/log.txt'*.

`Return`

&nbsp; plot figure

`Return type`

&nbsp; plotly.express object

---

<pre>
sapsan.utils.plot.model_graph(<i>model, shape: np.array, transforms</i>)
</pre>
&nbsp; creates a graph of the ML model (needs graphviz to be installed)

&nbsp; The method is based on [hiddenlayer](https://github.com/waleedka/hiddenlayer) originally written by Waleed Abdulla.

`Parameters`

* model (object) - initialized pytorch or tensorflow model
* shape (np.array) - shape of the input array in the form [N, C<sub>in</sub>, D, H, W], where C<sub>in</sub>=1
* transforms (list[methods]) - a list of hiddenlayer transforms to be applied (*Fold, FoldId, Prune, PruneBranch, FoldDuplicates, Rename*). Default:
```python
> transforms = [
                hl.transforms.Fold("Conv > MaxPool > Relu", "ConvPoolRelu"),
                hl.transforms.Fold("Conv > MaxPool", "ConvPool"),    
                hl.transforms.Prune("Shape"),
                hl.transforms.Prune("Constant"),
                hl.transforms.Prune("Gather"),
                hl.transforms.Prune("Unsqueeze"),
                hl.transforms.Prune("Concat"),
                hl.transforms.Rename("Cast", to="Input"),
                hl.transforms.FoldDuplicates()
               ]
```

`Return`

&nbsp; graph of a model

`Return type`

&nbsp; graphviz.Digraph object