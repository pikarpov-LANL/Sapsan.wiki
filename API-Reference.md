The following page is organized based on the method types. Feel free to jump through the navigation.

* [Plotting](#plotting)
* [Estimators](#estimators)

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

-----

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


-----

<pre>
sapsan.utils.plot.slice_plot(<i>series: List[np.ndarray], names: Optional[List[str]] = None, cmap = 'plasma'</i>)
</pre>
&nbsp; plot 2D spatial distributions (slices) of your target and prediction datasets

`Parameters`

* series (List[np.ndarray]) - input datasets
* names (List[str]) - names to use as labels in the legend.  Default *None*.
* camp (str) - matplotlib colormap to use. Default *plasma*.

`Return`

&nbsp; plot figure

`Return type`

&nbsp; matplotlib.pyplot.imshow object


# Estimators

<pre>
sapsan.lib.estimator.CNN3d(<i>config=CNN3dConfig</i>)
</pre>
&nbsp; a model based on Pytorch's [3D Convolutional Neural Network](https://github.com/pikarpov-LANL/Sapsan/wiki/Estimators#convolution-neural-network)

`Parameters`

* configure (class) - configuration to use for the model. Default *CNN3dConfig*

`Return`

&nbsp; model

`Return type`

&nbsp; pytorch model