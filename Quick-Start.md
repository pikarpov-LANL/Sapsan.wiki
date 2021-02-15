#### 1. Clone from git (recommended)
```shell script
git clone https://github.com/pikarpov-LANL/Sapsan.git
cd Sapsan/
pip install -r requirements.txt
```

For **GPU** enabled version change the last line to
```shell script
pip install -r requirements_gpu.txt
```

#### 2. Install via pip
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