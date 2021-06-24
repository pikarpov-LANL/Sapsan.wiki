# Local
### Jupyter Notebook Examples

To make sure everything is alright and to familiarize yourself with the interface, please run the following CNN example on 3D data:
```shell script
jupyter notebook sapsan/examples/cnn_example.ipynb
```
or a KRR example on 2D data:
```shell script
jupyter notebook sapsan/examples/krr_example.ipynb
```

### GUI Examples

In order to try out Sapsan's GUI, start a streamlit instance to open in a browser.

```shell script
streamlit run sapsan/examples/GUI/st_intro.py
```

# Web
### Google-Colab
https://colab.research.google.com/drive/19_6fnvhKS5ZvsxX_RppKUTjQU_V7C35o?usp=sharing



### Sample Data

The [data](sapsan/examples/data/t0) for the examples has been sourced from [JHTDB](http://turbulence.pha.jhu.edu/). Specifically the [Forced MHD Dataset](http://turbulence.pha.jhu.edu/Forced_MHD_turbulence.aspx) (1024<sup>3</sup>) has been used as a starting point.

|Data|Description|
|---|---|
|u_dim128_2d.h5|velocity field sampled down to [128,128,128] and using the 1st slice|
|u_dim32_fm15.h5| velocity field sampled down to [32,32,32], and spectrally filtered down to 15 modes|