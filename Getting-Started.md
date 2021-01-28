#### Website
Feel free to check out a website version with more robust examples at [sapsan.app](http://sapsan.app). The interface is indentical to the GUI of the local version of Sapsan, except lacking the ability to edit the model code on the fly.

#### Local
To get started, simply pull sapsan via pip (or you could clone this repo)

```shell script
pip install sapsan
```
##### Graphical Interface
We've built a Sapsan configuration and running interface with Streamlit. In order to run it type in the following and follow the instructions - the interface will be opened in your browser.
```shell script
streamlit run examples/GUI/st_intro.py
```

##### Command Line Interface
Please run an example to make sure everything has been installed correctly. It is a jupyter notebook which can be found here:
```shell script
Sapsan/examples/cnn_example.ipynb
```
In order to get started on your own project, you can use the command-line-interface interface:
```shell script
sapsan create --name awesome
```