### Jupyter Notebook Examples

You can run the included examples ([CNN](https://github.com/pikarpov-LANL/Sapsan/wiki/Estimators#convolution-neural-network) or [PICAE](https://github.com/pikarpov-LANL/Sapsan/wiki/Estimators#physics-informed-convolutional-autoencoder) on 3D data, and [KRR](https://github.com/pikarpov-LANL/Sapsan/wiki/Estimators#kernel-ridge-regression) on 2D data). To copy the examples, type:

```
sapsan get_examples
```
This will create a folder `./sapsan_examples` with appropriate example jupyter notebooks. For starters, to launch a CNN example:

```
jupyter notebook ./sapsan_examples/cnn_example.ipynb
```

### GUI Examples

In order to try out Sapsan's GUI, start a streamlit instance to open in a browser. The following path is in the root package directory. (you can git clone this repo to make it easier)

```shell script
streamlit run sapsan/examples/GUI/st_intro.py
```

### Sample Data

The [data](sapsan/examples/data/t0) for the CNN and KRR examples has been sourced from [JHTDB](http://turbulence.pha.jhu.edu/). Specifically the [Forced MHD Dataset](http://turbulence.pha.jhu.edu/Forced_MHD_turbulence.aspx) (1024<sup>3</sup>) has been used as a starting point.

|Data|Description|
|---|---|
|u_dim128_2d.h5|velocity field sampled down to [128,128,128] and using the 1st slice|
|u_dim32_fm15.h5| velocity field sampled down to [32,32,32], and spectrally filtered down to 15 modes|